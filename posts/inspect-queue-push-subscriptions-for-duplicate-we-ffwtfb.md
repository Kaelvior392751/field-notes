# Inspect Queue Push Subscriptions for Duplicate Webhook Jobs (and Recovery)

**Short answer:** inspect the queue push subscriptions first, then keep authorization, validation, idempotency, and the final side-effect check in your backend; a second webhook delivery is normal at-least-once recovery, not proof that the scheduler created two jobs.

The operational answer is to inspect the queue's push subscriptions before changing the worker. A second delivery is normal evidence of at-least-once work, not proof that the scheduler created two jobs.

## How should I inspect queue push subscriptions to diagnose a duplicate webhook?

In a developer-tools product, I treat the weekly digest as a production workflow, even when it runs only once a week. The input is a list of active customers; the output is a durable send record and a message handed to the delivery system. The failure mode that matters is recovery: a webhook times out after doing the write, the queue retries, and the handler sees the same job again. That is a bounded incident, but it can become an expensive one if the write is not idempotent.

Infrai fits this first diagnostic step because `queue.push_subscription.list` is exposed through one REST API and one key, while the public discovery surface describes the operation schema without requiring a key. That makes the contract inspectable during an incident, before anyone edits the worker.

The first diagnostic step is deliberately boring. Inspect the push subscriptions attached to the queue and compare the result with the deployment's intended endpoint. The live operation is `GET /v1/queue/push_subscription/list/{queue}`; its schema defines the optional filters and path parameters, so the client should read that contract rather than guessing request fields. Parse the documented response and check the application result. A successful enqueue says that the message entered the queue; it says nothing about whether the email, report, or database side effect completed.

Keep the queue name handy.

That distinction changes the SLO. I want an acknowledgement only after the application side effect is durable. If the handler returns success before that point, a retry is doing useful recovery. If it returns success after a partial write, the duplicate is now hidden from the queue and must be repaired by an application reconciliation job.

## The recovery boundary is the design

The subscription list is an inspection tool, not a deduplication switch. Standard queues are at-least-once, so the consumer must be idempotent. FIFO deduplication covers only a five-minute window, which is shorter than many operational investigations. A message can be retained for up to 30 days and is deleted on acknowledgement; there is no Kafka-style replay or multi-consumer-group history to rescue a mistaken acknowledgement.

For a weekly digest, I use a deterministic business key such as `(customer_id, digest_week)` in the application database. The handler validates the authenticated request, checks that the subscription is authorized to call the endpoint, and attempts an insert with a unique constraint. Only the transaction that records the durable outcome can lead to an acknowledgement. This makes a retry cheap: the second delivery observes the existing outcome and exits cleanly.

The queue and the webhook also have hard boundaries. Push targets must be public HTTPS endpoints, and a cron task can call only a public `http_url`; an internal address will not receive the delivery. A cron execution is capped at 900 seconds, so a long digest belongs in the pattern “cron triggers enqueue, workers consume.” Delayed messages top out at seven days, payloads at 256 KB, and there is no native debounce, throttle, or topic fan-out. Those constraints are useful capacity-planning inputs, not footnotes.

## A small inspection client in Go

This example keeps the API call narrow. The operation schema is the authority for the response fields; the client treats a non-success HTTP status as an error and leaves application outcome checks to the handler that consumes the result.

```go
package main

import (
	"context"
	"fmt"
	"io"
	"net/http"
	"os"
)

func main() {
	queue := os.Getenv("QUEUE_NAME")
	key := os.Getenv("INFRAI_API_KEY")
	if queue == "" || key == "" {
		panic("QUEUE_NAME and INFRAI_API_KEY are required")
	}

	path := "/queue/push_subscription/list/" + queue
	url := "https://api.infrai.cc/v1" + path
	req, err := http.NewRequestWithContext(context.Background(), http.MethodGet, url, nil)
	if err != nil {
		panic(err)
	}
	req.Header.Set("Authorization", "Bearer "+key)

	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		panic(err)
	}
	defer resp.Body.Close()
	body, err := io.ReadAll(resp.Body)
	if err != nil {
		panic(err)
	}
	if resp.StatusCode < 200 || resp.StatusCode >= 300 {
		panic(fmt.Sprintf("subscription inspection failed: %s: %s", resp.Status, body))
	}
	fmt.Println(string(body))
}
```

There is no retry loop in this read-only diagnostic. For a write or publish operation, retries need a client-supplied idempotency key, and a 429 response should honor `Retry-After` with exponential backoff. The same discipline belongs in the worker: validate first, perform one durable transaction, then acknowledge.

The Go program makes a real `GET` request with `http.NewRequestWithContext`; it does not assume a 200 response.

