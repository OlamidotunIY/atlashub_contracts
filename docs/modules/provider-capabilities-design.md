# Provider Capability Contracts Design (`provider-capabilities`)

**Status:** Proposed v1alpha1.

## Ownership and exposure

Defines credential-free private views and facts about merchant payment connections, capabilities, environment, country/currency eligibility, and health. Java Integrations owns behavior.

- Producer: **Java Integrations**
- Consumers: Java Pay, Trusted Checkout/Storefront services
- Exposure: **Private internal**
- Package: `atlashub.integrations.v1alpha1`
- Transport: Native gRPC/Connect private service and internal events

This package is published wire language. It contains no aggregate, repository, persistence, provider client, or authorization policy.

## Message definitions

### `ProviderConnectionCapabilityView`

```text
ProviderConnectionCapabilityView
├── string connection_id
├── string organization_id
├── string provider_key
├── PaymentEnvironment environment
├── ConnectionStatus status
├── repeated CapabilityView capabilities
├── HealthStatus health
└── Timestamp verified_at
```

- No external merchant ID unless consumer explicitly needs safe reference.
- No credential reference/secret.

### `CapabilityView`

```text
CapabilityView
├── string operation
├── repeated string merchant_country_codes
├── repeated string currencies
├── repeated string customer_country_codes (only when operation requires)
├── CapabilityStatus status
└── repeated Limitation limits
```

- Eligibility is provider × operation × merchant country × currency × environment.

### `EligibleConnectionRequest`

```text
EligibleConnectionRequest
├── string organization_id (trusted context)
├── string operation
├── string merchant_country
├── string currency
├── PaymentEnvironment environment
└── optional customer context
```

- Organization cannot be accepted from an untrusted browser body.

## Commands

| RPC/operation | Request | Response | Idempotency and authorization |
|---|---|---|---|
| None | — | — | This package defines no mutation. |

## Queries

| RPC/operation | Request | Response | Read semantics |
|---|---|---|---|
| ListEligibleProviderConnections | EligibleConnectionRequest | EligibleConnectionResponse(connection views) | Read-only; intersects published matrix, verified account capability, permission, limits, and health. |
| GetProviderConnectionCapabilities | connection_id, trusted organization context | ProviderConnectionCapabilityView | Organization scoped. |
| GetProviderCatalog | country, environment | ProviderCatalogView | Documented matrix with revision/effective date. |

## Events

| Event | Payload | Ordering/deduplication | Meaning |
|---|---|---|---|
| ProviderConnectionActivated | connection_id, organization_id, provider, environment, capabilities | connection_id / event_id | Verified connection became active. |
| ProviderCapabilityChanged | connection_id, added, removed, matrix_revision | connection_id + aggregate_version | Verified capability set changed. |
| ProviderConnectionHealthChanged | connection_id, health, reason_code | connection_id + aggregate_version | Routing health changed. |
| ProviderConnectionDisabled | connection_id, reason_code | connection_id / event_id | Connection cannot be selected. |

All events use the common envelope and are facts in past tense. Consumers deduplicate by event ID and apply only compatible aggregate/event versions. Events do not instruct a consumer to bypass its own command invariants.

## Errors

- `PROVIDER_CONNECTION_NOT_FOUND`
- `PROVIDER_CONNECTION_NOT_ACTIVE`
- `CAPABILITY_UNAVAILABLE`
- `COUNTRY_UNSUPPORTED`
- `CURRENCY_UNSUPPORTED`
- `ENVIRONMENT_MISMATCH`
- `CONNECTION_UNHEALTHY`
- `CONTRACT_VERSION_UNSUPPORTED`

Errors carry stable code, safe message, correlation ID, retryability, and field violations where relevant. Internal stack traces and provider payloads are excluded.

## Security and privacy

- Credential references, API keys, OAuth tokens, webhook secrets, and client secrets are prohibited.
- Private service requires workload identity and organization authorization.
- TEST and LIVE remain explicit payment context, not global user session state.
- Catalog limitation text is safe and contains no provider confidential data.

## Compatibility rules

- Existing field numbers are never reused and removed fields are reserved.
- New enum values require an UNSPECIFIED value and consumers tolerate unknown values.
- Pagination ordering and idempotency semantics are part of the contract.
- Buf format, lint, build, and breaking checks run before merge.
- Generated DTOs are mapped at service adapters and never become domain entities.
- Alpha promotion requires producer fixtures and consumer compilation/tests in every generated language.

## Generated packages

