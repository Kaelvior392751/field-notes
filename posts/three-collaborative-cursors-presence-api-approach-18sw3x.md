# Three Collaborative Cursors Presence API Approaches for Marketplace Document Reconnects

**Short answer:** For a collaborative document editor, use a server-authoritative presence API with scoped, expiring tokens, and recover edits from revisions rather than cursors.

A marketplace document editor should treat presence as disposable telemetry and edit authorization as durable state. Give the browser a narrow, expiring session token; let the server decide which room that token may join; recover the document from an authoritative revision or operation log after a disconnect. This costs a little more protocol design than broadcasting cursor coordinates, but it prevents a reconnecting tab from impersonating another user or quietly reintroducing stale state.

Presence can be lossy. Permission cannot.

The operational target is easy to state: a user can lose a WebSocket, reconnect, see the current collaborators, and continue editing without the server treating an old cursor as proof of identity.

The phrase `liveblocks alternative` is a search label, not an engineering requirement; evaluate token scope, recovery semantics, and failure behavior instead of choosing from a label.

## The incident lesson is a trust-boundary problem

Consider a marketplace editor used to negotiate a listing with several participants. A buyer's tab has room access for listing `listing-4821`, the seller has a different role, and an internal reviewer may be allowed to comment but not edit. The connection drops while the buyer's cursor is at character 913. The tab retries with its last token and sends a presence update before it has received the room snapshot.

That sequence exposes the invariant: a cursor position is an observation made by a client, while room membership and edit rights are server decisions. Mixing them in one reconnect path is the trap. A server that accepts a user ID, room ID, or role from the browser has made client state part of its authorization system. A server that accepts the cursor as a resume point has made ephemeral data part of document recovery. Both decisions make a short network interruption much more expensive than it needs to be.

I would set three boundaries before choosing a transport. First, the token scope names the exact room and permitted action set. Second, the server assigns the connection identity and sequence position. Third, the document state comes from a revision mechanism that survives the lifetime of a tab. The browser may request a room, publish a cursor, and ask to resume; it does not get to define what any of those requests mean.

There is a practical SLO consequence. Presence freshness can have a seconds-level target and may be dropped under pressure. Document convergence needs a separate target, with explicit detection when the client is too far behind to apply operations safely. One queue and one retry policy for both signals is an availability bug disguised as simplicity.

## What should a reconnecting editor be allowed to claim?

A reconnect request should claim very little. The client can present a short-lived credential, the room identifier it wants, and a locally remembered document revision. The server verifies the credential, checks that the requested room is within its scope, and returns either a snapshot plus revision or a bounded set of operations. It should not accept a client-supplied display name, role, member ID, or server sequence number as authoritative metadata.

For a Node.js application, this decision is independent of whether the browser uses WebSocket, WebRTC data channels, or another realtime session layer. WebRTC defines peer connection and data-channel behavior, but it does not decide which marketplace participant may edit a listing. That policy remains an application responsibility. A peer mesh can also create a harder trust problem because each peer becomes a source of state; the decision is therefore about authority and recovery, not about finding the cleverest wire.

The token should be audience-bound and room-bound. A token minted for one listing room should not be reusable for another listing, and a token that grants commenting should not silently become an editing token after reconnect. Keep the claims small enough to audit. In capacity planning, I would reserve a separate budget for token validation and room admission because a reconnect storm can multiply authentication work even when the document traffic itself is modest.

A useful admission record looks like this conceptually:

```go
type RoomGrant struct {
    Subject   string
    RoomID    string
    Actions   []string
    ExpiresAt time.Time
    Audience  string
}

func canJoin(grant RoomGrant, requestedRoom, action string, now time.Time) bool {
    if grant.RoomID != requestedRoom || now.After(grant.ExpiresAt) {
        return false
    }
    for _, allowed := range grant.Actions {
        if allowed == action {
            return true
        }
    }
    return false
}
```

The example is deliberately boring. Production code should validate the token signature and audience, normalize room identifiers, and obtain the subject from verified claims. The important shape is that the room and action are checked together, and that expiration is part of the decision rather than a cleanup task performed later.

## How should a collaborative document editor approach cursors and presence API recovery?

The recovery path should have two lanes. The durable lane carries document operations, revision numbers, acknowledgements, and conflict responses. The disposable lane carries cursor coordinates, typing indicators, and online presence. A reconnect may discard every message in the disposable lane and still recover correctly from the durable lane.

