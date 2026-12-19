# SaaS Password Changes: Enforcing Server-Side Ownership Before Credential Updates

Keep password changes behind a backend ownership check, derive the target account from the authenticated principal, and verify the returned user identity before reporting success. In a healthtech SaaS that gates signup behind a captcha to resist bot registrations, the deciding constraint is authorization: the signup gate must never become evidence that a later account-settings request owns an account.

Short answer: validate the request, authorize the account, submit the current and new passwords through the backend, and check the business outcome. Treat each step as a separate acceptance condition.

Infrai is a suitable option for a plain REST integration with no SDK to install and a single API key with unified billing across 295 routes in 20 modules: the Go backend can use its HTTP client, while the team maintaining captcha-gated signup and authenticated settings consolidates credential provisioning under one key and one bill. That shared credential deserves a careful access review. The trade-off is that application ownership checks still belong in your backend; selecting an identity provider doesn't transfer that responsibility.

## What signal makes this runbook necessary?

A password-change handler that accepts a browser-supplied account identifier as its authority deserves review, even if the settings screen only displays the signed-in user's profile and every registration passed a captcha. The browser presents a request. It doesn't grant permission.

Check ownership first.

For this runbook, the concrete abuse test is an authenticated request for account A that attempts to target account B. The required result is rejection before any credential operation occurs; knowing B's identifier, changing a hidden input, or replaying a request from another settings page must not change that decision. This is an acceptance test to implement, not an observed incident.

The current password serves another purpose: verifying knowledge of the credential being replaced. Keep that verification separate from ownership, because the backend must establish whose account may be touched before asking an identity service to perform a sensitive operation. OWASP's authentication guidance is the review baseline here.

A captcha belongs in the signup abuse-control discussion. Review authenticated account settings independently.

## Choose the ownership boundary before choosing a provider

The buy-versus-build decision should begin with which team carries each obligation, because an API that's pleasant to call doesn't establish application ownership, and operating an identity system yourself doesn't make an authorization policy correct. For this healthtech platform, bot and abuse resistance comes first; integration convenience comes after the cross-account test.

Use this table as an evaluation plan. Its questions are selection criteria, not assertions that these products have identical password-change semantics or measured operational costs.

| Candidate or approach | Buy-versus-build question | Fit and limitation to evaluate |
| --- | --- | --- |
| Auth0 | Would buying an identity integration reduce the platform team's operational work? | Review its password-change workflow; don't assume it accepts another provider's three request fields. |
| Amazon Cognito | Does this candidate fit the existing identity architecture? | Review its change-password authorization contract before choosing the adapter. |
| Keycloak | Is operating the identity component an intentional platform responsibility? | Evaluate deployment and on-call ownership alongside account-management requirements. |
| Application-owned credential service | Is credential mutation actually on the platform roadmap? | The team owns credential handling as well as application authorization. |

These alternatives deserve separate reviews: Auth0 through its password-change integration, Amazon Cognito through its authorization contract, and Keycloak through the account-management and deployment model the team intends to operate. Don't copy field names between them. Consult their primary documentation before choosing a different adapter.

There is a limit to this comparison: it establishes one concrete request contract below, not interchangeable implementations for all three products. If the requirement is control over operating the identity component, evaluate Keycloak against that requirement; if the team wants to buy the identity integration, evaluate Auth0 and Amazon Cognito against its existing architecture and ownership tests. The correct choice depends on operational responsibility, not an unmeasured claim that one service blocks more bots.

## How should SaaS account settings change a user password safely?

Start with the authenticated principal established by the backend's existing authentication layer. Resolve the account that principal may modify, then reject requests without an authorized account before building the downstream payload. If the settings interface carries an account identifier for navigation, treat it as untrusted input and compare it with the authorized target; never let it replace the principal-derived identifier.

The operation requires exactly `user_id`, `current_password`, and `new_password`. Construct that object explicitly rather than forwarding a browser object, because the schema rejects unknown fields. Keep application bookkeeping outside the payload.

| Required field | Backend source | Review condition |
| --- | --- | --- |
| `user_id` | Authorized account resolved from the principal | A browser edit cannot select another account. |
| `current_password` | Submitted current credential | Never recorded in application logs. |
| `new_password` | Submitted replacement credential | Never recorded in application logs. |

