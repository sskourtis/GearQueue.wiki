# Reliability

What GearQueue guarantees, and what happens when servers, networks or handlers fail.

## Delivery guarantees

GearQueue submits **background jobs**. Without a persistent queue configured in gearmand, queued jobs live in the job
server's memory and are lost if it restarts; configure gearmand's persistent queue if that matters.

- **Submission**: `Produce` returns `true` only after a server confirmed the job. On `false` nothing was queued.
  A timeout is reported as `false` even though the server may have accepted the job just before the timeout, so a
  retried submission can create a duplicate (use a `UniqueId` if that's unacceptable, see [[Producers]]).
- **Processing is at-least-once.** A job stays assigned to the worker connection that received it until its result
  arrives. If the connection closes first (crash, network failure, reconnect, shutdown before the job started), the
  server requeues the job and another worker runs it. **Handlers should be idempotent.**
- **No retries after a result.** `JobResult.Failure`, `PermanentFailure` and handler exceptions send `WORK_FAIL`, and
  the server drops the job. See [[Handlers]] for retry strategies.
- **De-duplication**: jobs with the same function and `UniqueId` are merged while one is queued or running.

## Worker connections

Each worker connection runs a loop: ask for a job (`GRAB_JOB`), handle it, repeat. When idle it sends `PRE_SLEEP` and
waits for the server's wake-up (`NOOP`), or polls every `PollingDelay` when `UsePreSleep` is off.

The loop never stops because of an error:

| Situation | Behaviour |
|---|---|
| Server unreachable, connection refused, connect timeout | Retry every `ReconnectTimeout`. |
| Connection closed or reset by the server | Reconnect, register the functions again, continue. |
| No reply to a job request within `ReceiveTimeout` (frozen server, half-open connection) | Treat the connection as dead and reconnect. |
| Idle connection to a server that vanished without closing it | Detected by TCP keep-alive (`TcpKeepAliveTime`, about 45 s by default), then reconnect. |
| Malformed or unexpected packet | Reset the connection. |
| Unsolicited `ERROR` (e.g. `JOB_NOT_FOUND` for a result of a job from before a reconnect) or a late `NOOP` | Logged and skipped. |
| Any other unexpected exception | Logged; reconnect after `ReconnectTimeout`. |

A reconnect makes the server requeue the jobs that were in flight on the old connection, so they can run twice.
Results of those jobs are still sent and answered with `JOB_NOT_FOUND`, which is harmless.

## Producer connections

| Situation | Behaviour |
|---|---|
| Connection refused, connect/send timeout, socket error | `false` for that server (try the next server), connection discarded. |
| No reply within `ReceiveTimeout` | `false`; the connection is discarded because the late reply could otherwise be read as the reply to the next job. |
| Server error reply (`ERROR`) | `false`, logged with the error code; the connection stays usable. |
| Idle pooled connection closed by the server (e.g. restart) | Detected before reuse and replaced, the submission isn't affected. |
| All connections busy for `NewConnectionTimeout` | `false`. |
| `HealthErrorThreshold` consecutive failures | Server marked unhealthy and skipped (when other servers exist) until `HealthCheckInterval` has passed since the last failure. |

## Shutdown

When the host stops (or the worker's `CancellationToken` is cancelled):

1. No new job or batch is started.
2. Running jobs see their `JobContext.CancellationToken` cancelled; the worker waits for them to finish and sends
   their results.
3. The connections close. Jobs that were received but not started (waiting for an execution slot or for a batch to
   fill) are requeued by the server for other workers.

The wait is bounded by the host's shutdown timeout (`HostOptions.ShutdownTimeout`, 30 s by default in .NET 8+). Jobs
still running when it expires are abandoned and requeued once the process exits.

## Timeouts at a glance

| Option | Default | Producer | Worker |
|---|---|---|---|
| `ConnectionTimeout` | 5 s | TCP connect | TCP connect |
| `SendTimeout` | 5 s | Sending a job | Sending any packet |
| `ReceiveTimeout` | 30 s | Waiting for `JOB_CREATED` | Waiting for the reply to `GRAB_JOB`; longest idle wait |
| `TcpKeepAliveTime` | 30 s | Idle connection liveness | Idle connection liveness |
| `NewConnectionTimeout` | 10 s | Waiting for a free pooled connection | |
| `ReconnectTimeout` | 3 s | | Delay between reconnect attempts |
| `HealthCheckInterval` | 5 s | Retry interval for unhealthy servers | |
