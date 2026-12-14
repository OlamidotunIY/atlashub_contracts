# Contract module documentation standard

The contracts repository is a schema authority, not an executable business service. It therefore does not reproduce fake domain, application, infrastructure, or presentation layers. Those layers live in the producing and consuming repositories.

Each contract module document records:

1. owning producer and approved consumers;
2. exposure: public, authenticated management, or private;
3. commands, queries, and events;
4. request, response, error, pagination, idempotency, and authorization context;
5. event envelope, ordering key, compatibility, and sensitive-field rules;
6. generated language packages and transport;
7. producer/consumer rollout and breaking-change tests.

The module document must also include concrete message field trees, RPC request and response types, event payloads and ordering keys, stable errors, transport metadata, package exposure, generated artifacts, ACLs, privacy classification, pagination and idempotency behavior, compatibility rollout, CI stages, operational recovery, and the complete proposed proto/testdata file list. A table of package names without these details is not a completed design.

## Cross-repository rule

A read may use a versioned query RPC. A state change is either a command sent to the owning service's public API or a fact delivered asynchronously. No consumer writes another service's database. Required asynchronous delivery uses the producer's outbox and consumer's inbox; this repository defines the envelope but implements neither.

## Shared schemas

Common schemas contain transport primitives only. They cannot contain domain entities, repositories, business policies, mutable service state, credentials, or a universal model imported into every bounded context.
