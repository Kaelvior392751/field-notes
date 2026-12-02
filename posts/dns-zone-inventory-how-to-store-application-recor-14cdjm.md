# DNS Zone Inventory: How to Store Application Record Bindings in Go

Customer-owned zones change the migration plan: a healthtech platform moving away from a registrar-specific API needs an explicit authority boundary before it needs another lookup helper. TL;DR: store the external zone ID in application inventory, alongside the account and binding generation that make it meaningful; give the application its own stable zone key, and resolve record operations through that binding. A Node.js caller can use the same design, although the executable example below uses Go.

Consider a hypothetical production change: a clinic owns its domain, while the platform owns a separate service domain, and both appear in one migration queue. I would stop that queue if its entries contained only a domain name and a record payload. That is a review decision, not a report of an actual incident. The missing information is who authorized the destination account and which binding the queued operation was approved against.

Names aren't authority.

The lesson is an operational invariant: a pending write must retain its tenant, logical zone, and approved binding generation, even when the external zone ID changes. This note develops that invariant as a proposed implementation, with explicit limits on what the example proves.

## Should the application store the DNS zone ID itself?

Yes, when it owns the inventory used for record operations. Store the zone ID as an external identifier rather than treating it as the application's primary key. In this design, the application key names a logical zone across migrations; the external identifier selects a zone inside a particular account integration. Keeping those responsibilities separate lets a migration replace the binding without rewriting every application reference or quietly changing the destination of old work.

For the hypothetical clinic, use an application key such as `clinic-mail` and a tenant such as `clinic-a`. Its binding records an integration, an account reference, an opaque external zone ID, an ownership mode, an approved state, and a monotonically increasing generation. A second zone, `platform-mail`, belongs to the platform's own tenant boundary. These are example labels, not actual accounts or discovered identifiers.

Do not infer customer authorization from the ownership label. Under this policy, customer-owned zones require approval from the customer's authorized administrator, while platform-owned zones require the platform's change approval; the stored approval represents that separate process. The record request still needs caller authentication, tenant authorization, and permission for the particular mutation. An inventory match supplies none of those by itself.

There is also a mail-specific reason to keep the migration review careful. RFC 7489 defines DMARC policy discovery using DNS TXT records and describes the relationship between the author domain and the organizational domain. A successful inventory lookup therefore cannot establish that a proposed mail-policy change has the intended effect. Preserve the relevant record contents and review the mail behavior separately.

## Step 1: Compare ownership before choosing the operating model

The buy-versus-build decision starts with responsibility for the zone, because accepting a customer's DNS credentials creates a different operating obligation from maintaining a platform-owned zone. The following table is a planning framework, not a comparison of commercial offerings.

| Operating model | Customer-owned zones | Platform-owned zones | Work to budget |
| --- | --- | --- | --- |
| Buy a managed control plane | Require an approval and account boundary the customer can understand | Require a controlled platform account boundary | Integration review, access review, migration rehearsals |
| Build the inventory and adapters | Implement approval evidence and credential isolation | Implement the same binding contract with platform approval | Adapter maintenance, reconciliation, incident response |
| Keep changes operator-mediated | Record the customer's approval before execution | Record the platform change approval | Human queue capacity and an escalation path |

A managed service may reduce the code the team maintains, but this proposal still assigns inventory reconciliation and approval decisions to the platform team. Building adapters offers control over the contract, with a corresponding maintenance obligation. Operator-mediated changes can be a reasonable starting point when volume is small and a delayed change is acceptable.

Choose deliberately.

For capacity planning, count zones, queued mutations, and distinct account integrations separately. A queue with many mutations against one account needs a different concurrency budget from a queue spread across accounts. Establish limits from the integration's documented constraints and a rehearsal; the source here supplies no rate-limit measurements, so a numeric worker recommendation would be invented.

## Step 2: Run a generation check before admitting a write

The program below is a complete local admission example with 4 cases and 2 ownership modes. Save it as `main.go` and run it with `go run main.go`. It admits the current customer binding, rejects an operation queued before a migration, rejects a tenant mismatch, and rejects an unapproved platform binding. Any unexpected result terminates the program through a panic. The IDs are opaque example values, and the cases are executable design checks rather than DNS network tests.