- Java producer/consumer package
- TypeScript private Storefront gateway package if approved
- No public Theme SDK export

## Contract tests

1. Golden binary/JSON fixtures for every request, response, event, enum, and error.
2. Producer mapping tests for required fields and authorization context.
3. Consumer tests for unknown fields/enums, optional values, pagination, replay, and out-of-order facts.
4. Public export test proving private service descriptors and sensitive fields are absent.
5. Buf breaking baseline and generated Java/TypeScript/Python compilation as applicable.

## Detailed schema specification

### Proto source layout

```text
proto/atlashub/provider_capabilities/v1alpha1/
├── provider_capabilities_messages.proto
└── provider_capabilities_errors.proto
testdata/atlashub/provider_capabilities/v1alpha1/
├── binary/
├── json/
├── invalid/
└── compatibility/
```

Each proto declares `syntax = "proto3"`, an explicit package, language package options, imports from approved common schemas only, and comments describing ownership, authorization, idempotency, ordering, units, optionality, and PII classification.

### Message file inventory

| Message | Proto file | Mapping rule |
|---|---|---|
| `ProviderConnectionCapabilityView` | `provider_capabilities_messages.proto` | Generated DTO maps to an application/adapter DTO; it is never persisted or used as a domain aggregate. |
| `CapabilityView` | `provider_capabilities_messages.proto` | Generated DTO maps to an application/adapter DTO; it is never persisted or used as a domain aggregate. |
| `EligibleConnectionRequest` | `provider_capabilities_messages.proto` | Generated DTO maps to an application/adapter DTO; it is never persisted or used as a domain aggregate. |

### Service definition inventory

| Method | RPC kind | Required metadata | Server behavior |
|---|---|---|---|
| None | Message/event-only package | — | No service descriptor is generated. |

A command service never exposes repository-shaped CRUD. RPC names use business language. Long remote/provider workflows return an accepted operation/status reference instead of holding the call until completion.

### Field-number allocation and evolution

- Fields 1–15 are reserved for stable identity and primary data; frequently encoded fields are assigned deliberately.
- New fields append unused numbers. Removed fields reserve both number and name.
- `optional` is used where absence differs from the scalar default.
- Maps are avoided when a repeated typed entry needs validation, ordering, or future fields.
- Timestamps use `google.protobuf.Timestamp`; durations use `Duration`; money uses the common canonical decimal message.
- Every enum begins with `*_UNSPECIFIED = 0`. Consumers reject UNSPECIFIED only when the operation requires a value and tolerate future unknown values.
- IDs are opaque strings at cross-repository boundaries even when an owning database currently uses numeric keys.
- Decimal amounts, hashes, versions, country codes, currency codes, and URI fields document normalization explicitly.

### Request metadata contract

```text
authorization             workload/user credential at supported transport layer
x-atlashub-correlation-id  caller-provided or gateway-generated UUID
idempotency-key            required for state-changing operations
x-atlashub-contract        package/version for diagnostics and staged rollout
traceparent                W3C trace context
```

Tenant, organization, storefront, actor, and environment values are accepted only according to each service's trust boundary. A field in a protobuf request is data, not authorization.

### Event envelope and delivery

This package defines no domain event. It may import the common envelope but must not invent event semantics.

Kafka/event headers and protobuf payload must agree on event ID, type, schema version, producer, aggregate ID/version, occurred time, correlation ID, and causation ID. A mismatch is quarantined. Ordering is guaranteed only within the documented partition key.

### Error-to-transport mapping

| Error category | gRPC/Connect code | HTTP mapping | Retry |
|---|---|---|---|
| Invalid request/field violation | INVALID_ARGUMENT | 400 | No, after correction |
| Missing/invalid authentication | UNAUTHENTICATED | 401 | After authentication |
| Authenticated but forbidden | PERMISSION_DENIED | 403 | No |
| Scoped resource absent | NOT_FOUND | 404 | Usually no |
| Version/idempotency/state conflict | ABORTED or ALREADY_EXISTS | 409 | Re-query before retry |
| Quota/rate limit | RESOURCE_EXHAUSTED | 429 | Respect retry metadata |
| Dependency temporarily unavailable | UNAVAILABLE | 503 | Bounded backoff if safe |
| Internal invariant/unknown | INTERNAL | 500 | No blind command retry |

Error details use the common typed error message. Provider response bodies, SQL errors, stack traces, credential hints, and tenant-sensitive existence information are never serialized.

### Exposure and package-splitting checks