For cursors, the server can accept the latest valid update for a connection and expire it after a short idle interval. It should validate that the referenced block or position is meaningful for the current document model, but it should not promise that every coordinate will be replayed. A cursor from revision 41 may be stale by revision 44; transforming or rejecting it is preferable to presenting a confident-looking pointer in the wrong paragraph.

For edits, the server needs an ordering contract. A compact response type can make the branches explicit:

```go
type ResumeResult struct {
    Kind       string // snapshot, operations, or rejected
    Revision   uint64
    Operations []Operation
    Reason     string
}

func resume(clientRevision, currentRevision uint64, retained []Operation) ResumeResult {
    if clientRevision > currentRevision {
        return ResumeResult{Kind: "rejected", Reason: "client revision is ahead"}
    }
    if clientRevision < currentRevision-uint64(len(retained)) {
        return ResumeResult{Kind: "snapshot", Revision: currentRevision}
    }
    return ResumeResult{
        Kind:       "operations",
        Revision:   currentRevision,
        Operations: retained,
    }
}
```

The retention window is a capacity decision, not a magic constant. If a room normally produces 2 operations per second and the recovery objective is 30 seconds, a 60-operation window is the starting arithmetic before accounting for bursts, serialization size, and concurrent rooms. Measure the actual distribution. A p99 reconnect gap that exceeds the retained window should produce a snapshot path, not an ever-growing replay buffer.

This is where I initially want the smallest protocol, then reject that instinct during review: a single `state` message looks convenient, but it forces presence and document recovery to share sequencing, retention, and backpressure. The two-lane model is more code. It is also easier to reason about when the marketplace experiences a regional network event and thousands of tabs reconnect together.

## Which transport and operating model fit the boundary?

Transport choice should follow the authority model. A server-mediated WebSocket is straightforward when the service owns ordering, membership, and fan-out. WebRTC data channels can reduce the server's role for peer traffic, but the application still needs a signaling path, membership checks, a way to handle peers joining late, and a recovery authority when peers disagree. The W3C WebRTC specification describes the browser API and connection behavior; it is not a presence authorization protocol.

Managed realtime infrastructure can remove connection fleet work, while self-hosting can offer more control over retention, placement, and operational policy. Neither option removes the need to define token scope, room admission, replay limits, or observability. The buy-vs-build question belongs after those contracts are written.

| Decision boundary | Managed connection layer | Self-hosted connection layer |
|---|---|---|
| Connection fan-out | Less fleet plumbing; external limits must be understood | Capacity and failure domains are yours to size |
| Token policy | Still belongs in the application or an authorization service | Same responsibility, with more deployment surface |
| Recovery state | Confirm retention, ordering, and snapshot hooks | Implement and operate the log or snapshot path |
| On-call load | Lower connection maintenance, possible dependency coordination | More direct control, more pages during capacity events |
| Lock-in | Protocol and operational semantics may be provider-shaped | More portability if interfaces stay generic |

For an SRE-owned roadmap, the acceptance test is not “can two cursors move.” It is whether a reconnect storm preserves the edit SLO, whether unauthorized room joins are rejected before fan-out, and whether the team can identify the boundary that failed. Track connection attempts, admission rejects, snapshot fallbacks, operation lag, presence age, and per-room fan-out pressure. Alert on user-visible convergence and authorization failures separately.

## The decision rule for a marketplace editor

Choose the narrowest client token that supports the current room, the smallest durable recovery contract that meets the document SLO, and a disposable presence path that can be shed under load. A server-authoritative design is the safer default when listing edits have business or privacy consequences. Peer data channels are reasonable only when the team is prepared to operate signaling, membership changes, peer disagreement, and a separate durable recovery mechanism.

This approach is not a good fit for a purely local draft with no shared authority, where a browser-only state model may be sufficient. It also carries a real operational tradeoff: server authority adds admission checks, durable storage, and a recovery path that a peer-only prototype can postpone. A peer-authoritative, conflict-free document uses a different boundary and requires the team to operate signaling, membership changes, and peer disagreement.

Those are different systems. For a marketplace editor with scoped participants and reconnecting tabs, the useful abstraction is less “presence API” than “disposable observation beside an authenticated, recoverable document stream.” That distinction is operational.

## Sources

- https://www.w3.org/TR/webrtc/
- https://www.rfc-editor.org/rfc/rfc6455
- https://developer.mozilla.org/en-US/docs/Web/API/WebSocket
- https://www.rfc-editor.org/rfc/rfc8725
