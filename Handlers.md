# Handlers

Handlers are user-defined and will be called by the worker when a new job is received.

To define a handler, implement the interface `IHandler`. This interfaces contains the method `Handle` which will be called once for each job.

```csharp
public class ExampleHandler : IHandler
{
    public async Task<JobResult> Handle(JobContext context)
    {
        return JobResult.Success;
    }
}
```

`JobContext` contains the relevant job information needed for processing

| Name | Type | Description|
|------|------|------------|
| Data | ReadOnlySpan<byte> | Raw job data, as sent by the producer |
| FunctionName | string | gearman function name |
| CancellationToken | CancellationToken | Used by the worker for graceful shutdown |

## Typed Handlers

Typed handlers use the configured serializer in order to deserialize the job data into a specific C# type.

Do define a typed handler, create a class that extends `AbstractHandler<T>` and provide the custom C# Type in the generic parameter. The abstract class expects the `Handle` method to be implement, which contains the deserialize object as a parameter.

```csharp
public class ExampleHandler : AbstractHandler<JobContract>
{
    public override Task<JobResult> Handle(JobContract job, JobContext context)
    {        
        return Task.FromResult(JobResult.Success);
    }
}
```


## Registering Handlers

Handlers must be registered during dependency injection to a worker. For each handler specify the handler type, the gearman function and optionally the service lifetime desired.

```csharp
g.AddWorker(builder.Configuration.GetConnectionString("Worker"))
  .SetHandler<ExampleHandler>("test-function", ServiceLifetime.Singleton)
  .SetHandler<SecondaryExampleHandler>("test-function-2", ServiceLifetime.Singleton)
```

A worker can handler multiple handler registration to multiple gearman functions. 

> [!WARNING]  
> Be aware that Gearman Job Server by default assigns work in the order of functions added by the worker. So if multiple functions are used per worker, make sure to set "--round-robin" to the gearman job server arguments.
>
> This cannot be changed by the library


# Batch Handlers

A handler can also be registered as a "BatchHandler", which means that it will be called for many jobs at a time.

```csharp
g.AddWorker(builder.Configuration.GetConnectionString("Worker"))
  .SetBatchHandler<ExampleBatchHandler>("test-batch-function", new BatchOptions
  {
      Size = 10,
      TimeLimit = TimeSpan.FromSeconds(5),
      ByKey = true
  })
```

When registering a batch handler you must define:
- `Size` **required**. This is the maximum amount of jobs to batched in a single handler invocation.
- `TimeLimit` **required**. This is the maximum amount of time to wait for a batch to reach the maximum size. If the time limit is reached before the batch reaches the maximum size then the handler will be called with an incomplete batch.
- `ByKey` *optional* default is **false**. Whether the worker must batch jobs based on the key. Batching by key requires that the jobs are submitted with a key, otherwise all jobs will go under the `null` key.

## Batch Handler Registration

Batch handlers are regular handlers, with the difference being that the `batchContext` argument will contain values in the `JobContext[] Batches` field.


```csharp
public class ExampleHandler : IHandler
{
    public Task<JobResult> Handle(JobContext batchContext)
    {
        Console.WriteLine($"Received for key:{batchContext.BatchKey}");

        foreach (var jobContext in batchContext.Batches)
        {
            // access jobContext as usual
        }
        
        return Task.FromResult(JobResult.Success);
    }
}
```

Typed handlers are also supported by inheriting the abstract class `AbstractBatchHandler`

```csharp
public class ExampleBatchHandler : AbstractBatchHandler<JobContract>
{
    public override Task<JobResult> Handle(IEnumerable<JobContract> jobs, JobContext context)
    {
        return Task.FromResult(JobResult.Success);
    }
}
```