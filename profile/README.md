# ralvarez-apis

API contracts for the Ralva platform: protobuf and OpenAPI definitions, drift-gated in CI.

*Every repository in this org is private; this page describes the work, not the code.*

- `contracts` — API contracts for the platform: protobuf (shared common types plus the identity and notifier service APIs, with Buf lint, protovalidate and generated Go) and OpenAPI (shared REST contracts: auth surface, problem+json errors, pagination).
- `proto-*` — per-service protobuf definitions: auth, internal auth, internal mailer, internal file storage, internal user, user, movies, sync chats, social, and the Buf Registry collection.
- `uns-contracts` — UNS wire contract: protobuf, OpenAPI, JSON Schema and generated Go + TypeScript clients.
