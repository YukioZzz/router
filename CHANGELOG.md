# Changelog

## Unreleased

- `--session-affinity hard` now also pins P/D stages, where it used to be ignored.
  To keep the previous P/D routing, add `--prefill-session-affinity off
  --decode-session-affinity off`. See
  [upgrading a P/D deployment](docs/load_balancing/README.md#upgrading-a-pd-deployment).
- Pinned `cache_aware` turns now count as `outcome="sticky_hit"` in
  `vllm_router_prefix_routing_decisions_total`.
- Rust gRPC callers should use `EngineFrontend::prepare` for chat dispatch
  and `tokenize_chat_request_for_count_timed` for token counts. The plain
  adapter keeps `tokenize_chat_request_timed`. Construct `PreparedRequest`
  through the frontend because it now owns private parser and worker state.
  Add `strict: None` to existing `protocols::spec::Function` literals to keep
  the previous tool schema behavior.
- Registered worker metrics now default to [reusable slots](docs/load_balancing/README.md#worker-metric-labels).
  Use `--worker-metric-label url` for URL dashboards. Late decisions and
  outcomes use `worker="unregistered"` in both modes. KV-aware selections now count.
- Rust callers should set `MetricsConfig.worker_metric_label` or use defaults.
  Pass literal labels to `RouterMetrics` helpers and forward `Worker::load_state()`
  in custom workers to enable per-worker metrics.
- Python validates partial Prometheus settings at startup. Omitted host and
  port default independently to `127.0.0.1` and `29000`.
