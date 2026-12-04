# Delivery Health Monitoring: Tie Startup, Readiness, and Liveness to Outcome Metrics

Hold a notification rollout when delivery outcomes deteriorate, even if startup, readiness, and liveness probes report healthy. For a logistics app, health monitoring needs delivery metrics and logs as well as process checks: a running container is weak evidence that a customer received a delivery-failure notification, so promotion requires an outcome comparison against the previous release.

TL;DR: Use startup to protect initialization, readiness to control admission, and liveness to detect a locally unrecoverable process. Compare application metrics and structured logs by release and routing cohort before promoting or rolling back. Preserve notification identity across retries so that reverting code does not silently resend customer messages.

This note applies to a Node.js notification application packaged in Docker and deployed on Kubernetes. The implementation below expresses the health contract in Go to keep the state transitions explicit; those checks belong inside the application that owns the state. It is a reference contract, not a sidecar that can infer another process's health.

## What makes a healthy rollout unsafe?

Consider a proposed test fixture with 100 delivery-failure events: 90 receive a final delivery confirmation, 6 receive a terminal rejection, and 4 remain pending. These are illustrative inputs, not production measurements. A process-health dashboard can stay green throughout this fixture because the worker is still running and accepting work, while the business outcome depends on what the downstream delivery system actually confirms.

Keep those states separate.

A provider accepting a request does not, by itself, establish customer delivery. Define the notification SLI around the strongest confirmation the channel exposes, record when that confirmation becomes unavailable, and document any weaker proxy. For an SLO that requires confirmation within a chosen deadline, pending events become misses when their deadline expires; counting every accepted submission as success would conceal the very failure this service exists to detect. The deadline and target are service policy, so choose them with the logistics workflow owner rather than borrowing a number from an unrelated uptime dashboard.

The rollback comparison also needs a denominator.

Compare equivalent event types, channels, and observation windows between the candidate release and a retained baseline; a candidate that handles newer events will naturally have more pending confirmations. Attribute each attempt to the version that executed it and retain the original event identity, because one notification can cross a deployment boundary during retry. For the proposed fixture, keep an attempt ledger alongside the event outcome: a rejected first attempt followed by a confirmed retry must remain one logical notification, while the attempt counters should still expose the extra load. Otherwise a retry-policy change can appear to improve delivery while hiding the capacity it consumes, and a rollback comparison can confuse a better confirmation rate with a different mix of event ages.

A short window with no failures proves little when it contains almost no traffic. Require an explicit sample floor or a controlled replay before promotion, and account for confirmation delay when deciding how long to observe.

## How should startup, readiness, and liveness probes complement app metrics and logs?

Kubernetes gives the three probe types different consequences. A failed readiness probe removes a Pod from matching Service endpoints; repeated startup or liveness failures can cause the container to restart. When a startup probe is configured, readiness and liveness probes wait until it succeeds. Those distinctions make the probes control inputs, not interchangeable uptime measurements.

Startup should answer whether local initialization has completed. Readiness should answer whether this instance can accept its assigned work. Liveness should answer whether restarting this process is an appropriate recovery action. An unavailable delivery provider generally belongs in delivery-outcome monitoring and retry policy; making it a liveness dependency can restart otherwise functional workers without repairing the provider.

There is a particular trap for queue consumers: readiness does not itself stop an application from polling a queue. Connect the admission state to the consumer loop as well as the HTTP probe, stop fetching new work during a drain, and finish or safely release existing leases before termination. A green readiness response is no substitute for that shutdown protocol.

For a concrete configuration exercise, a startup failure threshold of 30 with a 2-second period provides an approximately 60-second startup allowance. Treat that as an illustrative budget, then select values from observed initialization behavior and the rollout deadline. The trade-off is explicit: a longer allowance protects slow starts but also delays detection of a release that cannot initialize.

## Implement the local contract without hiding delivery failures

The following Go handler illustrates three independent local states. Initialization sets `started` only after local setup succeeds; the admission controller sets `accepting` when work can be admitted; a local watchdog sets `stalled` only for a condition where process restart is the intended recovery. All three values begin false, so the startup and readiness endpoints initially fail while liveness remains healthy.

```go
package health

import (
    "net/http"
    "sync/atomic"
)

type State struct {
    started   atomic.Bool
    accepting atomic.Bool
    stalled   atomic.Bool
}

func (s *State) MarkStarted() { s.started.Store(true) }
func (s *State) SetAccepting(v bool) { s.accepting.Store(v) }
func (s *State) SetStalled(v bool) { s.stalled.Store(v) }

func (s *State) Handler() http.Handler {
    mux := http.NewServeMux()
    respond := func(w http.ResponseWriter, ok bool) {
        w.Header().Set("Cache-Control", "no-store")
        if !ok {
            w.WriteHeader(http.StatusServiceUnavailable)
            return
        }
        w.WriteHeader(http.StatusOK)
    }
    mux.HandleFunc("/health/startup", func(w http.ResponseWriter, r *http.Request) {
        respond(w, s.started.Load())
    })
    mux.HandleFunc("/health/ready", func(w http.ResponseWriter, r *http.Request) {
        respond(w, s.started.Load() && s.accepting.Load() && !s.stalled.Load())
    })
    mux.HandleFunc("/health/live", func(w http.ResponseWriter, r *http.Request) {
        respond(w, !s.stalled.Load())
    })
    return mux
}
```