- Public TypeScript exports are generated from an explicit allowlist, not every proto in the repository.
- Internal service descriptors fail CI if imported by the public browser package.
- Event-only packages do not accidentally export command clients.
- Browser packages contain no API key, provider credential, admin IAM, finance-tool, or worker-control field.
- Generated packages pin the exact schema commit and expose a machine-readable descriptor digest.

### Complete generated-code mapping

| Language | Adapter location | Mapping expectation |
|---|---|---|
| Java | owning Spring inbound/outbound transport adapter | Generated request → application command/query; domain result → generated response. |
| TypeScript | Storefront/Portal/SDK infrastructure adapter | Generated DTO → immutable local model; browser bundle receives only approved exposure. |
| Python | Intelligence/internal adapter when approved | Generated DTO stays at transport edge; no protobuf types in model/core logic. |

### Consumer rollout sequence

1. Add backward-compatible schema and golden fixtures.
2. Publish prerelease generated packages.
3. Update consumers to understand the new field/enum while producers still omit it.
4. Deploy consumers and confirm compatibility telemetry.
5. Deploy producer emission or behavior.
6. Observe unknown-version/error/decode metrics.
7. Promote package version; reserve removed fields only after supported consumers migrate.
8. For incompatible semantics, create a new versioned package/service and run both during migration.

### Detailed contract test matrix

| Test | Required assertion |
|---|---|
| Buf lint/build | Naming, packages, imports, comments, field rules, and descriptors are valid. |
| Buf breaking | No field reuse, incompatible type/cardinality/service removal, or forbidden enum mutation. |
| Golden binary | Old fixture decodes with new schema and preserves unknown fields where runtime supports it. |
| Golden JSON | Canonical field names, optional presence, enums, timestamps, money, and page tokens are stable. |
| Invalid fixtures | Missing required semantic values, malformed IDs/currency/country/URI, oversized pages, and UNSPECIFIED enums map to stable errors. |
| Producer mapping | Every application result/error maps without leaking domain/persistence/provider classes. |
| Consumer mapping | Unknown fields/enums, absent optional values, pagination, replay, and out-of-order events are handled. |
| Public export | Private messages/services are absent from browser descriptor and package exports. |
| Multi-language compile | Generated Java/TypeScript/Python packages compile and run fixture round trips where those consumers are approved. |

### Complete proposed files

```text
proto/atlashub/provider_capabilities/v1alpha1/
├── # message: ProviderConnectionCapabilityView
├── # message: CapabilityView
├── # message: EligibleConnectionRequest
├── provider_capabilities_messages.proto
└── provider_capabilities_errors.proto
docs/modules/provider-capabilities-design.md
testdata/atlashub/provider_capabilities/v1alpha1/
buf.yaml
buf.gen.yaml
buf.lock
```

### Definition of done

The contract module is complete only when schemas, ownership/exposure documentation, golden and invalid fixtures, Buf checks, generated-package compilation, producer mappings, approved consumer mappings, public-export checks, rollout notes, and compatibility telemetry exist. A valid proto file alone is not completion.

## Operation-level compatibility and security matrix

### Command methods

| Command | Tests before publication | Rollout guard |
|---|---|---|
| None | No mutation service. | Future command requires owner/security review. |

### Query methods

| Query | Tests before publication | Cache and visibility guard |
|---|---|---|
| None | No query service. | Future query requires exposure review. |

### Event schemas

| Event | Producer fixture | Consumer cases |
|---|---|---|
| None | No event fixture. | Future event requires ordering, idempotency, retention, and privacy review. |

## ACL and exposure

| Exposure | Authentication | Authorization | Restriction |
|---|---|---|---|
| Public | Anonymous or supported customer session | Verified host/storefront and operation policy | Public gateway and explicit public package only |
| Management | User/BFF/OIDC session | Organization/creator/resource permission | Authenticated management gateway/package |
| Private service | Workload identity or mTLS equivalent | Service allowlist and tenant/operation scope | Private network and descriptor package |
| Internal event | Broker workload identity | Topic produce/consume ACL and schema allowlist | Private topic and internal event package |

A service has one declared exposure. Reusing an internal message in a public API requires a separate reviewed public message.

## Field privacy classification

- **PUBLIC:** explicitly safe for the intended public response/cache key.
- **INTERNAL:** operational identity/status restricted to authenticated or private callers.
- **CONFIDENTIAL:** business/customer data with least privilege, protection, minimization, and retention.
- **SECRET:** prohibited from responses, events, logs, fixtures, and public packages.
- **DERIVED SENSITIVE:** hashes, hints, risk/capability signals that may enable correlation and remain restricted.

