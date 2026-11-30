# hca-watchdog-telemetry-format
Watchdog telemetry format research (private)

## Files
- `watchdog_schema.md` — provjobd → watchdogTraceApiUrl (abuse stream) schema + field reference, with ✅/⚠️/❌ markers and a "Corrections & verification" section.
- `hca_trace_schema.md` — HCA → traceApiUrl (agent operational trace/metric stream): schema, content, and **upload cadence (~5 s flush / 1000 rec / 4 MiB, + 90 s heartbeat)**.
- `hca_trace_batch_sample.json` — 37 real `tracepoint` records recovered from `/proc/<pid>/mem` (a concrete traceApiUrl batch sample).
- `watchdog_batch32_sample.json` — one real 32-record POST array (`buildVersion v0.5.278+1`).
- `watchdog_onvmlog_sample.json` — small real sample (`system_usage` + `tc_traffic`).
- `watchdog_dns_sample.json` — real `dns` signal payloads (10), added in the 2nd pass.
- `watchdog_all_objects.json` — 55 real `OnVmLog` records (`tc_traffic` / `usage` / `system_usage`).

## Status
**2nd pass (2026-11-30):** added the `dns` category; retracted/corrected several first-pass claims (the `[error]{` constant, `Bearer` scheme, and the "no server-side batch limit" live test). See **Corrections & verification** in `watchdog_schema.md`.
**Added:** `hca_trace_schema.md` documenting the separate HCA→traceApiUrl trace/metric stream, including its upload cadence measured on the running agent.
