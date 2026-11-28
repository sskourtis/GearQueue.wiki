# Producer configuration

## Connection strings

```csharp
builder.Services.AddGearQueue(g =>
{
    g.AddProducer("Hosts=gearman1:4730,gearman2:4730; MaxConnections=20; DistributionStrategy=PrimaryWithFailover");

    // or from configuration
    g.AddProducer(builder.Configuration.GetConnectionString("Producer")!);
});
```

Rules:

- `Key=Value` pairs separated by `;`. Keys and enum values are **case-insensitive**.
- `Hosts` is required: comma-separated `host[:port]` (default port 4730). IPv6 addresses go in brackets:
  `[::1]:4730`.
- Every other key sets the option of the same name **on every host**.
- TimeSpans use the invariant format `[d.]hh:mm:ss[.fff]`, e.g. `00:00:30` or `00:00:00.500`.
- A value that can't be parsed throws `FormatException` at startup. Keys that don't apply to producers are ignored,
  so one connection string can be shared by a producer and a worker.

| Key | Type | Default | Description |
|---|---|---|---|
| `Hosts` | list | **required** | Servers to connect to. One connection pool per server. |
| `DistributionStrategy` | enum | `RoundRobin` | `RoundRobin`, `Random` or `PrimaryWithFailover`. See [[Producers]]. |
| `MaxConnections` | int | 50 | Maximum connections per server. |
| `NewConnectionTimeout` | TimeSpan | 00:00:10 | How long `Produce` waits for a free connection when all are busy (then returns `false`). |
| `ConnectionMaxAge` | TimeSpan | 00:10:00 | Connections older than this are closed instead of reused. |
| `HealthErrorThreshold` | int | 5 | Consecutive failures after which a server is marked unhealthy. |
| `HealthCheckInterval` | TimeSpan | 00:00:05 | How often an unhealthy server gets a new attempt. |
| `ConnectionTimeout` | TimeSpan | 00:00:05 | TCP connect timeout. |
| `SendTimeout` | TimeSpan | 00:00:05 | Timeout for sending a job. |
| `ReceiveTimeout` | TimeSpan | 00:00:30 | Timeout for the server's reply to a submission. |
| `TcpKeepAliveTime` | TimeSpan | 00:00:30 | Idle time before TCP keep-alive probes (every 5 s, 3 attempts). `00:00:00` disables keep-alive. |

## Configuration sections

```json
{
  "GearQueue": {
    "Producer": {
      "DistributionStrategy": "RoundRobin",
      "ConnectionPools": [
        {
          "Host": { "Hostname": "gearman1", "Port": 4730, "ReceiveTimeout": "00:00:10" },
          "MaxConnections": 20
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
g.AddProducer(builder.Configuration.GetSection("GearQueue:Producer"));
```

Sections allow different settings per server.

| Property | Description |
|---|---|
| `DistributionStrategy` | As above. |
| `ConnectionPools[]` | One entry per server, at least one. |
| `ConnectionPools[].Host.Hostname` | **Required.** Hostname or IP address. |
| `ConnectionPools[].Host.Port` | Default 4730. |
| `ConnectionPools[].Host.ConnectionTimeout`, `SendTimeout`, `ReceiveTimeout`, `TcpKeepAliveTime` | As above. |
| `ConnectionPools[].MaxConnections`, `NewConnectionTimeout`, `ConnectionMaxAge`, `HealthErrorThreshold`, `HealthCheckInterval` | As above. |

## In code

```csharp
g.AddProducer(options =>
{
    options.DistributionStrategy = DistributionStrategy.RoundRobin;
    options.ConnectionPools =
    [
        new ConnectionPoolOptions
        {
            Host = new HostOptions { Hostname = "gearman1", Port = 4730 },
            MaxConnections = 20,
        }
    ];
});
```

Every `AddProducer` / `AddNamedProducer` overload also takes an optional `Action<ProducerOptions>` that runs after
the connection string or section was applied, and an optional serializer. `SetDefaultProducerOptions(Action<ProducerOptions>)`
applies to every producer before its own action.

Options are validated when the producer is created; invalid values (non-positive timeouts or limits, no servers,
an invalid hostname or port) throw `InvalidOperationException` listing every problem.
