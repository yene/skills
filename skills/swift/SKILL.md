---
name: swift
description: Write, debug, refactor, and review Swift applications, libraries, and packages. Use for SwiftUI or UIKit behavior, Swift concurrency, memory management, Codable models, Apple platform integration, and Swift package development.
---

# Swift

## Workflow

1. Inspect repository instructions, `Package.swift` or Xcode configuration,
   deployment targets, Swift language mode, relevant code, and existing tests.
2. Identify platform constraints and the current architecture. Follow existing
   SwiftUI, UIKit, persistence, networking, and dependency-injection patterns.
3. Trace ownership, state changes, actor isolation, and error paths before
   implementing the smallest complete change.
4. Build and run focused tests using the project's established tools and
   destination. On hosts without Xcode or Apple SDKs, run supported package
   checks only and explicitly identify platform validation that is unavailable.

## Implementation guidance

- Prefer value types for independent data and reference types when identity or
  shared lifetime is required. Do not add protocols or abstractions without a
  concrete need.
- Model optionality deliberately. Use optional binding or `guard` rather than
  force unwraps; distinguish absent data from invalid data.
- Represent domain states with enums and associated values where appropriate.
  Keep invalid state combinations out of the model.
- Use throwing functions for recoverable errors. Do not use `try?` to hide
  failures that callers or users need to understand.
- Respect actor isolation and the project's concurrency mode. Keep UI updates
  on the main actor, but do not move expensive synchronous work there.
- Prefer structured concurrency. Preserve task cancellation, manage the
  lifetime of tasks started by views or controllers, and avoid detached tasks
  unless independence is intentional.
- Keep data crossing concurrency boundaries safely transferable. Do not add
  `@unchecked Sendable` or disable isolation checks merely to silence compiler
  diagnostics.
- Analyze closure captures and ownership cycles. Use weak captures when the
  lifetime relationship requires them, not automatically for every closure.
- In SwiftUI, choose state ownership and observation mechanisms supported by
  the deployment target. Maintain stable identity for dynamic collections and
  avoid side effects inside view rendering.
- Keep wire models and domain models separate when their semantics differ.
  Configure `Codable` keys, date formats, and missing-field behavior to match
  the actual contract.
- Check availability before using newer platform APIs. Preserve accessibility,
  localization, and lifecycle behavior in UI changes.
- Use platform-appropriate secure storage for credentials and avoid logging
  sensitive data.

## Verification

- Use the repository's existing XCTest or Swift Testing conventions.
- Test changed behavior, error paths, and relevant state transitions. Include
  a regression test for a bug fix rather than testing only the new structure.
- Make asynchronous tests await deterministic events instead of arbitrary
  sleeps. Cover cancellation or isolation-sensitive behavior when affected.
- Verify supported platform builds and public API compatibility where the
  available toolchain permits; do not equate a Linux package build with an
  Apple application build.

## Handoff

Summarize the behavior change, compatibility constraints, and any unavailable
platform checks. Note deployment-target or public API changes when applicable.
