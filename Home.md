# GearQueue

GearQueue is a high-performance C# client library for the [Gearman Job Server](http://gearman.org/).  
It provides fully asynchronous APIs, efficient connection pooling, and flexible worker configuration for building scalable distributed systems.

---

## HighLights

- Support for multiple Gearman hosts with health tracking
- High-performance connection pooling for job submissions
- Fully asynchronous design (no synchronous job support)
- Built-in JSON serialization, with the option to define custom serializers
- Multiple function handler registrations per worker
- Configurable concurrency settings per worker
- Reusable middleware support for workers
- Metrics collection support (Prometheus integration available as a separate library)
- Batch job processing, configurable by batch size and timeout
- Key-based batching support

---