# HCA → traceApiUrl telemetry (agent operational trace/metric stream)

> This is the **agent's own** operational trace/metric stream, going to `traceApiUrl`
> (`hosted-compute-request-orchestrator-…/v1/trace`). It is **distinct** from the
> provjobd → `watchdogTraceApiUrl` abuse stream documented in [`watchdog_schema.md`](watchdog_schema.md).
> Reconstructed from `/proc/<hca-pid>/mem`, the `hosted-compute-agent` binary (Go, not stripped),
> and a live uprobe. Verified 2026-11-30.

Legend: ✅ confirmed from memory/binary/disassembly · ⚠️ unconfirmed.

## Endpoint / transport
- **Endpoint** ✅ — `POST https://hosted-compute-request-orchestrator-gccus02-02.githubapp.com/v1/trace`
  (i.e. `traceApiUrl` in `/opt/hca/.settings`; `mode=requestorchestrator`).
- **Implementation** ✅ — custom tracer in `internal/logger/tracer_core.go`
  (`TracerCore`, `NewTracer`, `Tracepoint`, `tracing.Span`). **Not OpenTelemetry**
  (no `otlp` / `resourceSpans` / `scopeSpans` / `spanId` in the binary).
- **Batched uploader** ✅ — `TracerCore.watchForTracesBounded → uploadBatch → uploadBatchWithRetry`
  (retry 3×; overflow logs `dropping batch of %d traces: upload queue is full`).
  Gated by `enableBoundedTraceUploads` in `.settings` (true on this host).

## Upload cadence ✅
- **Flush loop: every 5 s.** `watchForTracesBounded.func4` does `time.NewTimer(0x12a05f200 ns = 5 s)`
  and re-checks `time.Since >= 5 s` each pass.
  *Live uprobe measurement* on the running agent: loop iterations at Δ ≈ **5.004 s** (5 hits over 25 s).
- **Only sends when there is buffered data.** When idle, the 5 s loop still ticks but `uploadBatch`
  is **not** called (no empty posts). ⇒ Event-to-upload latency ≤ 5 s.
- **Early flush on batch bounds** (from disassembly of the same function): `tracePayloadSize` result is
  compared against `0x3e8` (**1000 records**) and `0x400000` (**4 MiB**); a flush is taken early when a
  batch reaches ~1000 traces or ~4 MiB (a `0xc8` = 200 count check is also present).
- **Heartbeat (separate)**: request-orchestrator heartbeat default **90 s**
  (`RequestOrchestratorHeartbeatInterval default:"90s"`, env `REQUEST_ORCHESTRATOR_HEARTBEAT_INTERVAL`).
  This is a heartbeat, not the trace batch.

> Summary: periodic — approx. every **5 s** the agent flushes buffered tracepoints; it also flushes
> early at ~**1000 records / 4 MiB**; and it sends a separate **90 s** heartbeat to the orchestrator.