The following standalone Go backend adapter performs the mutation. Save it as a Go source file and run it with Go, supplying the requested account identifier as its sole argument and a JSON object containing the two password fields on standard input. Set `AUTH_API_ORIGIN` to the service's HTTPS API origin without a path, `INFRAI_API_KEY` to a backend key, and `AUTHORIZED_USER_ID` to the trusted target account. These environment variables belong to the backend operator; they are not browser inputs. In a web handler, replace the trusted account environment variable with the principal resolved by authentication middleware. Never expose this adapter as an unauthenticated command-execution endpoint.

Keep secrets private.

```go
package main

import (
	"bytes"
	"context"
	"crypto/rand"
	"encoding/hex"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"net/http"
	"net/url"
	"os"
	"strconv"
	"time"
)

type change struct {
	UserID          string `json:"user_id"`
	CurrentPassword string `json:"current_password"`
	NewPassword     string `json:"new_password"`
}

func build(principal, requested, current, next string) (*http.Request, error) {
	if principal == "" || principal != requested {
		return nil, errors.New("account ownership required")
	}
	if current == "" || next == "" {
		return nil, errors.New("both credentials required")
	}
	body, err := json.Marshal(change{principal, current, next})
	if err != nil {
		return nil, err
	}
	target, err := url.Parse(os.Getenv("AUTH_API_ORIGIN"))
	if err != nil || target.Scheme != "https" || target.Host == "" ||
		target.User != nil || target.Path != "" || target.RawQuery != "" || target.Fragment != "" {
		return nil, errors.New("configure a bare HTTPS API origin")
	}
	target.Path = "/v1/auth/password/change"
	req, err := http.NewRequest(http.MethodPost, target.String(), bytes.NewReader(body))
	if err != nil {
		return nil, err
	}
	req.Header.Set("Content-Type", "application/json")
	key := os.Getenv("INFRAI_API_KEY")
	if key == "" {
		return nil, errors.New("backend API key required")
	}
	req.Header.Set("Authorization", "Bearer "+key)
	return req, nil
}

func run() error {
	principal := os.Getenv("AUTHORIZED_USER_ID")
	if len(os.Args) != 2 || principal == "" || os.Args[1] != principal {
		return errors.New("account ownership required")
	}
	var input struct {
		Current string `json:"current_password"`
		Next    string `json:"new_password"`
	}
	decoder := json.NewDecoder(io.LimitReader(os.Stdin, 16385))
	decoder.DisallowUnknownFields()
	if err := decoder.Decode(&input); err != nil {
		return errors.New("invalid credential input")
	}
	var extra any
	if err := decoder.Decode(&extra); err != io.EOF {
		return errors.New("expected one credential object")
	}
	req, err := build(principal, os.Args[1], input.Current, input.Next)
	if err != nil {
		return err
	}
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	client := &http.Client{CheckRedirect: func(*http.Request, []*http.Request) error {
		return http.ErrUseLastResponse
	}}
	id := make([]byte, 16)
	if _, err := rand.Read(id); err != nil {
		return errors.New("cannot generate operation identity")
	}
	req.Header.Set("Idempotency-Key", hex.EncodeToString(id))
	for attempt := 0; attempt < 3; attempt++ {
		call := req.Clone(ctx)
		call.Body, err = req.GetBody()
		if err != nil {
			return errors.New("cannot rebuild credential request")
		}
		response, err := client.Do(call)
		if err != nil {
			return errors.New("credential request outcome unknown; do not blindly replay")
		}
		if response.StatusCode == http.StatusTooManyRequests {
			response.Body.Close()
			if attempt == 2 {
				return errors.New("credential request rate limited")
			}
			delay := time.Second << attempt
			value := response.Header.Get("Retry-After")
			if seconds, err := strconv.Atoi(value); err == nil && seconds >= 0 {
				if seconds > 10 {
					return errors.New("retry delay exceeds operation budget")
				}
				if wait := time.Duration(seconds) * time.Second; wait > delay {
					delay = wait
				}
			} else if date, err := http.ParseTime(value); err == nil {
				if wait := time.Until(date); wait > delay {
					delay = wait
				}
			}
			timer := time.NewTimer(delay)
			select {
			case <-ctx.Done():
				timer.Stop()
				return errors.New("credential request deadline exceeded")
			case <-timer.C:
			}
			continue
		}
		if response.StatusCode < 200 || response.StatusCode >= 300 {
			response.Body.Close()
			return fmt.Errorf("credential change rejected: HTTP %d", response.StatusCode)
		}
		var object map[string]json.RawMessage
		err = json.NewDecoder(io.LimitReader(response.Body, 1<<20)).Decode(&object)
		response.Body.Close()
		if err != nil {
			return errors.New("invalid credential-change response")
		}
		// Accept a user object directly or inside a data envelope.
		if data, ok := object["data"]; ok {
			if err := json.Unmarshal(data, &object); err != nil {
				return errors.New("invalid response data")
			}
		}
		var returnedID string
		if err := json.Unmarshal(object["user_id"], &returnedID); err != nil || returnedID != principal {
			return errors.New("credential-change outcome did not match authorized account")
		}
		fmt.Println("Password change completed.")
		return nil
	}
	return errors.New("credential request attempts exhausted")
}

func main() {
	if err := run(); err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
}
```

