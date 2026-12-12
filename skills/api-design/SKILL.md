---
name: api-design
description: Design, review, document, and evolve HTTP APIs and their contracts. Use for endpoint and schema design, OpenAPI specifications, authentication and authorization boundaries, pagination, errors, idempotency, versioning, or API compatibility.
---

# API design

## Workflow

1. Inspect existing API conventions, consumers, specifications, handlers, and
   contract tests. Determine whether the task is a new contract or an evolution
   of an existing one.
2. Identify consumer use cases, resources, trust boundaries, data sensitivity,
   and operational constraints. Clarify unresolved decisions that materially
   change behavior or compatibility.
3. Define the contract before implementation: operations, inputs, outputs,
   status codes, error shapes, permissions, and relevant lifecycle rules.
4. Implement the smallest consistent change and update the existing API
   specification, examples, and directly affected clients.
5. Validate the specification and exercise the contract through focused tests.
   Identify compatibility risks and required migration steps.

## Contract guidance

- Follow the API's existing naming and serialization conventions. For new
  resource-oriented HTTP APIs, prefer resource nouns and use HTTP methods
  according to their semantics.
- Keep GET operations free of requested state changes. Define retry semantics
  explicitly; do not assume that a method alone makes an implementation safe
  to retry.
- Distinguish omitted fields, explicit `null`, and empty values. Specify types,
  formats, constraints, defaults, and unknown-field behavior.
- Define partial updates precisely, including how fields are cleared. Reuse an
  established patch format when the API already has one.
- Use meaningful HTTP status codes and a consistent, machine-readable error
  shape. Follow an existing error standard or consider Problem Details for a
  new HTTP API. Include safe diagnostic context, not stack traces or secrets.
- Specify authentication and enforce authorization on every affected resource,
  object, and sensitive field. Never trust client-supplied ownership claims.
- Bound request sizes and expensive operations. Define rate-limit behavior and
  retry guidance where relevant.
- Paginate unbounded collections. Specify stable ordering, maximum page size,
  continuation behavior, and consistency expectations; choose cursors or
  offsets based on access patterns rather than habit.
- Define idempotency for retryable side effects, including key scope, retention,
  payload mismatch, concurrent duplicates, and replayed responses.
- Address concurrent updates with conditional requests or another explicit
  conflict policy when lost updates matter.
- For asynchronous operations, define acceptance, status lookup, terminal
  states, failure details, and cancellation semantics if supported.
- Use consistent timestamp, identifier, and numeric representations. Account
  for client precision limits and exact monetary values.
- Keep responses limited to data consumers need, and avoid exposing internal
  storage details or sensitive fields.

## Compatibility and verification

- Review existing consumers before changing field types, requiredness, enum
  values, status codes, ordering, or error behavior. Additive changes can still
  break strict clients.
- Prefer backward-compatible evolution. When a break is necessary, define the
  versioning, deprecation, and migration approach using repository conventions.
- Keep the OpenAPI document or other existing contract artifact aligned with
  implementation. Document request, response, and failure examples.
- Test actual serialized responses and status codes, not only internal handler
  return values. Cover validation failures and denied access as well as success.
- Test pagination boundaries, duplicate requests, and update conflicts when
  those behaviors are introduced or changed.
- Reuse existing specification validators and contract-test tooling; do not
  add a new framework solely to document a small change.

## Handoff

Summarize the contract change and compatibility impact. State unresolved
decisions, migration requirements, or validation limitations explicitly.