```go
package main

import (
    "errors"
    "fmt"
)

type Binding struct {
    Tenant, Integration, Account, ExternalZoneID string
    Ownership string
    Generation uint64
    Approved bool
}

type Operation struct {
    Tenant, ZoneKey string
    ExpectedGeneration uint64
}

func admit(inventory map[string]Binding, op Operation) (Binding, error) {
    b, ok := inventory[op.ZoneKey]
    if !ok || b.Tenant != op.Tenant {
        return Binding{}, errors.New("zone unavailable to tenant")
    }
    if b.Ownership != "customer" && b.Ownership != "platform" {
        return Binding{}, errors.New("unknown ownership mode")
    }
    if !b.Approved {
        return Binding{}, errors.New("binding requires approval")
    }
    if b.Generation != op.ExpectedGeneration {
        return Binding{}, errors.New("binding changed; review operation")
    }
    if b.Integration == "" || b.Account == "" || b.ExternalZoneID == "" {
        return Binding{}, errors.New("incomplete external binding")
    }
    return b, nil
}

func main() {
    inventory := map[string]Binding{
        "clinic-mail": {
            Tenant: "clinic-a", Integration: "destination-adapter",
            Account: "customer-account", ExternalZoneID: "opaque-zone-a",
            Ownership: "customer", Generation: 2, Approved: true,
        },
        "platform-mail": {
            Tenant: "platform", Integration: "destination-adapter",
            Account: "platform-account", ExternalZoneID: "opaque-zone-b",
            Ownership: "platform", Generation: 1, Approved: false,
        },
    }
    cases := []struct {
        Name string
        Op Operation
        WantError bool
    }{
        {"current", Operation{"clinic-a", "clinic-mail", 2}, false},
        {"old queue entry", Operation{"clinic-a", "clinic-mail", 1}, true},
        {"wrong tenant", Operation{"clinic-b", "clinic-mail", 2}, true},
        {"unapproved", Operation{"platform", "platform-mail", 1}, true},
    }
    for _, c := range cases {
        b, err := admit(inventory, c.Op)
        if (err != nil) != c.WantError {
            panic(c.Name + ": unexpected admission result")
        }
        if err != nil {
            fmt.Printf("%s: rejected (%v)\n", c.Name, err)
            continue
        }
        fmt.Printf("%s: admitted generation %d\n", c.Name, b.Generation)
    }
}
```

The specific pitfall is resolving an old queue entry against the newest binding and then treating that fresh lookup as permission to proceed. The generation check makes the intended behavior explicit: a migration from generation 1 to generation 2 requires a review of work approved against generation 1. Returning an error must place that work in a review state; retrying with the new generation automatically would erase the protection.

This is admission code. It does not execute record changes, validate record content, verify credentials, or prove domain control. In a production implementation, keep the binding stable from admission through execution using a per-zone execution lease that migration updates also respect, and dispatch through the admitted integration and account. A database check followed by an unrelated external call leaves a race unless the execution protocol coordinates both activities.

## Step 3: Rehearse the migration as a queue-draining change

Use the four executable cases as the first review criterion, then rehearse the surrounding workflow in a nonproduction zone. Pause admission for the selected logical zone, drain or quarantine its pending operations, reconcile the intended records at the destination, and obtain the approval required by its ownership mode. Under the execution lease, replace the external binding and increment its generation. Resume only after reads and a controlled mutation satisfy the migration's acceptance criteria.

An API acceptance response is an intermediate signal. Define the SLO around the outcome the platform actually needs, such as the elapsed time from an authorized change request to verification of its intended DNS state; specify the observation points and allowed delay before choosing a numerical target. Track rejected stale operations separately from failed external requests, because the former can demonstrate that the migration fence worked.

Reconciliation needs a budget too. Prefer a bounded inventory sweep and a bounded retry queue over allowing every record operation to rediscover the zone, and retain enough audit data to connect the caller, logical key, generation, external account, and result without logging credentials. During the rehearsal, measure queue depth, oldest pending age, reconciliation lag, and time spent waiting for customer approval. Those measurements expose the practical trade-off: stronger approval boundaries can lengthen delivery time, while removing them shifts risk into the wrong account or zone.

Rollback must be another reviewed binding transition. Restoring an earlier external zone ID should still advance the generation, so an old queued request cannot become current merely because an identifier reappeared.

Approval comes first.

## When should this design stay smaller?

A system that never performs DNS mutations may need only a read-only inventory. A team doing a handful of manually approved changes may use the same ownership and binding fields without building a queue, lease service, and automatic reconciliation scheduler. Add those components when measured demand and the required change SLO justify their operational burden.

For a platform that does execute record operations, retain the central rule: store the external zone ID, address the application zone with a stable internal key, and fence writes against the approved binding generation. Customer ownership determines whose approval the transition requires. It should never be an incidental string on a migration ticket.

## References

RFC 7489 supports the discussion of DMARC policy discovery and domain relationships. The inventory schema, admission checks, operating-model table, and migration protocol are proposed engineering choices; they are not requirements imposed by that RFC.

- RFC 7489 — Domain-based Message Authentication, Reporting, and Conformance (DMARC): https://datatracker.ietf.org/doc/html/rfc7489

## Sources

- https://datatracker.ietf.org/doc/html/rfc7489
