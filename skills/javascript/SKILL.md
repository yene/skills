---
name: javascript
description: Write, debug, refactor, and review JavaScript and TypeScript for browsers and Node.js. Use for frontend behavior, server-side logic, modules, asynchronous operations, runtime validation, or JavaScript tooling.
---

# JavaScript

## Workflow

1. Inspect repository instructions, `package.json`, the lockfile, runtime
   requirements, framework configuration, relevant code, and nearby tests.
2. Identify the execution environment and module system. Preserve the project's
   package manager, CommonJS or ESM conventions, and JavaScript or TypeScript
   choice.
3. Trace the affected behavior and implement a focused change using existing
   components, utilities, and state-management patterns.
4. Run the relevant tests and configured lint, type-check, and build commands.
   Report checks that could not run and why.

## Implementation guidance

- Prefer `const`, small functions, and explicit control flow. Use `let` when
  reassignment is needed; avoid introducing implicit globals.
- Distinguish `null` or `undefined` from valid falsy values. Use `??` when
  defaulting only absent values and `===` unless coercion is intentional.
- Validate data from network responses, storage, forms, and other external
  boundaries. TypeScript types do not validate runtime input.
- Model TypeScript data with precise types and discriminated unions where
  useful. Narrow unknown values instead of using `any`, unsafe assertions, or
  non-null assertions to bypass uncertainty.
- Await promises or explicitly handle their rejection. Do not use asynchronous
  callbacks with `forEach` when completion or error propagation matters.
- Choose sequential or concurrent work intentionally. Bound concurrency for
  expensive operations and use cancellation where the surrounding API supports
  it.
- Handle stale responses and race conditions. Clean up event listeners,
  subscriptions, timers, and in-flight work when their owner is disposed.
- Follow the framework's state and rendering model. Avoid mutating shared
  state or duplicating derived state without a clear need.
- Keep Node.js-only APIs out of browser bundles and secrets out of client code.
  Treat build-time client environment variables as publicly visible.
- Render untrusted content as text or through an established sanitizer.
  Avoid unsafe HTML injection, dynamic code execution, and shell interpolation.
- Preserve accessibility for UI changes: semantic controls, labels, keyboard
  behavior, focus handling, and meaningful loading and error states.
- Add dependencies only when existing platform or project utilities cannot
  reasonably solve the problem; update the existing lockfile with its manager.

## Verification

- Add focused regression tests for changed behavior, including relevant empty
  input, failure, and asynchronous ordering cases.
- Use the existing test environment. Exercise DOM behavior for UI changes and
  actual module or runtime boundaries for server changes.
- Keep time, randomness, and external services controlled in tests.
- Check supported runtimes, exported interfaces, and bundle boundaries. Do
  not claim browser behavior is verified solely because a type check passed.

## Handoff

Summarize the user-visible or runtime change and any limitations. Call out
breaking interface changes or deployment requirements when applicable.
