# Producers

Producers submit jobs to the gearman job server in order to be picked up by a worker for processing.

The first step is to register and configure the producer, more on that [here](https://github.com/sskourtis/GearQueue/wiki/Producer-Configuration).

Afterwards, simply inject `IProducer` and use the method

```csharp
/// <summary>
/// Create a new gearman job for the given function with the given job data.
/// </summary>
/// <param name="functionName">Gearman function name</param>
/// <param name="data">Job data</param>
/// <param name="cancellationToken">Optional cancellation token</param>
/// <returns>true if the job was successfully submitted to the gearman job server</returns>
Task<bool> Produce(string functionName, byte[] data, CancellationToken cancellationToken = default);

/// <summary>
/// Create a new gearman job for the given function with the given job data.
/// </summary>
/// <param name="functionName">Gearman function name</param>
/// <param name="data">Job data</param>
/// <param name="options">Extra submission options</param>
/// <param name="cancellationToken">Optional cancellation token</param>
/// <returns>true if the job was successfully submitted to the gearman job server</returns>
Task<bool> Produce(string functionName, byte[] data, JobOptions options, CancellationToken cancellationToken = default);
```

## Job Options

During submission you can optionally specify `JobOptions` and provider custom values for the following:
- `CorrelationId` - default `Guid.NewGuid()`. It is sent inside the `unique_id` expected by gearman, which is used for job de-duplication.
- `BatchKey` - default `null`. It is used to separate jobs by this key when batching.  
- `Priority` - default `JobPriority.Normal`. It is used by the gearman binary protocol, other values are `High` and `Low`

## Serialization

If a default or producer specific serializer is defined, then the following methods are also available which accept a generic parameter that is serialized to a byte array before being sent to the gearman job server.

```csharp
/// <summary>
/// Create a new gearman job for the given function with the given job data.
/// </summary>
/// <param name="functionName">Gearman function name</param>
/// <param name="job">Job</param>
/// <param name="cancellationToken">Optional cancellation token</param>
/// <returns>true if the job was successfully submitted to the gearman job server</returns>
Task<bool> Produce<T>(string functionName, T job, CancellationToken cancellationToken = default);

/// <summary>
/// Create a new gearman job for the given function with the given job data.
/// </summary>
/// <param name="functionName">Gearman function name</param>
/// <param name="job">Job</param>
/// <param name="options">Extra submission options</param>
/// <param name="cancellationToken">Optional cancellation token</param>
/// <returns>true if the job was successfully submitted to the gearman job server</returns>
Task<bool> Produce<T>(string functionName, T job, JobOptions options, CancellationToken cancellationToken = default);
```

Define a default serializer
```csharp
g.SetDefaultSerializer(new GearQueueJsonJobSerializer());
```

or provide the serializer directly in the producer registration

```csharp
g.AddProducer(builder.Configuration.GetConnectionString("Producer")!, null, new GearQueueJsonJobSerializer());
```

# Named Producers

If the user code requires to have more than one producers with different configuration (perhaps connecting to different job servers) then "named" producers must be used.

To do so use the `AddNamedProducer` variant when registering producers. This method accepts a producer name as the first parameter, the rest of the arguments are the sames as the default `AddProducer` methods.

```
// Default
g.AddProducer(builder.Configuration.GetConnectionString("Default"));

g.AddNamedProducer("primary", builder.Configuration.GetConnectionString("ProducerA"));

g.AddNamedProducer("secondary", builder.Configuration.GetConnectionString("ProducerB"));
```

When injecting `IProducer` directly, it will always return the default producer. In order to get access to a named producer use inject `IProducerFactory` which provides two methods `IProducer? Get(string name = "default")` and `IProducer GetRequired(string name)`

```csharp
// Returns `null` if there is no producer with the given name
var producer = factory.Get("primary");

if (producer == null)
{
    // Do something with the error
}
        
// Throws if there is no producer with the given name
producer = factory.GetRequired("secondary");
```

## Typed Producers

