# Metrics

Producers and workers report metrics through `IMetricsCollector`. Nothing is collected unless a collector is
registered.

## Prometheus

```bash
dotnet add package GearQueue.PrometheusNet
```

```csharp
builder.Services.AddGearQueue(g =>
{
    g.SetMetricsCollector<PrometheusMetricsCollector>(new MetricsOptions
    {
        BatchKeyLabel = false,
    });

    // producers and workers...
});

// expose them, e.g. with prometheus-net.AspNetCore
app.MapMetrics();
```

The metrics are registered in prometheus-net's default registry.

| Metric | Type | Labels | Description |
|---|---|---|---|
| `gearqueue_pool_healthy` | gauge | `host` | 1 when the server's pool is healthy, 0 when unhealthy. |
| `gearqueue_pool_connections_total` | gauge | `host` | Open pooled connections. |
| `gearqueue_pool_connections_created_total` | counter | `host` | Connections created. |
| `gearqueue_pool_connections_reused_total` | counter | `host` | Connections reused from the pool. |
| `gearqueue_pool_connections_discarded_total` | counter | `host` | Connections closed (errors, age, broken, pool drained or disposed). |
| `gearqueue_pool_connections_failed_total` | counter | `host` | Connections that failed (connect or request errors). |
| `gearqueue_pool_connections_returned_wait_seconds` | histogram | `host` | Time spent waiting to obtain a connection. |
| `gearqueue_jobs_submitted_total` | counter | `function_name` | Jobs accepted by a server. |
| `gearqueue_jobs_failed_to_submit_total` | counter | `function_name` | Failed submission attempts (one per server tried). |
| `gearqueue_jobs_in_progress` | gauge | `function_name` | Jobs currently being handled. |
| `gearqueue_jobs_handled_total` | counter | `function_name`, `status` | Jobs handled, by `JobResult`. |
| `gearqueue_jobs_handled_seconds` | histogram | `function_name`, `status` | Handling time (5 ms to 300 s buckets); for a batch, its duration is recorded once per job. |
| `gearqueue_batch_size` | histogram | `function_name`, `key` | Jobs per batch. |
| `gearqueue_handler_wait_seconds` | histogram | | Time a received job waited for a free execution slot. |

### MetricsOptions

| Option | Default | Description |
|---|---|---|
| `PoolHealthTracking` | `true` | `gearqueue_pool_healthy`. |
| `PoolConnectionsTracking` | `true` | The `gearqueue_pool_connections_*` metrics. |
| `JobSubmissionsTracking` | `true` | Submission counters. |
| `JobExecutionsTracking` | `true` | `jobs_in_progress`, `jobs_handled_*`. |
| `BatchSizeTracking` | `true` | `gearqueue_batch_size`. |
| `HandlerWaitTimeTracking` | `true` | `gearqueue_handler_wait_seconds`. |
| `BatchKeyLabel` | `false` | Use the real batch key as the `key` label of `gearqueue_batch_size` (otherwise `-`). Every distinct key creates a series that is kept forever: only enable it for a small, fixed set of keys. |

## Custom collectors

Implement `IMetricsCollector` and register it with `g.SetMetricsCollector<MyCollector>()` or
`g.SetMetricsCollector(instance)`. Without DI, pass it to the `Producer` and `Worker` constructors.

| Method | Called when |
|---|---|
| `PoolIsHealthy` / `PoolIsUnhealthy` | A pool is created (healthy) and whenever its health changes. |
| `PoolConnectionCreated(host, port, waitTime)` | A new connection was opened for a submission. |
| `PoolConnectionReused(host, port, waitTime)` | A pooled connection was reused. |
| `PoolConnectionDiscarded` | A pooled connection was closed. |
| `PoolConnectionErrored` | A connection failed. |
| `JobSubmitted` / `JobSubmitErrored` | A submission to one server succeeded / failed. |
| `JobHandlingStarted(function, amount)` | A job or batch (`amount` jobs) started. |
| `JobsHandled(function, result, duration, amount)` | It finished. |
| `BatchedJobPreparedWithSize(function, key, size)` | A batch is ready to be handled. |
| `HandlerWaitTime(duration)` | A job got an execution slot. |

Collectors are called on hot paths and from many threads: keep them fast, thread-safe and non-throwing.
