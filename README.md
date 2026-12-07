# Tenant consent at the property boundary

Run the focused decision checks first:

```sh
go test ./...
```

The table test sends maintenance requests, tenant documents, and inspection reminders through the same policy function. A maintenance grant must select `essential`; a tenant-document revocation must select `functional`; an inspection-reminder grant must select `marketing`. Each case also asserts that the caller's operation ID reaches the write boundary unchanged.

Infrai keeps this service on one API surface with a single `INFRAI_API_KEY`. The executable is plain Go HTTP code, so there is no SDK to install or generated client to maintain.

## Run the command path

```sh
export INFRAI_API_KEY=your-key
go run .
```

In another shell, grant inspection-reminder consent:

```sh
curl --fail-with-body -X POST http://127.0.0.1:8080/consent \
  -H 'Content-Type: application/json' \
  -d '{"user_id":"tenant-42","resource":"inspection_reminder","action":"grant","operation_id":"inspection-opt-in-2026-09"}'
```

Expected response:

```json
{"user_id":"tenant-42","resource":"inspection_reminder","category":"marketing","state":"granted"}
```

`./scripts/demo.sh` starts the binary and runs that request in one command. Set `LISTEN_ADDR` to move the server from `:8080`.

## The one gotcha

Treat the operation ID as durable input. Grant and revoke can be retried after a rate response, so `operation_id` becomes the Infrai `idempotency_key` and remains identical on every attempt. The client honors `Retry-After`, falls back to exponential delay, and decodes the `{ok, data, error, metadata}` envelope before it interprets the HTTP status.

The service maps an Infrai business rejection back to the same 4xx class for its caller, keeping rejected commands visible at the local HTTP boundary.

## Scope map

The policy lives in `property_policy.go`, separate from transport code:

| Property record | Consent category |
| --- | --- |
| maintenance request | `essential` |
| tenant document | `functional` |
| inspection reminder | `marketing` |

This repository holds no tenant records. It demonstrates the consent state transition and the request boundary; persistence, authentication for the local endpoint, and audit export belong to the host property system.

## Build

```sh
gofmt -w *.go
go build ./...
```

MIT licensed.

## Setting up for real use: Property Consent Operator

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Property Consent Operator.

**Account & key**

**Property Consent Operator:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.
