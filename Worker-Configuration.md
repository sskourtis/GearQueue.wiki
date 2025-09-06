# Configuration

## Minimal Configuration using connection strings

The easiest way to configure GearQueue is using connection strings. This method supports basic configuration options that cover most use cases.

**Program.cs:**
```csharp
builder.Services.AddGearQueue(g =>
{
    // Define it when adding a worker
    g.AddWorker("Hosts=localhost; MaxConnections=10;");

    // or even better load it from configuration
    g.AddWorker(builder.Configuration.GetConnectionString("Worker"));
});
```

**Supported Options:**

| Option                                   | Data Type | Description                                                                                                                                                            |
|------------------------------------------|-----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Hosts                                    | string    | Comma seprated list of hosts to connect to. A connection pool will be created per host. <br/> <br/> e.g. "Hosts=localhost:4731,localhost:4732" <br/><br/> **required** |
| ConnectionTimeout | TimeSpan  | Timeout when when creating new connections (applies to all hosts) <br/><br/> default: 5 seconds                                                                        |
| ReceiveTimeout    | TimeSpan  | Timeout when receiving data from socket (applies to all hosts)<br/><br/> default: 30 seconds                                                                           |
| SendTimeout       | TimeSpan  | Timeout when sending data from socket (applies to all hosts)<br/><br/> default: 5 seconds                                                                              |
| MaxConcurrency       | int  | The maximum concurrent invocation of handlers. This applies to all handlers and not per handler. <br/><br/> default: 1                                                                                 |
| ConcurrencyStrategy   | enum  | Defines the type of concurrency used by the worker. Available options:<br> - "AcrossServers": applies to all jobs, no matter which host it came from. <br> - "PerServer": Applies to jobs coming from the same server. `Real max concurrency = MaxConcurrency * Number of Servers`<br> - "PerConnection": Applies to jobs coming from the same connection. `Real max concurrency = MaxConcurrency * Number of Servers * Connections per Server`<br/><br/> default: "AcrossServers" |
| CreateScope         | int       | Whether or not to create a scope in dependency injection. Only works when using the dependency injection extension library. <br/><br/> default: false                                                                                                     |
| Connections   | int       | Defines the number of connections to be used per host. These will be open at all times. <br/><br/> default: 1 |
| ReconnectTimeout | TimeSpan  | Delay used when the host in not healthy, before attempting to re-connect. <br/><br/> default: 3 seconds |
| UsePreSleep | bool  | Whether to use presleep gearman functionality, otherwise polling is used <br/><br/> default: true |
| PollingDelay | TimeSpan  | Polling interval to be used when idle. It is used when presleep is disabled. <br/><br/> default: 1 second |


## Advanced Configuration

For more complex cases, the library also offers configuring the full options data model.

**appsettings.json:**
```json
{
  "GearQueue": {
    "Worker": {
      "Hosts": [
        {
          "Host": {
            "Hostname": "localhost",
            "Port": 4730
          },
          "Connections": 2,
        }
      ],
      "MaxConcurrency": 10
    }
  }
}
```

**Program.cs:**
```csharp
builder.Services.AddGearQueue(g =>
{
    // Load the model using a configuration section
    g.AddWorker(builder.Configuration.GetSection("GearQueue:Worker"));

    // Or set it up in code
    g.AddWorker(options =>
    {
        options.Hosts =
        [
            new WorkerHostsOptions
            {
                Host = new HostOptions
                {
                    Hostname = "localhost",
                    Port = 4730,
                },
                Connections = 2,
            }
        ];

        options.MaxConcurrency = 10;
    });
});
```

**Supported Options:**

| Option                          | Data Type | Description                                                                                                                                                                                                   |
|---------------------------------|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| MaxConcurrency       | int  | The maximum concurrent invocation of handlers. This applies to all handlers and not per handler. <br/><br/> default: 1                                                                                 |
| ConcurrencyStrategy   | enum  | Defines the type of concurrency used by the worker. Available options:<br> - "AcrossServers": applies to all jobs, no matter which host it came from. <br> - "PerServer": Applies to jobs coming from the same server. `Real max concurrency = MaxConcurrency * Number of Servers`<br> - "PerConnection": Applies to jobs coming from the same connection. `Real max concurrency = MaxConcurrency * Number of Servers * Connections per Server`<br/><br/> default: "AcrossServers" |
| CreateScope         | int       | Whether or not to create a scope in dependency injection. Only works when using the dependency injection extension library. <br/><br/> default: false                                                                                                     |
| WorkerHostsOptions                 | list      | Define the number of hosts the worker will connect to.<br/><br/>**required**, at least one                                                                                                                |
| WorkerHostsOptions[].Host.Hostname          | string    | Gearman job server hostname <br/><br/>**required**                                                                                   |
| WorkerHostsOptions[].Host.Port              | int       | Gearman job server port <br/><br/>**required**                                                                                       |
| WorkerHostsOptions[].Host.ConnectionTimeout | TimeSpan  | Timeout when when creating new connections <br/><br/> default: 5 seconds                                                                                                                                      |
| WorkerHostsOptions[].Host.ReceiveTimeout | TimeSpan  | Timeout when receiving data from socket <br/><br/> default: 30 seconds                                                                                                                                        |
| WorkerHostsOptions[].Host.SendTimeout | TimeSpan  | Timeout when sending data from socket <br/><br/> default: 5 seconds                                                                                                                                           |
| WorkerHostsOptions[].Connections   | int       | Defines the number of connections to be used per host. These will be open at all times. <br/><br/> default: 1 |
| WorkerHostsOptions[].ReconnectTimeout | TimeSpan  | Delay used when the host in not healthy, before attempting to re-connect. <br/><br/> default: 3 seconds |
| WorkerHostsOptions[].UsePreSleep | bool  | Whether to use presleep gearman functionality, otherwise polling is used <br/><br/> default: true |
| WorkerHostsOptions[].PollingDelay | TimeSpan  | Polling interval to be used when idle. It is used when presleep is disabled. <br/><br/> default: 1 second |