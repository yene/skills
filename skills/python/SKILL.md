---
name: python
description: Write, debug, refactor, and review Python applications, libraries, scripts, and tests. Use for Python tasks involving typing, packaging, asynchronous code, data handling, or application behavior.
---

# Python

## Workflow

1. Inspect repository instructions, supported Python versions, dependency
   manifests, relevant code, and nearby tests. Use the existing package manager
   and environment; do not introduce a new toolchain by default.
2. Trace the behavior being changed, including callers, side effects, and failure
   paths. For a bug, reproduce it with the smallest useful test or example.
3. Implement the smallest complete change using existing conventions.
4. Run focused tests and the repository's configured formatting, linting, and
   type checks for the affected code. Report blockers rather than implying that
   an unavailable check passed.

## Implementation guidance

- Prefer clear functions and explicit data flow over unnecessary classes,
  metaprogramming, or generic frameworks.
- Add type annotations at public boundaries and where they clarify complex
  data. Use types supported by the project's minimum Python version; avoid
  `Any` and type ignores as substitutes for modeling the data correctly.
- Validate external input at its boundary. Distinguish missing values from
  valid falsy values such as `0`, `False`, and empty collections.
- Avoid mutable default arguments. Make ownership and mutation of shared
  collections explicit.
- Use context managers for files, locks, transactions, and other resources.
  Keep cleanup reliable on both success and failure.
- Catch specific exceptions only where recovery or useful context is possible.
  Preserve exception causes when translating errors, and never silently swallow
  failures.
- Keep blocking work out of asynchronous event loops. Preserve cancellation
  and bound concurrency when interacting with external services.
- Use timezone-aware datetimes where an absolute instant is required. Use
  `Decimal` or integer minor units when exact monetary arithmetic is required.
- Use parameterized database queries. Do not interpolate untrusted data into
  SQL or shell commands, and do not log secrets.
- Change dependencies only when necessary, updating the existing lockfile
  through the project's package manager.

## Verification

- Test observable behavior, not private implementation details.
- Cover the changed happy path, relevant boundary inputs, and a meaningful
  failure path. For a bug fix, include a regression case that fails before it.
- Use the existing test runner and fixtures. Mock external boundaries rather
  than the logic under test, and keep tests deterministic.
- Check that public signatures, serialized data, and supported Python versions
  remain compatible unless a breaking change was requested.

## Handoff

Summarize the behavioral change and any remaining limitations. Identify
compatibility or migration requirements when applicable.
