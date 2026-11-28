# GearQueue

GearQueue is a C# client library for the [Gearman Job Server](http://gearman.org/): producers that submit background
jobs and workers that consume them, with connection pooling, multi-server support, batching, middleware, dependency
injection and metrics.

## Packages

| Package | Purpose |
|---|---|
| `GearQueue` | Producers, workers, protocol, System.Text.Json serializer |
| `GearQueue.DependencyInjection` | `AddGearQueue` registration, hosted worker service, DI-resolved handlers |
| `GearQueue.PrometheusNet` | Prometheus metrics collector |
| `GearQueue.Newtonsoft.Json` | Newtonsoft.Json serializer |
| `GearQueue.ProtoBufNet` | protobuf-net serializer |

```bash
dotnet add package GearQueue
dotnet add package GearQueue.DependencyInjection
```

All packages target .NET 8, 9 and 10.

## Quick start

```csharp
[GearQueueJob("send-email")]
public record SendEmail(string To, string Subject);

public class SendEmailHandler(IEmailClient client) : AbstractHandler<SendEmail>
{
    public override async Task<JobResult> Handle(SendEmail job, JobContext context)
    {
        await client.Send(job.To, job.Subject, context.CancellationToken);
        return JobResult.Success;
    }
}

builder.Services.AddGearQueue(g =>
{
    g.AddProducer("Hosts=localhost:4730");

    g.AddWorker("Hosts=localhost:4730; MaxConcurrency=10")
        .SetHandler<SendEmailHandler>("send-email");

    g.RegisterTypedProducerFromAssembly(typeof(Program).Assembly);
});

// anywhere: inject IProducer<SendEmail>
bool submitted = await producer.Produce(new SendEmail("ada@example.com", "Hello"));
```

## Pages

- [[Producers]]: submitting jobs, job options, typed and named producers, multiple servers
- [[Producer Configuration|Producer-Configuration]]: connection strings and all producer options
- [[Handlers]]: writing handlers, job results, batch handlers, DI lifetimes
- [[Worker Configuration|Worker-Configuration]]: connection strings, concurrency, all worker options
- [[Middleware]]: the worker pipeline
- [[Serialization]]: built-in and custom serializers
- [[Metrics]]: metrics collector and Prometheus integration
- [[Reliability]]: delivery guarantees, failure handling, reconnection and shutdown

## Key behaviours at a glance

- `Produce` returns `true` once a job server accepted the job and `false` when none did; it throws only for invalid
  arguments and cancellation.
- `JobResult.Failure` and `JobResult.PermanentFailure` both drop the job: gearman has **no retries**.
- Delivery is **at-least-once**: make handlers idempotent.
- `JobOptions.UniqueId` **de-duplicates** jobs; leave it unset unless that's what you want.
- Each job runs in its own DI scope by default.
- On shutdown running jobs finish; jobs received but not started go back to the server.