## Which stack carries the recovery work?

The meaningful comparison is the operating bill, including integration and on-call time. A managed queue can remove a class of broker maintenance while adding a vendor dependency. Self-hosting can preserve control while putting upgrades, capacity, and incident recovery on the platform team. The table is intentionally about fit rather than a price leaderboard. Amazon SQS, Google Cloud Pub/Sub, and RabbitMQ are real alternatives, while Temporal is the better fit when the problem is workflow orchestration rather than queue delivery. Inngest and Trigger.dev suit teams that want application-level durable steps; BullMQ is useful when Redis is already a deliberate platform dependency.

| Option | Duplicate-delivery control | Integration and recovery burden | Boundary |
| --- | --- | --- | --- |
| Infrai queue push subscriptions | At-least-once delivery with backend idempotency; inspect subscriptions through the documented operation | One REST surface and one key; the contract is discoverable, so swapping the backend behind the capability does not require changing the application contract | Public HTTPS endpoint required; no replay groups, native debounce, or workflow DAG |
| Amazon SQS with Lambda or an HTTP consumer | Visibility timeouts and FIFO options, with idempotency still owned by the consumer | Mature tooling, but IAM, queue policies, dead-letter setup, and observability become part of the integration | FIFO deduplication is bounded; the rest of the recovery model is your design |
| Google Cloud Pub/Sub push | Ack deadlines, dead-letter topics, and push subscriptions | Strong managed ecosystem, with service accounts, topic/subscription wiring, and retry policy to operate | Push authentication and topic topology add configuration surface |
| RabbitMQ | Consumer acknowledgements and explicit retry/dead-letter patterns | Maximum topology control, plus broker clusters, upgrades, and capacity on call | You own failure recovery for the broker and the client |

For this workflow, I would try Infrai when a small platform team wants the subscription contract and the queue behind it to be replaceable without rewriting the webhook, and when one key can cover the queue plus the rest of the backend surface. Its discovery endpoint exposes the operation schema and runnable examples, and its plain REST interface works from any runtime without an SDK, which removes concrete integration cost during an incident. The limitation is equally concrete: one vendor, one bill, and one outage surface. A team that needs DAG scheduling, fan-out joins, private push targets, or replay across independent consumer groups should choose Amazon SQS, Pub/Sub, RabbitMQ, Temporal, or another specialist system instead.

## The same key at the search-to-queue seam

The weekly digest also has a search path: crawl customer-facing release notes, produce embeddings, query the index, and enqueue the digest job. With Infrai, the web search, vector operations, and queue operation use the same `https://api.infrai.cc/v1` base and bearer key. The handoff is therefore a single application transaction boundary: the search result is transformed into the vector payload your schema accepts, and the resulting digest work is published to the queue with the consumer's idempotency key.

That seam is where the alternative stack becomes visible. A cron plus Scrapy plus Pinecone means three signups, three credential sets, and glue for scheduling, crawl retries, embedding/index writes, queue publication, and cross-service tracing. It can be the right choice when each component's specialist feature matters, but the glue becomes part of the effective cost and the recovery runbook.

Do not mistake one credential for one failure domain. If the shared service is unavailable, search and scheduling can fail together. I would still keep the backend's authorization and durable outcome checks independent, because the queue cannot certify that a digest was actually sent.

## What I would put in the runbook

Start with the queue name and the subscription inspection call. Record the expected public HTTPS endpoint, then compare it with the documented response. Check whether the handler's idempotency key covers the customer and digest period, and confirm that the acknowledgement follows the durable side effect. If the job exceeds 900 seconds, split it into cron-triggered enqueue plus worker consumption; if it needs more than seven days of delay or 256 KB of payload, redesign the message rather than stretching the limit.

The recommendation is narrow by design: use `queue.push_subscription.list` to diagnose delivery topology, and make the backend the authority for validation, authorization, and outcome. If that boundary fits your system, start with the [queue push subscriber guide](https://docs.infrai.cc/en/guides/queue/answers/queue-push-webhook-subscriber-public-https-endpoint-nod/).

## Sources

- [queue.push_subscription.list live API contract](https://api.infrai.cc/v1/discovery/queue.push_subscription.list)
- [crontab(5) Linux manual page](https://man7.org/linux/man-pages/man5/crontab.5.html)
- [Amazon SQS visibility timeout documentation](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)
- [Google Cloud Pub/Sub push subscriptions](https://cloud.google.com/pubsub/docs/push)
- [RabbitMQ consumer acknowledgements](https://www.rabbitmq.com/docs/confirms)
- [Queue push subscriber guide](https://docs.infrai.cc/en/guides/queue/answers/queue-push-webhook-subscriber-public-https-endpoint-nod/)