The handler intentionally makes no remote calls. Its limitation is that state transitions must reflect real application behavior and the HTTP server must remain responsive; an unrelated health process returning success would not establish that a Node.js event loop can serve requests. Probe the application listener, and use an external synthetic notification to exercise the longer path. A Docker image health check is another observation surface; configure the Kubernetes probes explicitly rather than assuming image metadata supplies the Pod's recovery policy.

Outcome telemetry needs a different shape. Emit counters for attempts and terminal outcomes, a distribution for confirmation latency, and gauges for outstanding work and oldest pending age. Use bounded labels such as channel, outcome class, and active release cohort. Put event and attempt identifiers in access-controlled structured logs rather than metric labels, where an identifier per notification would create an expanding series set. Record the phase of failure so operators can distinguish local validation rejection, submission failure, and missing confirmation without searching message bodies.

Don't log the notification text.

Log retention also affects operations. Avoid customer addresses in routine health logs; identifiers can still be personal data when linkable to a person. Article 17 establishes an erasure right with conditions and exceptions, so retention and deletion rules need an explicit owner rather than an assumption that every diagnostic event can be kept indefinitely.

## Budget capacity and decide what to operate

A rollback is safe only if the surviving version can carry the work.

Plan for peak arrivals, retry amplification, and the workers temporarily unavailable during deployment; if the baseline has no spare processing capacity, shifting traffic back may preserve code correctness while allowing delivery deadlines to expire. Use measured throughput and queue age to size that margin. No universal worker count follows from container health.

As an illustrative capacity calculation, an arrival rate of 100 events per second with an average of 1.2 attempts per event implies 120 attempts per second before adding drain or failure headroom. That arithmetic is a planning input, not a throughput benchmark; validate it against real retry behavior, downstream limits, and confirmation delays. An incident can change the average precisely when spare capacity matters most.

| Decision | Operate internally | Use a managed service |
| --- | --- | --- |
| Metrics and log storage | Own retention, upgrades, ingestion capacity, and recovery procedures. | Verify ingestion limits, export access, and retention controls. |
| Delivery outcome model | Keep the event state machine and SLO policy with the application team. | Verify that exported outcomes preserve the semantics needed for the SLI. |
| Rollout control | Maintain deployment integration, drain behavior, and recovery drills. | Verify pause and rollback behavior through the actual deployment interface. |

Buying storage can reduce the infrastructure the team operates, but it does not determine what a delivered notification means or whether an old worker can read a newly written event. Keep those contracts under application ownership. Evaluate operating effort and portability alongside capacity; a price comparison cannot establish rollback safety.

## Verify the rollback path before promotion

Run the 100-event fixture through the candidate with final outcomes controlled by a test adapter. Check that the metrics distinguish 90 confirmed, 6 rejected, and 4 pending events before the deadline, that the logs join attempts to their originating event, and that the SLO calculation changes correctly when pending events cross the deadline. Then interrupt the process between submission and acknowledgment. Verify that retry preserves the same logical notification identity and follows the downstream channel's documented deduplication contract, if it has one; local bookkeeping alone cannot guarantee exactly-once external delivery.

Exercise the probes separately: delay initialization, withdraw admission, stall the local worker, and make the downstream adapter unavailable. Assert the expected startup, traffic-admission, and restart behavior for each case. Include a termination test with a leased message, because a clean HTTP drain can coexist with an unsafe queue acknowledgment.

Before allowing new behavior to write shared state, verify that the previous version can still read it and process queued events. Feature toggles can separate activation from deployment, as the feature-toggle reference describes, but the toggle does not reverse data already written or notifications already sent. Keep incompatible state changes out of the same rollback boundary unless a tested migration and recovery procedure covers them.

Pause promotion when the candidate breaches the declared outcome gate, when the evidence is too sparse, or when confirmation lag prevents a fair comparison. Stop new candidate work, drain or release existing work according to the lease protocol, restore the previous version, and check both recovery of delivery outcomes and the absence of unintended duplicate notifications.

Keep the rollback gate tied to customer-visible delivery and the local probes tied to their recovery actions. A successful rollback restores processing capacity, preserves event meaning across versions, and gives operators enough evidence to reconcile every pending notification.

## References

- https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/
- https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/
- https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/
- https://docs.docker.com/reference/dockerfile/#healthcheck
- https://prometheus.io/docs/practices/naming/
- https://sre.google/workbook/implementing-slos/
- https://martinfowler.com/articles/feature-toggles.html
- https://gdpr-info.eu/art-17-gdpr/
