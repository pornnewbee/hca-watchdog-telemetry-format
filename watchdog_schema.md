# provjobd → GitHub watchdog telemetry format

Source: `/proc/1990/mem` of the running `provjobd` on the runner (`/opt/hca` cwd), cross-checked against live endpoint replies.

- **Endpoint**: `POST https://hosted-compute-watchdog-gccus02-02.githubapp.com/v1/trace`
- **Auth**: `Authorization: Bearer <JWT>` (the `authToken` in `/opt/hca/.settings`)
- **Body**: JSON **array** of `OnVmLog`; **max batch observed = 32**; `tc_traffic` summarised every **300 s**
- **Content-Type**: not enforced by server (accepts `application/json`, `text/plain`, none)

## Envelope

```json
[{"timestamp":"2026-11-30T09:50:36.696502765Z","isSignal":true,"isError":false,"message":"[signal]{\"tc_traffic\":{...}}","buildVersion":"v0.5.278+1"}]
```

| field | type | observed distribution |
|---|---|---|
| `timestamp` | string, RFC3339 with nanoseconds, UTC | always |
| `isSignal` | bool | `true` 120/120 |
| `isError` | bool | `false` 120/120 |
| `message` | string, `"[" + tag + "]" + JSON` | tag = `signal` 100% |
| `buildVersion` | string | `v0.5.278+1` |

## message kinds actually observed

| tag | body key | count | meaning |
|---|---|---|---|
| `signal` | `tc_traffic` | 52 | per-flow packet/byte counters from tc/eBPF |
| `signal` | `usage` | 2 | single-process RSS/USS/IO/CPU sample (provjobd itself) |
| `signal` | `system_usage` | 1 | whole-machine CPU/mem/disk snapshot over a 300s window |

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

## Not observed but present in binary

String constant `<signal [error]{` exists next to `signal [signal]`, i.e. an **error-tier variant** of the same envelope (`[error]{...}` body) is implemented; 0 such records existed in this VM's 2h window (isError was false for every record).

Config knobs visible in the same string pool: `TcIngressTrafficMonitor`, `DnsCaptureEnabled`, `NetstatRawPath`, `SystemUsageReportInterval`, `SuspiciousCPUMean`, `AddSuspiciousSignalCount`, `ProcessCleanup`, `DeepScanStarted` — the agent is an abuse-detection sensor (CPU/network/DNS/process) for GitHub-hosted runners.
## Server-side batch limit (live test)

`batch=32/33/64/128/1000 -> all HTTP 200` — the server imposes **no array-size limit** (at least up to 1000). The observed `32` is provjobd's own flush size, not a server constraint.

Every request in the test carried the same 5-field envelope; only the array length varied, so the acceptance does not depend on body shape.

## Message-tag vocabulary

| tag | status |
|---|---|
| `signal` | sole tag present in every emitted record (120/120 in a ~2 h window) |
| `error` | implemented in code (string constant `signal [error]{`), 0 records observed; `isError` was `false` for all 120 |

No `[event]`, `[heartbeat]`, `[rollup]` telemetry exists — `[rollup]` in memory is from `/proc/<pid>/smaps_rollup` parsing, not a message tag.
