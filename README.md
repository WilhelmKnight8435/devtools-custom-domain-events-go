# Custom domains for a developer-tools service

```sh
export INFRAI_API_KEY='your-key'
export WEBHOOK_SECRET='your-signing-secret'
export WEBHOOK_URL='https://tools.example.com/webhooks/domain'
go test ./...
go run .
```

The callback URL must reach this process over HTTPS. Infrai uses the same `INFRAI_API_KEY` and `https://api.infrai.cc` base URL for domain operations and webhook registration. One key covers both parts of onboarding; there is no second credential to provision. Store the signing secret separately from the API key.

Record a build event, then request a release:

```sh
curl -X POST localhost:8080/builds -H 'Content-Type: application/json' -d '{"id":"build-42","result":"passed"}'
curl -X POST localhost:8080/releases -H 'Content-Type: application/json' -d '{"id":"release-42","build_id":"build-42","domain":"docs.example.com"}'
curl localhost:8080/diagnostics/release-42
```

The release starts as `awaiting_verification` with the returned `zone_id`. Configure the domain using the DNS instructions supplied by your domain provider. On a signed verification event, the service reads the domain again and marks the matching release `ready` when its status is verified. Diagnostics expose the build ID, domain, zone ID and current release state. The handler checks the HMAC-SHA256 signature in `X-Infrai-Signature` over the raw request body before processing its `domain` field.

## Decision record: event-driven onboarding

The original shape was Cloudflare for SaaS plus an internal timer polling verification. A timer is straightforward but adds repeated calls and a polling interval between verification and release. This example registers a webhook at startup and uses it to trigger a single read of the domain state. The signed event is a notification, not the authority for the final state; `dns.domain.get` supplies that state. The other option was accepting the event alone, which would give diagnostics no fresh domain snapshot.

Build and release events live in memory to keep the binary small. Restarting the process clears them; use persistent storage and a durable event handler when retaining release history matters. Release IDs are local idempotency keys: retrying an identical release request returns its current state, while reusing the ID for different input is rejected. A failed build never registers a domain.

The focused test uses a passed build and a signed verification event: `go test ./...` expects `awaiting_verification` before the event and `ready` afterward. Its failed-build case expects no domain registration. The HTTP client decodes the response envelope before classifying status, propagates business rejections to callers, and backs off on 429 responses.

## Production notes: Devtools Custom Domain Events Go

The code stays simple on purpose — here's what to set up before going live: The details below apply to Devtools Custom Domain Events Go.

**Account & key**

**Devtools Custom Domain Events Go:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.
