# Import Failure Alerting: Custom Metrics Detect Overdue Jobs Behind a Healthy API

Better signal quality requires a stricter definition of success: a scheduled education import should satisfy its data delivery obligation before its deadline, even if the scheduler and SaaS API appear healthy. TL;DR: evaluate each expected import window against a durable, validated completion record; page on overdue results, distinguish missing monitoring evidence, and use API error rates and failed attempts to explain the symptom. Start with that rule before buying a dashboard or building a general alerting platform.

The production scenario here is a design exercise, not an incident report: a learning platform imports course enrollment changes on a schedule, and the platform team needs to know when those imports stop producing usable results. I would review the failure starting at the consumer's deadline: can the application use the expected enrollment data? A successful request or a running scheduler doesn't answer that question. Neither does a count of imported rows, because an unchanged source may legitimately produce an empty batch.

Assume, for this example only, a 30-minute import interval, a 10-minute completion allowance after each scheduled start, and an independently collected monitoring snapshot no older than 2 minutes. These are proposed operating parameters, not measured performance or universal thresholds. The distinction matters: the allowance needs agreement with the education product owner, while the snapshot age needs a collector capacity budget.

## How should metrics-based failure alerting handle scheduled imports from a SaaS API?

The useful invariant is one validated completion per expected schedule window. Define an expected window before execution, attach attempts to that window, and mark it complete only after the application can read the committed output. The completion record should identify the scheduled window and its completion time; validation should establish whether the result represents the requested source interval, including a legitimate empty result. A worker's exit status can support the investigation, but it should not be the authority for consumer readiness.

Empty can succeed.

That short rule prevents a noisy design: alerting whenever the row count is zero would treat an uneventful enrollment period as a delivery failure. The opposite trap is accepting any nonzero row count, which could bless a partial import or a replay of an old window. In this design, validation belongs beside the commit boundary, and a completion marker must never get ahead of the data it certifies. If the storage system cannot commit both together, define how reconciliation establishes that the output is readable before publishing completion; don't quietly substitute a process heartbeat for that evidence.

The SLO language should follow the same boundary. A proposed delivery SLI is the fraction of eligible scheduled windows completed with valid output by their deadlines. Set the target with the product owner rather than borrowing an API availability target. Record a late completion as late for historical SLI accounting even after the current alert resolves; otherwise a recovery would erase the evidence of a missed obligation.

This is also where paused courses, maintenance periods, and imports that run only during an academic term need explicit eligibility rules. A disabled schedule should not leave behind an obligation that pages forever, and an expected obligation should not disappear merely because the execution process never started. Those two cases need different state transitions.

## Reconstruct the missed result before selecting the signal

Consider a hypothetical window scheduled for 09:00 with a 09:10 deadline. At 09:08, one failed attempt followed by an active retry is diagnostic evidence, not yet a missed delivery. At 09:11, a current reconciliation snapshot with no valid completion means the obligation is overdue. If the most recent snapshot is from 09:07, however, the monitoring path cannot establish the current delivery state. That is an unknown state requiring its own operational handling, not permission to report success.

Keep the states separate.

For a minimal custom metrics design, export bounded counts of overdue and unknown obligations by import class and environment. Retain window identifiers and individual attempt details in durable records or access-controlled logs, where an operator can inspect them without making every schedule occurrence a new metric dimension. A dashboard can then show deadline compliance, oldest unresolved obligation, failed attempts, and API request failures together. Only the first two directly express the scheduled delivery symptom in this proposed design.

The alert rule should ask whether eligible overdue obligations exist, with a notification policy tied to the impact of delayed enrollment data. Preserve the earliest unresolved deadline when aggregating; a recent successful import must not hide an older missing interval. A last-success timestamp alone is insufficient whenever the consumer needs every interval accounted for.

API error rate still earns its place, particularly when an import depends on a remote service, but choose its denominator deliberately. An error fraction without a request count or evaluation interval is weak evidence for a delivery decision. Similarly, a failed-job counter needs context about retries and deadlines. Use those signals to explain an overdue result and to support separate API SLOs, rather than making every failed attempt wake the import owner.

## Compare ownership and evidence before buying or building

The selection question is whether the alerting path can preserve the obligation model while meeting the team's operating budget. A query poller, an existing metrics service, or a managed alerting service can all be evaluated against the same acceptance cases. Product rankings would obscure the harder decision: who owns schedule eligibility, completion validation, and the response when evidence stops arriving?