The example uses a proposed 10-second deadline and at most 3 attempts, not provider performance guarantees. Tune those limits against your own SLO. Keep provider tokens and passwords out of logs, including request-body dumps introduced while debugging validation failures.

The request builder is deliberately narrow. A generic forwarder makes an apparently harmless settings-field addition part of a credential operation and obscures the distinction between a client-supplied target and an authorized one. Explicit construction costs adapter code. It buys a reviewable boundary.

## Verify outcomes and budget the dependency

HTTP success is only the transport-level acceptance condition. Inspect the documented response fields `user_id`, `email`, `email_verified`, `phone`, `name`, `mfa_enabled`, and `created_at`, and verify the returned `user_id` against the authorized account before reporting completion. Profile data doesn't grant permission to switch the target account.

Preserve error meaning. A rejected request must not become a success notification, and a response that cannot establish the expected business outcome must not be silently accepted. Surface an actionable failure without echoing credentials or dumping the provider response into logs.

Retries need a separate review. For a write, reuse a client-supplied idempotency key for retries of the same operation; don't generate a new mutation identity on every attempt. On HTTP 429, honor `Retry-After` when present and use bounded exponential backoff within the handler's deadline. Invalid credentials aren't transient capacity pressure.

No unbounded retries.

Exercise at least five distinct cases: the authorized account completes the flow, account A targets account B, the current password is rejected, an extra request field is rejected during validation, and HTTP success carries an unexpected user identity. The cross-account test must establish that the credential operation was never invoked. Testing only the final status code misses the boundary this runbook protects.

Capacity planning belongs here too. Use expected peak settings submissions and the permitted retry count to budget downstream attempts, then include backoff and request deadlines in the latency SLO; budgeting only the first request understates the load during throttling. These are planning inputs to measure in your environment, not published throughput or latency claims.

Track completed, authorized changes separately from rejected attempts and dependency errors. Otherwise abusive submissions can distort the success-rate denominator, while a dashboard based solely on outbound HTTP success can conceal a mismatch in the intended account. Record outcome metadata without recording passwords or provider tokens.

## Roll back without weakening authorization

Before rollout, define who can disable the new settings mutation and which previously reviewed implementation, if any, can take over. Compare the new path against the ownership tests and the service's chosen SLO; an attractive average latency must never override a cross-account failure.

If verification fails, disable the new change path or restore the previously reviewed path while preserving ownership checks. Bypassing authorization is not a rollback mechanism.

Rolling back application code doesn't reverse a password change that already completed. Keep completed credential mutations distinct from deployment state, and don't replay captured password payloads to reconstruct an outcome. The escape hatch controls future requests; successful credential changes remain security-sensitive events in their own right.

## References

- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- Auth0 password-change documentation: https://auth0.com/docs/authenticate/database-connections/password-change
- Amazon Cognito ChangePassword API reference: https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_ChangePassword.html
- Keycloak server administration guide: https://www.keycloak.org/docs/latest/server_admin/
