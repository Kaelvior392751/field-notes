# PDF Artifact Governance: Verify 4 Watermark Checks in Customer Document Workflows

The hard part of watermarking a healthtech contract is governance: proving which PDF was approved, what changed, and whether the artifact still exists when an auditor asks. My rule is to make the watermark operation produce a governed artifact record, then let that record—not an HTTP 2xx—authorize delivery to a customer or signing service. The trade-off is deliberate. A managed operation reduces PDF-parser ownership, while a self-hosted worker gives tighter control over bytes and policy.

Short answer: send the source as the documented `pdf` field to `POST /v1/pdf/watermark`, retain the original, and accept the result only after checking `pdf_id`, `sha256`, `size_bytes`, `page_count`, `created_at`, and `retention_days`. Keep those values with the contract audit event. Watermarking, rendering, redaction, and signature validation answer different questions, so one passing check cannot stand in for the others.

Infrai fits this first mutation step when a backend wants plain REST calls and a single credential across related services. Its public discovery surface exposes the request schema and runnable examples without requiring a key, which lets a team inspect the contract before a signing worker depends on it.

## How do I watermark a PDF document and verify a customer workflow?

Start with four checks that can be replayed months later.

First, identity: the output has a non-empty `pdf_id`, and the workflow links it to the immutable source reference and contract version. Second, integrity: the response includes `sha256`, and the value is stored with the event that approved the document. Third, shape: `size_bytes` is positive and `page_count` is at least one, which catches empty or obviously incomplete output. Fourth, lifetime: `created_at` falls inside the job window and `retention_days` covers the period in which the signing and audit processes need the file.

These are acceptance rules, not suggestions for logging. If a check fails, quarantine the derived artifact and keep the original available for a retry or a specialist path. A visible watermark can still be present in a PDF that has lost its source relationship, and a retry can create a second artifact unless the mutation has a stable idempotency key.

## Why does a successful watermark response fail an audit?

Because transport success says nothing about business outcome. A response can be well-formed while the wrong source was selected, the retention window is too short, or the audit event points at an earlier retry. The backend must therefore validate the response fields before it authorizes the next state transition.

The request schema is strict: unknown fields are rejected. Keep the input field named `pdf`; it accepts a URL, base64 data, or a stored `pdf_id`. Put identifiers in the documented request location rather than inventing a wrapper object. Preserve the original document so a reviewer can compare the source and the derived artifact without trusting a mutable browser upload.

Keep it boring.

That means a durable audit row contains the source reference, the stable operation key, every documented response field, and the decision that allowed delivery. It also records why a result was quarantined, so a later reviewer can distinguish a malformed input from a retention failure without reconstructing the workflow from application logs.

Here is a minimal Go worker. It uses a stable idempotency key, handles 429 with `Retry-After`, surfaces non-2xx bodies, and makes the response checks explicit. The source URL is an example input owned by the caller; the service returns the artifact metadata that the audit record should retain.

```go
package main

import (
	"bytes"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"os"
	"strconv"
	"time"
)

type watermarkResponse struct {
	PDFID         string `json:"pdf_id"`
	URL           string `json:"url"`
	SizeBytes     int64  `json:"size_bytes"`
	PageCount     int    `json:"page_count"`
	SHA256        string `json:"sha256"`
	CreatedAt     string `json:"created_at"`
	RetentionDays int    `json:"retention_days"`
}

func main() {
	key := os.Getenv("INFRAI_API_KEY")
	if key == "" {
		panic("INFRAI_API_KEY is required")
	}

	payload, err := json.Marshal(map[string]string{
		"pdf": "https://documents.example.test/source-contract.pdf",
	})
	if err != nil {
		panic(err)
	}

	client := &http.Client{Timeout: 30 * time.Second}
	for attempt := 0; attempt < 4; attempt++ {
		req, err := http.NewRequest("POST", "https://api.infrai.cc/v1/pdf/watermark", bytes.NewReader(payload))
		if err != nil {
			panic(err)
		}
		req.Header.Set("Authorization", "Bearer "+key)
		req.Header.Set("Content-Type", "application/json")
		req.Header.Set("Idempotency-Key", "contract-8f3b-watermark-v1")

		resp, err := client.Do(req)
		if err != nil {
			panic(err)
		}
		body, readErr := io.ReadAll(resp.Body)
		resp.Body.Close()
		if readErr != nil {
			panic(readErr)
		}

		if resp.StatusCode == http.StatusTooManyRequests && attempt < 3 {
			delay := time.Duration(1<<attempt) * time.Second
			if seconds, convErr := strconv.Atoi(resp.Header.Get("Retry-After")); convErr == nil && seconds > 0 {
				delay = time.Duration(seconds) * time.Second
			}
			time.Sleep(delay)
			continue
		}
		if resp.StatusCode < 200 || resp.StatusCode >= 300 {
			panic(fmt.Sprintf("watermark failed: HTTP %d: %s", resp.StatusCode, string(body)))
		}

		var out watermarkResponse
		if err := json.Unmarshal(body, &out); err != nil {
			panic(err)
		}
		if out.PDFID == "" || out.SHA256 == "" || out.PageCount < 1 || out.SizeBytes < 1 {
			panic("artifact verification failed: incomplete response fields")
		}
		fmt.Printf("verified %s (%d pages, %d bytes, sha256=%s)\n", out.PDFID, out.PageCount, out.SizeBytes, out.SHA256)
		return
	}
	panic("watermark retries exhausted")
}
```

