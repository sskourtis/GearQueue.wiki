# Worker configuration

A worker keeps persistent connections to one or more job servers, asks them for jobs of its registered functions and
runs the [[Handlers]]. With the DI package, workers run in a hosted service started with the application.

## Connection strings

```csharp
builder.Services.AddGearQueue(g =>
{
    g.AddWorker("Hosts=gearman1,gearman2; Connections=2; MaxConcurrency=20")
        .SetHandler<ResizeImageHandler>("resize-image");
});
```

The format is the same as for producers (see [[Producer Configuration|Producer-Configuration]]): case-insensitive
keys, `Hosts` required, invariant TimeSpans, invalid values throw, keys meant for producers are ignored.

| Key | Type | Default | Description |
|---|---|---|---|
| `Hosts` | list | **required** | Servers to consume from. |
| `MaxConcurrency` | int | 1 | Maximum jobs (or batches) handled at the same time. See [Concurrency](#concurrency). |
| `ConcurrencyStrategy` | enum | `AcrossServers` | What `MaxConcurrency` applies to. See [Concurrency](#concurrency). |
| `CreateScope` | bool | `true` | One DI scope per job. See [[Handlers]]. |
| `Connections` | int | 1 | Connections per server, kept open permanently. |
| `UsePreSleep` | bool | `true` | When idle, ask the server to wake the worker up when a job arrives (no polling). |
| `PollingDelay` | TimeSpan | 00:00:01 | Delay between polls when `UsePreSleep` is false. |
| `ReconnectTimeout` | TimeSpan | 00:00:03 | Delay before reconnecting after a failure. |
| `ConnectionTimeout` | TimeSpan | 00:00:05 | TCP connect timeout. |
| `SendTimeout` | TimeSpan | 00:00:05 | Timeout for sending a packet. |
| `ReceiveTimeout` | TimeSpan | 00:00:30 | Maximum wait for the reply to a job request; no reply means the connection is dead and the worker reconnects. Also the longest idle wait between wake-ups. |
| `TcpKeepAliveTime` | TimeSpan | 00:00:30 | Idle time before TCP keep-alive probes (every 5 s, 3 attempts). `00:00:00` disables keep-alive. |

## Concurrency

`MaxConcurrency` limits how many handler invocations run at once. A batch counts as one.

| `ConcurrencyStrategy` | The limit applies to | Effective maximum |
|---|---|---|
| `AcrossServers` (default) | the whole worker | `MaxConcurrency` |
| `PerServer` | all connections to one server | `MaxConcurrency × servers` |
| `PerConnection` | each connection | `MaxConcurrency × servers × Connections` |

When the limit is reached, a connection that has received a job waits for a free slot before asking for more, so
work isn't hoarded. More `Connections` let a worker receive jobs faster from a busy server, and they never raise the
limit under `AcrossServers`.

## Configuration sections

```json
{
  "GearQueue": {
    "Worker": {
      "MaxConcurrency": 20,
      "Hosts": [
        {
          "Host": { "Hostname": "gearman1", "Port": 4730, "ReceiveTimeout": "00:00:30" },
          "Connections": 2
        },
        {
          "Host": { "Hostname": "gearman2" }
        }
      ]
    }
  }
}
```

```csharp
g.AddWorker(builder.Configuration.GetSection("GearQueue:Worker"))
    .SetHandler<ResizeImageHandler>("resize-image");
```

| Property | Description |
|---|---|
| `MaxConcurrency`, `ConcurrencyStrategy`, `CreateScope` | As above. |
| `Hosts[]` | One entry per server, at least one. |
| `Hosts[].Host.Hostname` | **Required.** |
| `Hosts[].Host.Port` | Default 4730. |
| `Hosts[].Host.ConnectionTimeout`, `SendTimeout`, `ReceiveTimeout`, `TcpKeepAliveTime` | As above. |
| `Hosts[].Connections`, `UsePreSleep`, `PollingDelay`, `ReconnectTimeout` | As above. |

## In code

```csharp
g.AddWorker(options =>
{
    options.MaxConcurrency = 20;
    options.Hosts =
    [
        new WorkerHostsOptions
        {
            Host = new HostOptions { Hostname = "gearman1" },
            Connections = 2,
        }
    ];
})
.SetHandler<ResizeImageHandler>("resize-image");
```

The connection string and section overloads also accept an `Action<WorkerOptions>` applied afterwards, and
`SetDefaultWorkerOptions(Action<WorkerOptions>)` applies to every worker. Every worker needs at least one handler;
options are validated when the worker is created.

## Lifecycle

- **Startup**: each connection connects, registers its functions (`CAN_DO`) and starts asking for jobs. An
  unreachable server doesn't stop the application: the connection keeps retrying every `ReconnectTimeout`.
- **Running**: connection failures, timeouts and protocol errors are logged and followed by a reconnect. A connection
  never stops on its own. See [[Reliability]].
- **Shutdown** (host stopping): no new jobs start, running jobs finish and report their result (their
  `CancellationToken` is cancelled), then the connections close. Jobs received but not started go back to the server.
  The host's shutdown timeout (`HostOptions.ShutdownTimeout`) bounds how long this takes.

## Without dependency injection

```csharp
var worker = new Worker(
    ConnectionStringParser.ParseToWorkerOptions("Hosts=localhost"),
    // HandlerExecutionMiddleware creates a handler per job with Activator: handlers need a parameterless constructor
    new WorkerPipeline([new HandlerExecutionMiddleware(loggerFactory)]),
    new Dictionary<string, HandlerOptions>
    {
        ["cleanup"] = new() { Type = typeof(CleanupHandler) },
    },
    loggerFactory);

await worker.Start(stoppingToken);   // returns after shutdown completed
```