## Which endpoint the tracer actually posts to ✅
- The single `TracerCore` uploader targets **`traceApiUrl`**, **not** `watchdogTraceApiUrl`.
  Confirmed by locating the live `TracerCore` in `/proc/<pid>/mem` via its hard-coded 5 s field
  (`time.NewTimer(0x12a05f200)`, stored at struct offset +0x28) and reading the host it binds:
  `hosted-compute-request-orchestrator-gccus02-02.githubapp.com` (HTTP/2 `:authority`).
  Heap reference counts: `https://hosted-compute-request-orchestrator...` ×12, `https://hosted-compute-watchdog...` ×1
  (the single watchdog hit is just the `.settings` field HCA hands to provjobd; HCA's own uploader does not use it).
- ⚠️ **Do not try to tell `traceApiUrl` vs `watchdogTraceApiUrl` apart via TCP peer-IP <-> DNS**: both hostnames resolve
  to the **same GitHub IP** (observed `140.82.113.23` / `.24`), and `traceApiUrl` shares its host with `schedulerApiUrl`
  anyway. The only hostname-level discriminator over the wire is **TLS SNI (ClientHello server_name)** or the HTTP/2
  `:authority` / `Host` header.

## Record schema (one record per tracepoint) ✅
```json
{
  "logger": "hosted-compute-agent",
  "level": 3,
  "timestamp": "2026-11-30T09:40:26.121515469Z",
  "tracepoint": 0,
  "message": "Wrote egress proxy condition file",
  "buildVersion": "20261111.635",
  "commitId": "b8a594ea514ff44cadb5342986c68b1eac6e22ed",
  "buildVersionDate": "2026-11-11T01:49:01Z",
  "processLifetimeId": "b62db743-c5a1-4ed1-a763-c1d1e2f961cb",
  "orchestrationId": "81b954db-93cd-496e-93f3-9cdaf2711618.bootstrap.__default",
  "sourceCorrelationId": "5f0b12b5-6f60-f0cd-3402-a1356a9b49bd",
  "traceParent": "00-f4d5ef506791169e6924a3e59e949d52-56479841a8b643e6-01",
  "additionalData": "{\"internalRepository\":0,\"path\":\"/opt/hca/egress_proxy_condition.json\",\"population\":\"tier2\",\"trustTier\":\"2\"}"
}
```

| field | type | meaning |
|---|---|---|
| `logger` | str | always `hosted-compute-agent` |
| `level` | int | numeric level (3 = INFO) |
| `timestamp` | str | RFC3339 nanosecond, UTC |
| `tracepoint` | int | tracepoint kind/code (0 for normal events) |
| `message` | str | event / span name (the lifecycle step) |
| `buildVersion` | str | HCA build — **`20261111.635`** (differs from provjobd's `v0.5.278+1`) |
| `commitId` / `buildVersionDate` | str | HCA build provenance |
| `processLifetimeId` | str | GUID per agent run (constant across the run) |
| `orchestrationId` | str | job/orchestration id (empty before a job is assigned) |
| `sourceCorrelationId` | str | correlates the job request |
| `traceParent` | str | W3C traceparent (present once a job context exists; `omitempty`) |
| `additionalData` | str | a **JSON-encoded string** with per-event detail |

## What content actually flows ✅
The stream is essentially the agent's structured lifecycle log + phase-duration metrics, shipped as "traces".

**A. Lifecycle events** (`message` = step; `additionalData` = detail). Real examples:
- `HCA config loaded` → `{"Mode":"requestorchestrator","Properties":null,"SchedulerApiUrl":"…/v1","TraceApiUrl":"…/v1/trace"}`
- `Setting up watchdog logger` / `Watching process` → `{"proc":"/usr/bin/sudo"}`
- `Wrote egress proxy condition file` → `{"internalRepository":0,"path":"/opt/hca/egress_proxy_condition.json","population":"tier2","trustTier":"2"}`
- `hca platform and download urls` → `{"os":"linux","arch":"x64","platform":"linux-x64","download_urls":{…actions-runner…}}`
- others: `HCA initializing`, `Starting abuse tools...`, `Requesting work from scheduler`, `Scheduler registration completed`,
  `Received job request requestId=…`, `Processing request`, `Starting runner process`, `Listening for Jobs`, `Running job: bootstrap`, `√ Connected to GitHub`, …

**B. Client metrics** (`message` = `client metric`):
```json
{"metric_name":"hca.phase.duration","metric_type":"distribution_ms","metric_value":53,
 "phase":"hca_start","runner_source":"n/a"}
```
- `phase` ∈ `hca_start | registration | runner_acquisition | agent_configuration | job_start | overall`
- `metric_value` in milliseconds; `runner_source` ∈ `n/a | version_directory`

**C. Internal run metadata**:
```json
{"Group":"_internal_runner_telemetry","Detail":"ProcessLifetimeId: b62db743-…\nAzure Region: westus2"}
```

> Note: this trace stream carries **no** `authToken`/JWT (the `HCA config loaded` payload only lists Mode/Properties/SchedulerApiUrl/TraceApiUrl).
> Job/user stdout is uploaded separately (diagnostics SAS) and is not part of this trace stream.

## This file vs. the analysis dump
- What's POSTed to `traceApiUrl` is **only** the array of `tracepoint` records described above (the `client metric` entries and lifecycle `message`s are exactly these records, with per-event detail in `additionalData`).
- It is **not** the `hca_telemetry_analysis.json` research summary — that file is a system-wide overview (endpoint tables, scheduler protobuf methods, diagnostic-upload path, Go deps, ...). Only its `trace_payload_format` block corresponds to the actual payload. (Caveat: its `http_headers` block names `x-github-request-id` / `x-github-edge-region` / `x-github-backend`, which are **not** present in the HCA binary; only `X-HC-Traceparent` and `X-VSS-OrchestrationId` are real.)
- Concrete raw sample: [`hca_trace_batch_sample.json`](hca_trace_batch_sample.json) — 37 real `tracepoint` records recovered from `/proc/<pid>/mem` (the heap holds them individually; the 5 s uploader batches them into the POST body).

## Contrast with the watchdog stream
| | **HCA → traceApiUrl** (this doc) | provjobd → watchdogTraceApiUrl (`watchdog_schema.md`) |
|---|---|---|
| Endpoint | …request-orchestrator…/v1/trace | …watchdog…/v1/trace |
| Format | custom `tracepoint` records (see above) | `{timestamp,isSignal,isError,message:"[signal]"+JSON,buildVersion}` |
| Content | agent lifecycle events + phase metrics + config metadata | abuse telemetry: `tc_traffic` / `usage` / `system_usage` / `dns` |
| buildVersion | `20261111.635` | `v0.5.278+1` |
| Cadence | ~5 s flush (or 1000 rec/4 MiB), + 90 s heartbeat | tc_traffic/system_usage summarised every 300 s |
| Purpose | agent/job orchestration observability | abuse / safety sensing |