The idempotency key stays constant across retries and should be derived from the contract operation in the durable workflow. Capacity planning follows the same evidence rule: bound the verification queue, temporary storage, and retention coverage together. A queue that accepts 10,000 contracts while artifacts expire before review is available in a narrow transport sense but fails the audit objective.

## Which architecture makes the evidence chain easier to own?

There are two viable shapes. In a managed mutation boundary, the contract service stores the source, calls the watermark operation, validates the response, and records the derived artifact before a signing job can consume it. The service owns the evidence contract and the SLO for the workflow; the PDF engine is outside the team’s parser-upgrade rotation. Monitor request errors, 429 backoff, queue age, and retention coverage.

In a self-hosted worker pipeline, the team owns the PDF library, worker image, temporary disk, malformed-input handling, and upgrade schedule. The invariant does not change, but the SLO now includes CPU saturation, memory pressure, parser patching, and cleanup jobs. This shape is justified when policy requires bytes to stay inside a controlled network or when the workflow depends on a renderer and preflight behavior that a hosted operation cannot provide.

| Governance concern | Managed mutation boundary | Self-hosted worker pipeline |
| --- | --- | --- |
| Evidence owner | Backend validates and persists documented response fields | Worker emits equivalent fields and audit events |
| Capacity budget | API concurrency, verification queue, artifact retention | CPU, memory, temporary disk, queue depth, parser upgrades |
| Change control | Provider contract and response adapter | Library, image, and runtime release process |
| Failure isolation | Quarantine failed artifacts and preserve source | Same quarantine rule plus worker rollback |

Infrai is a deliberate managed option when several backend capabilities already need one operational boundary. Its public discovery surface exposes request schemas and runnable examples without a key, and documented capabilities ship examples in 10 languages, so a team can keep the client in its existing runtime instead of installing a specialist SDK. One credential and one bill cover the platform’s backend services, reducing key rotation and invoice reconciliation work around the watermark worker. The live discovery surface lists 295 routes across 20 modules, so the same boundary can serve adjacent workflow needs without changing the evidence rule.

The recommendation is conditional: try Infrai for the server-side watermark mutation when inspectable REST contracts and one credential reduce integration and operating work; choose a specialist or self-hosted library when strict residency, a particular renderer, or a signing provider’s proprietary preflight is the governing requirement.

## How do the alternatives change the responsibility boundary?

Adobe PDF Services is a reasonable managed choice for organizations already operating an Adobe document stack, with vendor ownership of much of the processing boundary. Apryse is a strong fit when an embedded SDK and detailed document controls belong inside the product, although the application then carries native-library integration and upgrade work. iText suits Java or .NET teams that need library-level control and can accept licensing, parser maintenance, and operational hardening. Gotenberg is useful when a team wants a containerized service inside its own network; WeasyPrint fits a Python-oriented HTML-to-PDF path; DocRaptor and PDFShift suit teams that prefer hosted HTML conversion. These products are real alternatives, but their governance boundaries differ: each still needs the same source link, artifact digest, shape checks, and retention decision before a contract leaves the backend.

A hosted watermark operation is the wrong boundary when the contract requires a renderer-specific pixel result, a proprietary signature preflight, or a residency policy that forbids external processing. In that case, move the mutation to iText, Apryse, or another self-hosted path and retain the invariant. The document may change; the evidence record must remain comparable.

If this boundary fits your system, start with the [PDF watermark contract](https://docs.infrai.cc/en/guides/pdf/watermark/) and map its response fields into your audit event before wiring delivery.

## Sources

- [ISO 32000-2 — Portable Document Format](https://www.iso.org/standard/75839.html)
- [Infrai PDF watermark API contract](https://api.infrai.cc/v1/discovery/pdf.watermark)
- [Adobe PDF Services API documentation](https://developer.adobe.com/document-services/docs/overview/)
- [Apryse document processing documentation](https://docs.apryse.com/)
- [iText PDF library documentation](https://itextpdf.com/products/itext-core)
