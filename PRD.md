# PRD — AI Task Execution Platform
Status: proposed product requirements for a personal backend project.

## Problem and users
A developer integrating long-running AI tasks needs durable state, bounded costs and a reliable way to see progress even when a worker dies.

## Scope
Submit, inspect and cancel tasks; bounded execution and retries, worker recovery, event stream, model-adapter abstraction, observable costs and evaluation hooks. Simulated providers are the default for demos and tests. No claim of live model verification unless recorded separately.

## Acceptance criteria
- A worker failure or expired lease can recover the task without two executions committing the final result.
- Duplicate submissions obey the documented idempotency contract; cancellation follows a reproducible state transition.
- Budget limits stop additional tool/model work. API responses and logs do not disclose provider keys.
- Consumers can follow progress and reconnect using the documented semantics. Demonstrate with deterministic fixtures.

## Before external exposure
Require a trusted HTTPS edge, documented proxy behavior, revocable credentials, a bounded request body, per-identity quotas, tenant separation if enabled, and evidence for each target environment.
