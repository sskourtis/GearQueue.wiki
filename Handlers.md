# Handlers

Handlers are user-defined and will called by the worker when a new job is received.

Do define a handler, implement the interface `IHandler`. This interfaces contains the method `Handle` which will be called once for each job.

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