| Decision | Buy or reuse a service | Build and operate the path |
| --- | --- | --- |
| Evaluate delivery deadlines | Require support for the necessary state and query semantics | Own window reconciliation, deadline handling, and query correctness |
| Route and acknowledge alerts | Verify grouping, ownership, and notification behavior through an exercise | Own delivery retries, acknowledgment state, and escalation behavior |
| Keep evidence portable | Require an exportable obligation and completion model | Maintain the schema and consumers as application contracts evolve |
| Budget capacity | Establish retention, evaluation, and dimension limits before adoption | Provision reconciliation throughput, storage, and recovery headroom |

These are acceptance criteria, not claims that any service provides them. Keep application validation close to the importer, where source coverage and commit semantics are understood. Moving that logic into a dashboard query may make the query look convenient while distributing application correctness across two owners.

For capacity planning, estimate active schedules, retained obligation windows, reconciliation work per evaluation, and peak overlap during retries or backfills. Start with those quantities. A 2-minute freshness budget has little value if a reconciliation sweep can take longer than 2 minutes under the agreed peak workload. Partition the work or revise the budget, then exercise that choice before relying on it for paging. Price can enter the roadmap discussion, but an unsupported on-call burden is already an operating expense even without a service invoice.

## Make the preventative path explicit

The following Go example evaluates one expected window. It assumes a reconciler reads durable schedule and completion state, then stamps `CheckedAt` after a successful read; the import worker does not supply that timestamp. The 2-minute evidence budget is the hypothetical policy above. This function returns state only, leaving notification grouping and persistence to the caller.

```go
package delivery

import "time"

type State string

const (
	Unknown State = "unknown"
	Pending State = "pending"
	Ready   State = "ready"
	Overdue State = "overdue"
)

type Window struct {
	Deadline    time.Time
	CheckedAt   time.Time
	CommittedAt time.Time
	OutputValid bool
}

func Evaluate(now time.Time, w Window) State {
	const evidenceBudget = 2 * time.Minute
	if now.IsZero() || w.Deadline.IsZero() || w.CheckedAt.IsZero() {
		return Unknown
	}
	if w.CheckedAt.After(now) || now.Sub(w.CheckedAt) > evidenceBudget {
		return Unknown
	}
	if w.OutputValid && !w.CommittedAt.IsZero() &&
		!w.CommittedAt.After(w.CheckedAt) {
		return Ready
	}
	if !now.Before(w.Deadline) {
		return Overdue
	}
	return Pending
}
```

The caller must enumerate every eligible window, including windows for which no attempt exists. It must also reject malformed completion records during reconciliation. For historical SLI accounting, compare the validated completion time with the window deadline separately: `Ready` describes current readiness and intentionally allows recovery after a late delivery. It doesn't mean the deadline was met.

Test the boundary that matters. A missing completion immediately before the deadline should remain pending; at the deadline it should become overdue. A valid empty completion should become ready. A stale or future-dated snapshot should become unknown. Include a retry that succeeds after its deadline, a missing older window followed by a successful newer one, and a monitoring restart that must recover state from storage. These cases probe the delivery contract rather than merely checking whether the function returns its named constants.

Deploy the evaluator without paging first, compare its states against durable window records across the schedule's relevant operating periods, and then enable routing after the schedule owner accepts the classifications. If the rule changes, retain enough policy context to explain historical deadline decisions. Otherwise a threshold edit can make a dashboard's apparent improvement difficult to interpret.

Operational evidence also needs restraint. The OWASP Logging Cheat Sheet discusses excluding sensitive data and protecting logs against injection. For this enrollment workflow, log an opaque correlation identifier and a validation category; avoid raw student records, credentials, or access tokens. Sanitize untrusted source messages before logging them. An investigation should establish which obligation failed without turning the alert payload into a copy of the imported dataset.

## Where the deadline model stops helping

This advice assumes discrete scheduled obligations and a meaningful consumer deadline. A continuous change stream needs a progress or lag contract instead; an interactive API needs request-level service indicators. If the upstream system cannot establish source coverage, an importer can report that its own transaction completed, but proving data completeness requires a stronger source contract.

Keep that limitation visible in the runbook. For scheduled enrollment imports, the decision rule remains concrete: page for an unresolved delivery obligation whose deadline matters to the consumer, handle missing evidence explicitly, and use attempt failures and API error rates to direct investigation. A quiet dashboard should mean the expected results arrived, with evidence recent enough to support that conclusion.

## Sources

References:

- OWASP Logging Cheat Sheet — guidance on sensitive data, event attributes, and sanitizing event data: https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html