Every field comment states classification. Fixtures use synthetic values and pass secret/PII scans.

## Pagination token requirements

The token is opaque, integrity protected, method/caller/filter/sort/version scoped, and expiring. Consumers never parse it. Mismatched or expired context returns a stable invalid-token error rather than silently starting another query.

## Idempotency requirements

Each command scopes its key to tenant/resource/operation, stores request hash and operation result, returns the same compatible result for an identical replay, rejects a different request using the key, and retains the record through the maximum retry window. Unsafe commands are never automatically retried without this behavior.

## Observability

- Server: method count/latency/status/error/contract version/page-size bucket/idempotent replay/schema rejection.
- Client: method count/latency/error/retry/cancel/contract version/compatibility failure.
- Events: produced/consumed/no-op/retry/DLQ, oldest outbox/inbox age, version gap and schema rejection.
- Labels exclude tenant/user/store IDs, emails, arbitrary URLs/errors, tokens, and other high-cardinality values.
- Trace context carries correlation and causation without sensitive request/response bodies.

## Schema review checklist

- [ ] Producer, consumers, exposure, package, transport, and business owner declared.
- [ ] Field numbers, names, types, cardinality, optionality, normalization, units and timezone reviewed.
- [ ] Pagination, ordering, idempotency, authorization and error semantics explicit.
- [ ] No request field is mistaken for authorization context.
- [ ] Privacy classification and retention documented.
- [ ] Public export and private-descriptor exclusion tests pass.
- [ ] Buf format/lint/build/breaking and fixtures pass.
- [ ] Generated consumers compile and test against prerelease.
- [ ] Mixed-version rollout, metrics, rollback and deprecation plan documented.

## Compatibility runbook

| Signal | Cause | Response |
|---|---|---|
| Decode rejection | Producer emitted unsupported schema/type | Stop producer; restore compatible emission; replay quarantined facts when safe. |
| Unknown enum breaks consumer | Consumer assumed exhaustive known values | Fix safe unknown handling; deploy consumers before resuming producer. |
| Private descriptor in public export | Export allowlist regression | Block/revoke package, fix export test, republish and investigate exposure. |
| Idempotency conflicts rise | Client key reuse or hash/scope mismatch | Inspect safe hashes/client version and correct client; do not bypass conflict. |
| Page token errors rise | Context changed or token expired | Preserve query context or deliberately restart pagination. |
| Event version gaps persist | Ordering key error or consumer outage | Restore consumer/order and replay or rebuild projection. |

## Deprecation

Deprecation identifies consumers, replacement, deadline, overlap and usage telemetry. Removed field numbers and names are reserved. A method/event cannot be removed based only on repository search because generated/external consumers may exist.

## Package publication artifacts

```text
dist/
├── descriptors/atlashub.provider_capabilities.v1alpha1.binpb
├── java/atlashub-provider-capabilities-v1alpha1-<version>.jar
├── typescript/provider-capabilities/
│   ├── package.json
│   ├── dist/
│   └── README.md
├── python/atlashub_provider_capabilities_v1alpha1-<version>.whl
├── sbom/
├── checksums.txt
├── provenance.json
└── release-notes.md
```

Only languages with approved consumers are published. Public and private TypeScript packages have different export maps and descriptor inputs; a private symbol cannot be hidden merely through documentation.

### CI pipeline

1. Format and lint all proto and documentation files.
2. Build descriptors and run breaking comparison against the configured baseline.
3. Validate package ownership, exposure annotations, field privacy comments, and reserved fields.
4. Run golden binary/JSON and invalid fixture suites.
5. Generate approved languages in clean containers with pinned plugins.
6. Compile generated packages and execute round-trip tests.
7. Run public-export/private-symbol and secret/PII scans.
8. Run producer and available consumer contract tests against prerelease artifacts.
9. Produce checksums, SBOM, provenance, descriptor digest, and release notes.
10. Publish prerelease; promotion requires rollout approval and passing downstream verification.

### Release notes requirements

Release notes list package/version, schema commit and descriptor digest, producer/consumer owners, added/deprecated/reserved fields and methods, semantic changes, exposure/security changes, generated package coordinates, required consumer action, mixed-version rollout order, monitoring signals, rollback, and removal deadline.

### Ownership review

CODEOWNERS requires the contract maintainers, producing service owner, security reviewer for public/private exposure changes, and at least one affected consumer for semantic or compatibility-sensitive changes. A green Buf check cannot replace business-owner approval.
