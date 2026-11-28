# Producers

A producer submits **background jobs** to a gearman job server. Register and configure one first
(see [[Producer Configuration|Producer-Configuration]]), then inject `IProducer`.

## Submitting jobs

```csharp
public interface IProducer
{
    Task<bool> Produce(string functionName, byte[] data, CancellationToken cancellationToken = default);
    Task<bool> Produce(string functionName, byte[] data, JobOptions options, CancellationToken cancellationToken = default);
    Task<bool> Produce<T>(string functionName, T job, CancellationToken cancellationToken = default);
    Task<bool> Produce<T>(string functionName, T job, JobOptions options, CancellationToken cancellationToken = default);
}
```

The generic overloads serialize `job` with the producer's serializer (System.Text.Json unless configured otherwise,
see [[Serialization]]).

### What the result means

| Outcome | Result |
|---|---|
| A job server confirmed the job (`JOB_CREATED`) | `true` |
| The server rejected it (`ERROR`, e.g. a unique ID that is too long) | `false`, logged with the server's error code |
| No reply within `ReceiveTimeout`, connection refused, connect/send timeout, any socket error | `false` |
| All connections of the pool busy for `NewConnectionTimeout` | `false` |
| `cancellationToken` cancelled | throws `OperationCanceledException` |
| Invalid arguments (e.g. unique ID over 64 bytes) | throws `ArgumentException`, nothing is sent |

With several servers, a failure on one server makes the producer try the next one before returning `false`
(see [Multiple servers](#multiple-servers)). `false` means **nothing was queued**: retry or report the failure.

GearQueue only submits **background** jobs: the producer doesn't wait for, or receive, the job's result.

## Job options

```csharp
await producer.Produce("resize-image", data, new JobOptions
{
    Priority = JobPriority.High,
    BatchKey = "tenant-42",
    UniqueId = "image-1234",
});
```

| Option | Default | Description |
|---|---|---|
| `Priority` | `Normal` | `High`, `Normal` or `Low`: gearman queues per priority and hands out higher priorities first. |
| `BatchKey` | `null` | Groups jobs for batch handlers registered with `ByKey = true` (see [[Handlers]]). |
| `UniqueId` | `null` (random) | Gearman unique ID, used by the server for **de-duplication** (see below). |

### Unique IDs and de-duplication

While a job with the same **function name and unique ID** is queued *or running*, gearmand doesn't create a new job:
the second submission is answered with the handle of the existing job and **its payload is discarded**. `Produce`
still returns `true`.

- Leave `UniqueId` unset (a random ID is generated) unless coalescing duplicate submissions is what you want, e.g.
  "rebuild the search index for document 1234" submitted many times in a row.
- Don't use it as a tracing or correlation ID.
- The batch key travels inside the unique ID. Together they are limited to **64 bytes** (UTF-8, the gearmand limit,
  `JobOptions.MaxUniqueIdBytes`). Without a `UniqueId` the generated one takes 32 characters, leaving 31 bytes for
  the batch key. Longer values throw `ArgumentException` before anything is sent.

## Typed producers

A typed producer binds a job type to a function name and serializes for you:

```csharp
public interface IProducer<in T>
{
    Task<bool> Produce(T job, CancellationToken cancellationToken = default);
    Task<bool> Produce(T job, JobOptions options, CancellationToken cancellationToken = default);
}
```

Register them explicitly or by scanning an assembly for the `[GearQueueJob]` attribute:

```csharp
[GearQueueJob("send-email")]
public record SendEmail(string To, string Subject);

builder.Services.AddGearQueue(g =>
{
    g.AddProducer(builder.Configuration.GetConnectionString("Producer")!);

    // Every type with [GearQueueJob] in the assembly
    g.RegisterTypedProducerFromAssembly(typeof(Program).Assembly);

    // Or one by one
    g.RegisterTypedProducer<ResizeImage>("resize-image");
});

public class SignupService(IProducer<SendEmail> emails) { ... }
```

Both methods accept an optional serializer, and an overload taking a producer name to use a
[named producer](#named-producers) instead of the default one.

## Named producers

To submit to different job servers (or with different settings), register named producers next to (or instead of)
the default one:

```csharp
g.AddProducer(builder.Configuration.GetConnectionString("Default")!);
g.AddNamedProducer("reports", builder.Configuration.GetConnectionString("Reports")!);
```

`IProducer` is always the default producer. Use `IProducerFactory` for the others:

```csharp
public interface IProducerFactory
{
    IProducer? Get(string name = "default");   // null when there is no producer with that name
    IProducer GetRequired(string name);         // throws InvalidOperationException
}
```

`"default"` returns the producer registered with `AddProducer`. Named producers can also be configured with a
configuration section (`AddNamedProducer(name, section)`) or in code (`AddNameProducer(name, options => ...)`).

## Multiple servers

A producer keeps one connection pool per server. `DistributionStrategy` picks the first server to try:

| Strategy | Behaviour |
|---|---|
| `RoundRobin` (default) | Rotates through the servers. |
| `Random` | Picks a random server for each job. |
| `PrimaryWithFailover` | Uses one server until it fails, then switches to the next one, which becomes the new primary (logged once per switch). |

If the chosen server fails, the producer tries the others in order before returning `false`.

### Health tracking

Each pool counts consecutive failures. After `HealthErrorThreshold` failures the server is marked **unhealthy**:
the producer skips it and closes its idle connections. Once `HealthCheckInterval` has passed since its last failure,
submissions are attempted on it again: the first success marks it healthy, another failure restarts the interval.
With a single server, health tracking never blocks submissions.

### Connection pooling

Connections are created on demand up to `MaxConnections` per server and reused. A connection is **never reused**
when its state is uncertain: after a timeout, a partial send or receive, an unexpected reply, or when the server
closed it while idle (e.g. after a restart). Connections older than `ConnectionMaxAge` are replaced.

## Without dependency injection

```csharp
var options = ConnectionStringParser.ParseToProducerOptions("Hosts=localhost:4730");

using var producer = new Producer(options, loggerFactory)   // optional: serializer, metrics collector
{
    Name = "default",
};

await producer.Produce("send-email", new SendEmail("ada@example.com", "Hello"));
```

Producers are thread-safe and meant to be long-lived (one per application). Dispose them on shutdown to close their
connections; the DI container does this for registered producers.
