# Serialization

Typed producers (`IProducer<T>`, `Produce<T>`) serialize jobs and typed handlers (`AbstractHandler<T>`,
`AbstractBatchHandler<T>`, `JobContext.ToJob<T>()`) deserialize them with an `IGearQueueJobSerializer`:

```csharp
public interface IGearQueueJobSerializer
{
    T Deserialize<T>(ReadOnlySpan<byte> jobData);
    byte[] Serialize<T>(T job);
}
```

| Serializer | Package | Notes |
|---|---|---|
| `GearQueueJsonJobSerializer` | `GearQueue` | **Default.** System.Text.Json, nulls omitted. Accepts custom `JsonSerializerOptions`. |
| `GearQueueNewtonsoftJsonJobSerializer` | `GearQueue.Newtonsoft.Json` | Accepts custom `JsonSerializerSettings`. |
| `GearQueueProtoBufJobSerializer` | `GearQueue.ProtoBufNet` | protobuf-net; job types need `[ProtoContract]`. |

Producers and workers must agree on the format.

## Choosing a serializer

Without any configuration, everything uses `GearQueueJsonJobSerializer`. To change it:

```csharp
builder.Services.AddGearQueue(g =>
{
    // For every producer, typed producer and handler without its own serializer
    g.SetDefaultSerializer(new GearQueueNewtonsoftJsonJobSerializer());

    // Per producer
    g.AddProducer(connectionString, serializer: new GearQueueProtoBufJobSerializer());

    // Per typed producer
    g.RegisterTypedProducer<Thumbnail>("thumbnail", new GearQueueProtoBufJobSerializer());

    // Per handler
    g.AddWorker(connectionString)
        .SetHandler<ThumbnailHandler>("thumbnail", new GearQueueProtoBufJobSerializer());
});
```

Implement `IGearQueueJobSerializer` for any other format. Untyped APIs (`Produce(string, byte[])`, `JobContext.Data`)
never use a serializer.
