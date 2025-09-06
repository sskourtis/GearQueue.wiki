# Configuration

## Minimal Configuration using connection strings

The easiest way to configure GearQueue is using connection strings. This method supports basic configuration options that cover most use cases.

**Program.cs:**
```csharp
builder.Services.AddGearQueue(g =>
{
    // Define it when adding a producer
    g.AddProducer("Hosts=localhost; MaxConnections=10;");

    // or even better load it from configuration
    g.AddProducer(builder.Configuration.GetConnectionString("Producer"));
});
```

**Supported Options:**

| Option                                   | Data Type | Description                                                                                                                                                            |
|------------------------------------------|-----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Hosts                                    | string    | Comma seprated list of hosts to connect to. A connection pool will be created per host. <br/> <br/> e.g. "Hosts=localhost:4731,localhost:4732" <br/><br/> **required** |
| ConnectionTimeout | TimeSpan  | Timeout when when creating new connections (applies to all hosts) <br/><br/> default: 5 seconds                                                                        |
| ReceiveTimeout    | TimeSpan  | Timeout when receiving data from socket (applies to all hosts)<br/><br/> default: 30 seconds                                                                           |
| SendTimeout       | TimeSpan  | Timeout when sending data from socket (applies to all hosts)<br/><br/> default: 5 seconds                                                                              |
| ConnectionMaxAge       | TimeSpan  | Maximum time that a connection will be kept in the pool <br/><br/> default: 10 minutes                                                                                 |
| NewConnectionTimeout   | TimeSpan  | Max time to wait for a connection when the pool is full <br/><br/> default: 10 seconds                                                                                 |
| MaxConnections         | int       | Maximum connections in the pool (per host) <br/><br/> default: 50                                                                                                      |
| HealthErrorThreshold   | int       | The number of errors after which a pool is marked as unhealthy. GearQueue will stop sending jobs to this pool. <br/><br/> default: 5                                   |
| HealthCheckInterval | TimeSpan  | The time interval for health checks performed to unhealthy pools <br/><br/> default: 5 seconds                                                                       |


## Advanced Configuration

For more complex cases, the library also offers configuring the full options data model.

**appsettings.json:**
```json
{
  "GearQueue": {
    "Producer": {
      "ConnectionPools": [
        {
          "Host": {
            "Hostname": "localhost",
            "Port": 4730
          },
          "MaxConnections": 10,
        }
      ],
      "DistributionStrategy": "RoundRobin"
    }
  }
}
```

**Program.cs:**
```csharp
builder.Services.AddGearQueue(g =>
{
    // Load the model using a configuration section
    g.AddProducer(builder.Configuration.GetSection("GearQueue:Producer"));

    // Or set it up in code
    g.AddProducer(options =>
    {
        options.ConnectionPools =
        [
            new ConnectionPoolOptions
            {
                Host = new HostOptions
                {
                    Hostname = "localhost",
                    Port = 4730,
                },
                MaxConnections = 10,
            }
        ];

        options.DistributionStrategy = DistributionStrategy.RoundRobin;
    });
});
```

**Supported Options:**

| Option                          | Data Type | Description                                                                                                                                                                                                   |
|---------------------------------|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| DistributionStrategy            | Enum      | Control the way the producer will pick which connection pool to use when multiple are defined.<br/>Possible options<br/>- RoundRobin (_Default_)<br/>- Random<br/>- PrimaryWithFailover<br/><br/>**required** |
| ConnectionPools                 | list      | Define the number of connection pools/hosts to connect to.<br/><br/>**required**, at least one                                                                                                                |
| ConnectionPools[].Host.Hostname          | string    | Gearman job server hostname <br/><br/>**required**                                                                                   |
| ConnectionPools[].Host.Port              | int       | Gearman job server port <br/><br/>**required**                                                                                       |
| ConnectionPools[].Host.ConnectionTimeout | TimeSpan  | Timeout when when creating new connections <br/><br/> default: 5 seconds                                                                                                                                      |
| ConnectionPools[].Host.ReceiveTimeout | TimeSpan  | Timeout when receiving data from socket <br/><br/> default: 30 seconds                                                                                                                                        |
| ConnectionPools[].Host.SendTimeout | TimeSpan  | Timeout when sending data from socket <br/><br/> default: 5 seconds                                                                                                                                           |
| ConnectionPools[].ConnectionMaxAge | TimeSpan  | Maximum time that a connection will be kept in the pool <br/><br/> default: 10 minutes                                                                                                                        |
| ConnectionPools[].NewConnectionTimeout | TimeSpan  | Max time to wait for a connection when the pool is full <br/><br/> default: 10 seconds                                                                                                                        |
| ConnectionPools[].MaxConnections | int       | Maximum connections in the pool <br/><br/> default: 50                                                                                                                                                        |
| ConnectionPools[].HealthErrorThreshold | int       | The number of errors after which a pool is marked as unhealthy. GearQueue will stop sending jobs to this pool. <br/><br/> default: 5                                                                          |
| ConnectionPools[].HealthCheckInterval | TimeSpan  | The time interval for health checks performed to unhealthy pools <br/><br/> default: 5 seconds                                                                       |