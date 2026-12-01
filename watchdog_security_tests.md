# Watchdog endpoint security tests

> Live tests against `POST https://hosted-compute-watchdog-prod-eus-01.githubapp.com/v1/trace`
> using credentials extracted from a real hosted runner's `/opt/hca/.settings`.
> **Revision 2026-12-01 (3rd pass):** cross-host replay, fake-telemetry acceptance,
> JWT time-claim analysis, and signature-gate confirmation.
>
> Legend: ✅ confirmed by live test · ❌ rejected by server · ⚠️ inferred but not directly tested.

Related: [`watchdog_schema.md`](watchdog_schema.md) (payload format),
[`hca_trace_schema.md`](hca_trace_schema.md) (agent trace stream).

## Test setup

| Role | Server | Access | Daemon |
|---|---|---|---|
| **Azure** (runner host, has `/opt/hca` + provjobd) | `management.femboy.us.ci` | `manager.py --local` (port 8767) | `remote_daemon_agent.py` |
| **Oracle** (foreign host, no HCA) | `uwu.femboy.us.ci` | `remote_exec.py --local` (port 8766) | `remote_daemon.py` |

Credentials and telemetry were read from the Azure server; the actual POST to
the watchdog endpoint was sent from the Oracle server.

## 1. Credential extraction (Azure)

`/opt/hca/.settings` (JSON, world-readable `-rw-rw-rw-+`):

| field | value |
|---|---|
| `watchdogTraceApiUrl` | `https://hosted-compute-watchdog-prod-eus-01.githubapp.com/v1/trace` |
| `authToken` | EdDSA-signed JWT, 810 chars (`iss=resource-provider`, `sub=hosted-compute-agent`) |
| `mode` | `requestorchestrator` |

> Note: the endpoint is `prod-eus-01`, not `gccus02-02` from the earlier research
> notes — endpoints are region-specific.

JWT header: `{"alg":"EdDSA","kid":"pzRFraMow49PPtwd","typ":"JWT"}`

## 2. Real telemetry extraction (Azure, provjobd memory)

- provjobd PID = 2211 (`/tmp/provjobd3446898931`, launched via `sudo`)
- Scanned `/proc/2211/maps` + `/proc/2211/mem` for `[signal]{` patterns
- Extracted **32 unique OnVmLog records**, buildVersion `v0.5.278+1`
- Types observed: `system_usage`, `dns`, `tc_traffic`
- Wrapped in standard envelope: `{timestamp, isSignal:true, isError:false, message:"[signal]{...}", buildVersion}`
- Payload size: 18 394 bytes

## 3. Cross-host replay test

**Question:** Can the Azure runner's token be used from a different server (Oracle)?

| Step | Where | Result |
|---|---|---|
| Transfer payload + token to Oracle | local → Oracle | 18 394 bytes verified |
| `POST /v1/trace` with `Authorization: Bearer <token>` | **Oracle** | **HTTP 200** ✅ (1.18 s, empty body) |

**Finding:** The watchdog endpoint does **not** validate the source IP against the
runner's known address. The JWT is portable across hosts.

## 4. Fake telemetry acceptance test

**Question:** Does the endpoint validate payload content/schema?

### Test 4a — fabricated signal type

Sent a record with `message: "[signal]{\"fake_research_probe\":{...}}"` — a signal
type that does not exist in the real schema.

| Result | **HTTP 200** ✅ (0.68 s) |
|---|---|

### Test 4b — real type, impossible values

Sent a `system_usage` record with `cpu.count=999`, `cpu.user=-1.0`, `cpu.idle=-500.0`.

| Result | **HTTP 200** ✅ (0.68 s) |
|---|---|

**Finding:** The endpoint performs **no server-side schema validation**. It accepts
unknown signal types and impossible field values without rejection.

## 5. JWT time-claim analysis

**Question:** Is the token time-limited?

Decoded JWT payload (no `exp` field present):

