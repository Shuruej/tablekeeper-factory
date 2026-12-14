# Tablekeeper Factory

## Factory workflow

The project documents a five-seat engineering workflow:

1. Architect defines scope, acceptance criteria, and stage boundaries.
2. Builder implements the stage and records an immutable artifact manifest.
3. Red Team QA independently probes regressions and adversarial cases.
4. Verifier rebuilds and validates the frozen artifact after QA approval.
5. Commander coordinates handoffs without replacing specialist ownership.

The mandates are generic: substitute the problem specification and workspace rather than embedding application-specific URLs, selectors, or expected responses into the role instructions.

## Product architecture and tradeoffs

- Python 3.12 threaded HTTP services with state locking for atomic booking, migration, recurrence, and replanning operations.
- In-memory state by design. Fresh instances do not persist restaurant or reservation data across restarts.
- JSON export/import validation in the internal implementation.
- Bundled IANA timezone data for daylight-saving gaps, folds, and UTC-duration arithmetic without runtime network access.
- Bounded scrypt password hashing and request idempotency receipts.
- Static same-origin browser assets; no separate frontend service or runtime package download.
- The public Stage 4 entrypoint seeds two fictional restaurants and blocks internal test/reset routes.

## Failure detection and recovery

The recorded engineering workflow caught and addressed fixture precedence and identifier collisions, empty availability views, stale booking context, cancellation flow defects, import consistency, recurrence boundaries, history/replan edge cases, forged input, and stale cross-tab sessions. Final package validation was performed against the built application image, not only an unpackaged browser preview.

These are project-reported engineering outcomes. The original collaboration-room transcript and private working logs are deliberately kept out of this public source release to avoid publishing conversation history and tool output. The public repository does not claim that those private artifacts are independently verifiable here.

## Validation evidence and limits

The private release audit recorded successful shipped suites for all four stages and browser/session checks. The audit also compared the accepted source and runtime package manifests. Those results describe the recorded test runs, not a guarantee against external private evaluator tests.

A Band room cost indicator was observed at approximately USD 174 during development; it was not verified against an invoice and must not be treated as confirmed cash expenditure. Provider-level usage and actual billed cost were unavailable.

## Release boundary

This repository contains application source, tests, role mandates, and run instructions. It excludes the original room export, private logs, and local working evidence. The demo is intentionally ephemeral and is not a production deployment with durable storage.
