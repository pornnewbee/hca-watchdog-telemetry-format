# provjobd → GitHub watchdog telemetry format

> Source: reconstructed from `/proc/<pid>/mem` of the running `provjobd` (cwd `/opt/hca`) and cross-checked against `/opt/hca/.settings` and the `provjobd` binary.
> **Revision 2026-11-30 (2nd pass):** added the `dns` category; corrected several first-pass claims — see **Corrections & verification** at the bottom.
>
> Legend: ✅ confirmed from memory **and** binary/config · ⚠️ claimed but unconfirmed · ❌ retracted.
>
> Related stream: the agent's own operational trace/metric stream (HCA → `traceApiUrl`) is documented in [`hca_trace_schema.md`](hca_trace_schema.md).

## Endpoint / auth / body
- **Endpoint** ✅ — `POST https://hosted-compute-watchdog-gccus02-02.githubapp.com/v1/trace` (matches `watchdogTraceApiUrl` in `/opt/hca/.settings`; it is also the only `githubapp.com` URL present in provjobd's heap).
- **Auth** ⚠️ — the request carries an `Authorization` header (header name present in the binary) holding the JWT from `authToken` in `.settings`. The literal scheme string `Bearer` is **not** present in the binary (only lowercase `bearer`, 2×), so the scheme is unconfirmed.
- **Body** ✅ — JSON **array** of `OnVmLog` records (type name `OnVmLog` is present in the binary). Observed flush size = **32** records. `tc_traffic` and `system_usage` are summarised over **300 s** (`summarize_interval_seconds` / `samples` = 300).

## Envelope
```json
[{"timestamp":"2026-11-30T09:50:36.696502765Z","isSignal":true,"isError":false,"message":"[signal]{\"tc_traffic\":{...}}","buildVersion":"v0.5.278+1"}]
```

| field | type | notes |
|---|---|---|
| `timestamp` | string, RFC3339 nanoseconds, UTC | always present |
| `isSignal` | bool | `true` in every observed record |
| `isError` | bool | `false` in every observed record |
| `message` | string, `"[" + tag + "]" + JSON` | tag = `signal` in every observed record |
| `buildVersion` | string | `v0.5.278+1` |

## message body kinds actually observed

| tag | body key | meaning |
|---|---|---|
| `signal` | `tc_traffic` | per-flow packet/byte counters from tc/eBPF |
| `signal` | `usage` | single-process RSS/USS/VSS/IO/CPU sample (provjobd itself) |
| `signal` | `system_usage` | whole-machine CPU/mem/disk snapshot over a 300 s window |
| `signal` | `dns` | DNS query events from eBPF (process, binary path, qname, qtype, answer) |

> The first-pass 55-object capture happened to contain only `tc_traffic` / `usage` / `system_usage` and **missed `dns`** — that was a truncated scan, not an absence. `dns` is confirmed by a full `/proc/<pid>/mem` scan (10 distinct payloads; see [`watchdog_dns_sample.json`](watchdog_dns_sample.json)) and by the `DnsCaptureEnabled` config knob.

**Tags vs body keys:** the only `message` tag observed is `signal`; `tc_traffic` / `usage` / `system_usage` / `dns` are body keys inside it. No `[event]` / `[heartbeat]` tags exist; a `[rollup]` string seen in memory comes from `/proc/<pid>/smaps_rollup` parsing, not from a message tag.

## Field reference

### `tc_traffic`

| field | type | sample value |
|---|---|---|
| `timestamp` | str | `"2026-11-30T09:50:36Z"` |
| `target_ip` | str | `"20.60.2.68"` |
| `target_port` | int | `38634` |
| `protocol` | str | `"TCP"` |
| `target_dns` | str | `""` |
| `packets_received` | int | `1` |
| `bytes_received` | int | `40` |
| `packets_sent` | int | `0` |
| `bytes_sent` | int | `0` |
| `min_timestamp` | str | `"2026-11-30T09:44:20Z"` |
| `max_timestamp` | str | `"2026-11-30T09:49:55Z"` |
| `summarize_interval_seconds` | int | `300` |

### `usage`

| field | type | sample value |
|---|---|---|
| `process` | str | `"provjobd3137761872"` |
| `pid` | int | `1990` |
| `stddev` | float | `0.00043534090862029146` |
| `cpu` | float | `0.5137986740681365` |
| `io_read_bytes` | int | `1265664` |
| `io_read_count` | int | `641158` |
| `io_write_count` | int | `1657` |
| `vss_bytes` | int | `1407393792` |
| `rss_bytes` | int | `129242066` |
| `uss_bytes` | int | `60668` |
| `vss_bytes_peak` | int | `1407393792` |
| `rss_bytes_peak` | int | `129703936` |
| `uss_bytes_peak` | int | `61120` |

### `system_usage`

| field | type | sample value |
|---|---|---|
| `timestamp` | str | `"2026-11-30T09:50:29Z"` |
| `duration` | float | `300.422193449` |
| `samples` | int | `300` |
| `cpu.count` | int | `4` |
| `cpu.user` | float | `25.480000000000004` |
| `cpu.nice` | int | `0` |
| `cpu.system` | float | `10.16` |
| `cpu.idle` | float | `1161.69` |
| `cpu.iowait` | float | `0.5399999999999991` |
| `cpu.irq` | int | `0` |
| `cpu.softirq` | float | `0.28` |
| `cpu.steal` | int | `0` |
| `cpu.guest` | int | `0` |
| `cpu.guest_nice` | int | `0` |
| `cpu.pressure.some_total` | float | `2.643019` |
| `cpu.pressure.full_total` | int | `0` |
| `memory.total` | int | `16759431168` |
| `memory.swap_total` | int | `3221221376` |
| `memory.free.min` | int | `14705504256` |
| `memory.free.max` | int | `14808711168` |
| `memory.free.avg` | int | `14761973760` |
| `memory.available.min` | int | `15598985216` |
| `memory.available.max` | int | `15700258816` |
| `memory.available.avg` | float | `15654185383.253334` |
| `memory.swap_used.min` | int | `0` |
| `memory.swap_used.max` | int | `0` |
| `memory.swap_used.avg` | int | `0` |
| `memory.swap_in` | int | `0` |
| `memory.swap_out` | int | `0` |
| `memory.allocstall` | int | `0` |
| `memory.pressure.some_total` | int | `0` |
| `memory.pressure.full_total` | int | `0` |
| `disk.[].device` | str | `"nvme0n1p1"` |
| `disk.[].reads_completed` | int | `42` |
| `disk.[].reads_merged` | int | `60` |
| `disk.[].read_bytes` | int | `753664` |
| `disk.[].time_reading` | float | `0.04199999999999804` |
| `disk.[].writes_completed` | int | `1773` |
| `disk.[].writes_merged` | int | `281` |
| `disk.[].written_bytes` | int | `14135296` |
| `disk.[].time_writing` | float | `1.6289999999999623` |
| `disk.[].in_progress.min` | int | `0` |
| `disk.[].in_progress.max` | int | `1` |
| `disk.[].in_progress.avg` | float | `0.006666666666666667` |
| `disk.[].time_doing_io` | float | `1.0899999999999963` |
| `disk.[].weighted_time_doing_io` | float | `1.738999999999976` |
| `disk.[].discards_completed` | int | `61` |
| `disk.[].discards_merged` | int | `0` |
| `disk.[].discarded_bytes` | int | `249856` |
| `disk.[].time_discarding` | float | `0.067` |
| `disk.[].flushes_completed` | int | `0` |
| `disk.[].time_flushing` | int | `0` |
| `disk.[].pressure.some_total` | float | `0.272867999999999` |
| `disk.[].pressure.full_total` | float | `0.26913800000000165` |

### `dns`  (added 2026-11-30)

| field | type | sample value |
|---|---|---|
| `timestamp` | str | `"2026-11-30T09:40:51Z"` |
| `process` | str | `"cloudflared"` |
| `filename` | str | `"/usr/local/bin/cloudflared"` |
| `dnsName` | str | `"region2.v2.argotunnel.com."` |
| `dnsType` | str | `"A"` |
| `dnsResponse` | str | `"198.41.200.13"` |

Concrete samples: [`watchdog_dns_sample.json`](watchdog_dns_sample.json) (10 real payloads, e.g. `cloudflared` resolving `region2.v2.argotunnel.com` / `api.cloudflare.com`).

## Config knobs present in the binary ✅
`TcIngressTrafficMonitor`, `DnsCaptureEnabled`, `NetstatRawPath`, `SystemUsageReportInterval`, `SuspiciousCPUMean`, `AddSuspiciousSignalCount`, `ProcessCleanup`, `DeepScanStarted` — all found in the `provjobd` binary. The agent is an abuse-detection sensor (CPU / network / DNS / process) for GitHub-hosted runners.

## Corrections & verification (2026-11-30)

1. ✅ **Added `dns`** — real samples in [`watchdog_dns_sample.json`](watchdog_dns_sample.json).
2. ❌ **Retracted: "`<signal [error]{` string constant exists".** No literal `[signal]{`, `[error]{` or `[error]` constants exist in the binary; the `[tag]{` prefix is built at runtime (`"[" + tag + "]" + json`). Whether a distinct error-tier tag exists is **not confirmed**; `isError` was `false` in every observed record.
3. ⚠️ **`Authorization: Bearer`** — header name confirmed; `Bearer` scheme **not** confirmed (literal absent from binary).
4. ⚠️ **Server-side batch limit "(live test 32→1000, all HTTP 200, no limit)"** — unverified third-party live-test claim; **not** independently reproduced in this study. Treat as unconfirmed.
