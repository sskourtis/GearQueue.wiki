# Handlers

A handler processes the jobs of one or more gearman functions. Workers call it once per job, or once per batch for
[batch handlers](#batch-handlers).

## Writing a handler

```csharp
public class ResizeImageHandler(IImageStore store) : IHandler
{
    public async Task<JobResult> Handle(JobContext context)
    {
        var image = context.ToJob<ResizeImage>();   // or read the raw bytes: context.Data

        await store.Resize(image.Id, image.Width, context.CancellationToken);

        return JobResult.Success;
    }
}
```

Typed handlers deserialize the payload for you (with the handler's serializer, see [[Serialization]]):

```csharp
public class ResizeImageHandler(IImageStore store) : AbstractHandler<ResizeImage>
{
    public override async Task<JobResult> Handle(ResizeImage job, JobContext context)
    {
        await store.Resize(job.Id, job.Width, context.CancellationToken);
        return JobResult.Success;
    }
}
```

### JobContext

| Member | Description |
|---|---|
| `Data` | Raw job payload (`ReadOnlySpan<byte>`) as submitted. Not available on a batch context. |
| `ToJob<T>()` | Deserializes `Data` with the handler's serializer. |
| `FunctionName` | Gearman function name. |
| `CancellationToken` | Cancelled when the worker shuts down. Pass it to I/O. |
| `IsBatch` / `Batches` | For batch handlers: one `JobContext` per job of the batch. |
| `BatchKey` | The batch key of a keyed batch, otherwise `null`. |
| `HandlerType` | The registered handler type. |
| `Result` / `SetResult()` | The result set by the pipeline. Mostly useful in [[Middleware]]. |

## Job results

| Result | Sent to gearman | What happens to the job |
|---|---|---|
| `JobResult.Success` | `WORK_COMPLETE` | Removed. |
| `JobResult.Failure` | `WORK_FAIL` | **Removed. There is no automatic retry.** |
| `JobResult.PermanentFailure` | `WORK_FAIL` | Removed. |

The two failure values are reported the same way: gearman has no retries for background jobs. The distinction is
kept for metrics and middleware (e.g. a retrying middleware should only retry `Failure`). A handler that **throws**,
or a pipeline that never sets a result, reports `PermanentFailure`.

To retry:

- **Short, transient failures** (timeouts, deadlocks, throttling): retry inside the handler, e.g. with Polly, while the
  job is still assigned. Keep it short: the job occupies an execution slot while it waits.
- **Durable retries** (minutes, hours): inject `IProducer`, submit a new job (with your own attempt counter in the
  payload) and return `Success`.

### Run-more-than-once

A job whose result never reaches the server is requeued and handed to a worker again: the worker crashed or was
killed, the connection dropped, the result couldn't be sent. **Handlers should be idempotent.** See [[Reliability]].

## Registering handlers

```csharp
builder.Services.AddGearQueue(g =>
{
    g.AddWorker(builder.Configuration.GetConnectionString("Worker")!)
        .SetHandler<ResizeImageHandler>("resize-image")
        .SetHandler<SendEmailHandler>("send-email", ServiceLifetime.Scoped);
});
```

- A worker can serve any number of functions. Registering several functions on one worker? Start gearmand with
  `--round-robin` (`-R`), otherwise the server hands out jobs in the order the worker registered its functions and
  later functions can starve.
- `SetHandler<T>(function, lifetime)` registers `T` in the container with the given lifetime (default `Transient`).
  Overloads take a serializer for this handler.

### Dependency injection scopes

By default (`WorkerOptions.CreateScope = true`) every job, or every batch, runs in **its own DI scope**:

- the handler is resolved from that scope, so scoped dependencies (e.g. an EF Core `DbContext`) are created for the
  job and never shared between concurrent jobs;
- the scope, and everything disposable it created, is disposed (asynchronously) when the job completes.

With `CreateScope = false`, handlers are resolved from the root service provider. Scoped dependencies then behave like
singletons shared by all jobs, and transient disposables are only released when the application stops (they
accumulate). Only disable scopes when the handler's whole dependency graph is singleton.

## Batch handlers

A batch handler receives many jobs at once, e.g. to write them to a database in one round trip.

```csharp
g.AddWorker(builder.Configuration.GetConnectionString("Worker")!)
    .SetBatchHandler<IndexDocumentsHandler>("index-document", new BatchOptions
    {
        Size = 100,
        TimeLimit = TimeSpan.FromSeconds(2),
        ByKey = true,
    });
```

| Option | Description |
|---|---|
| `Size` | **Required**, at least 1. Maximum jobs per invocation. |
| `TimeLimit` | **Required**, greater than zero. Maximum wait for a batch to fill, from its first job. When it elapses the handler gets the incomplete batch. |
| `ByKey` | Default `false`. Group jobs into separate batches by `JobOptions.BatchKey` (jobs without a key form their own group). |

Invalid options throw `ArgumentException` when registering (`SetBatchHandler`) or when the worker starts.

```csharp
public class IndexDocumentsHandler(ISearchIndex index) : AbstractBatchHandler<Document>
{
    public override async Task<JobResult> Handle(IEnumerable<Document> documents, JobContext context)
    {
        // context.BatchKey is the key when ByKey = true
        await index.Upsert(documents, context.CancellationToken);
        return JobResult.Success;
    }
}
```

With `IHandler`, iterate `context.Batches`; each entry is a regular `JobContext`.

- The result applies to **every job of the batch**.
- Jobs waiting for a batch to fill are already assigned to the worker. If the worker stops before the batch is
  handled, they go back to the server.
- Use `ConcurrencyStrategy.AcrossServers` (the default) so a batch can be filled from every connection and server.
  With other strategies, batches only fill from one server or connection (a warning is logged).
