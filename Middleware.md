# Middleware

Every job (or batch) goes through a pipeline of middlewares before reaching its handler, like ASP.NET Core
middleware. Use it for cross-cutting concerns: logging, tracing, timing, error handling, retries.

```csharp
public interface IGearQueueMiddleware
{
    Task InvokeAsync(JobContext context, WorkerDelegate? next = null);
}

public delegate Task WorkerDelegate(JobContext context);
```

## Writing a middleware

```csharp
public class TimingMiddleware(ILogger<TimingMiddleware> logger) : IGearQueueMiddleware
{
    public async Task InvokeAsync(JobContext context, WorkerDelegate? next = null)
    {
        var started = Stopwatch.GetTimestamp();

        await next!(context);   // the rest of the pipeline, ending with the handler

        logger.LogInformation("{Function} finished with {Result} in {Elapsed}",
            context.FunctionName, context.Result, Stopwatch.GetElapsedTime(started));
    }
}
```

- Call `next(context)` to continue. Not calling it skips the handler; set a result with `context.SetResult(...)`,
  otherwise the job reports `PermanentFailure`.
- After `next` returns, `context.Result` holds the handler's result and can be inspected or replaced.
- An exception that escapes the pipeline is logged and reported as `PermanentFailure`.
- Batches go through the pipeline once, with `context.IsBatch = true`.

## Registering

```csharp
g.AddWorker(builder.Configuration.GetConnectionString("Worker")!)
    .SetHandler<ResizeImageHandler>("resize-image")
    .SetPipeline(p => p
        .Use<TimingMiddleware>()
        .Use<ErrorReportingMiddleware>());
```

- Middlewares run in registration order; the handler always runs last.
- Each worker has its own pipeline.
- Middlewares are resolved from the container **once, when the worker starts**, and shared by all jobs, so treat
  them as singletons: don't inject scoped services into them. Inside a job, scoped services belong in the handler
  (which runs in the job's scope, see [[Handlers]]).