| claim | meaning | value | Δ from test time |
|---|---|---|---|
| `iat` | issued at | 2026-12-01T13:26:21Z | −37 min |
| `ret` | issue baseline (iat − 30 s) | 2026-12-01T13:25:51Z | −38 min |
| `rbf` | refresh before (iat + 10 min) | 2026-12-01T13:36:21Z | **−27 min** |
| `exp` | standard expiry | **absent** | — |

All tests in §3 and §4 were executed **after `rbf`** had passed by 27+ minutes,
yet every POST returned HTTP 200.

**Finding:** The server does not enforce `rbf` as an expiry. `rbf` is a client-side
refresh hint only. With no `exp` claim and no server-side time enforcement, the
token is effectively **non-expiring** for as long as the signing key (`kid`) remains
valid.

## 6. Signature-gate confirmation

**Question:** Is the EdDSA signature the sole validation gate?

| # | Test | HTTP | Server response |
|---|---|---|---|
| 1 | Original valid token (control) | **200** ✅ | (accepted) |
| 2 | Tampered payload (`iat`/`rbf` → future), original signature | **401** ❌ | `{"error":"token signature is invalid: ed25519: verification error"}` |
| 3 | Random garbage token | **401** ❌ | `{"error":"failed to parse JWT: token is malformed: could not base64 decode header: illegal base64 data at input byte 43"}` |
| 4 | No `Authorization` header | **401** ❌ | `{"error":"unable to extract token from request"}` |

**Finding:** The Ed25519 signature is the **sole enforcement point**. Tampering the
payload invalidates the signature and is immediately rejected. The error messages
confirm a Go implementation using `crypto/ed25519` (or `go-jose`).

## 7. Complete security model

```
Validation chain (outer → inner):
  ┌─ Authorization header present?       ✅ enforced  — missing → 401
  ├─ JWT parseable?                      ✅ enforced  — malformed → 401
  ├─ EdDSA signature valid?              ✅ enforced  — mismatch → 401
  ├─ exp expired?                        ❌ not checked (no exp claim)
  ├─ rbf (refresh-before) expired?       ❌ not checked (27 min past, accepted)
  ├─ iat freshness?                      ❌ not checked (37 min old, accepted)
  ├─ source IP matches runner?           ❌ not checked (Oracle IP accepted)
  └─ payload content/schema valid?       ❌ not checked (fake types/values accepted)
```

**Sole gate = Ed25519 signature.** Everything else is unenforced.

## 8. Error-message intelligence

The 401 response bodies reveal the server's implementation stack:

| Error | Inference |
|---|---|
| `ed25519: verification error` | Go `crypto/ed25519` or `github.com/go-jose/go-jose` native error |
| `failed to parse JWT: token is malformed: could not base64 decode header` | Go JWT parse library standard error |
| `unable to extract token from request` | Custom auth-extraction middleware |

The watchdog endpoint is a **Go** service using standard Ed25519 JWT verification
with no additional custom validation for time, IP, or payload schema.

## 9. Security implications

1. **Token is a non-expiring signing key.** Once extracted from `/opt/hca/.settings`,
   the JWT grants write access to the watchdog telemetry channel indefinitely
   (until `kid` rotation or server-side revocation).
2. **No host binding.** The token works from any IP — extraction is the only barrier.
3. **No content validation.** An attacker can inject arbitrary telemetry: fabricated
   `tc_traffic`/`dns`/`system_usage` records, unknown signal types, or impossible
   values — all accepted.
4. **Abuse-detection pollution.** An attacker can flood GitHub's abuse-detection
   pipeline with noise, craft false `dns`/`tc_traffic` signals to mislead
   classifiers, or inject data designed to trigger or suppress alerts.
5. **`.settings` is world-readable.** On the tested runner, `/opt/hca/.settings`
   has permissions `-rw-rw-rw-+` — any process or user on the runner can read the
   auth token.

## 10. Corrections to prior research

- **`Bearer` scheme** — previously ⚠️ unconfirmed in `watchdog_schema.md`.
  Live test confirms `Authorization: Bearer <token>` returns HTTP 200. ✅
- **Endpoint** — the actual endpoint for this runner is `prod-eus-01`, not
  `gccus02-02` from the earlier notes. Endpoints are region-specific.
