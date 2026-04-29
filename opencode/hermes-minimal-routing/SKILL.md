---
name: hermes-minimal-routing
description: >-
  Use for real coding work in OpenCode: new features, unknown-cause bugs, refactors,
  performance-sensitive changes, auth/secrets/user-data work, or any task where file
  targets or risks are not fully clear. Automatically routes work through the
  hermes-finder, hermes-analyst, hermes-debugger, hermes-tester, and hermes-security
  subagents at the right moments without replacing superpowers or oh-my-openagent.
compatibility: "OpenCode + superpowers + oh-my-openagent"
metadata:
  author: Hermes Agent
  version: "1.0.0"
---

# Hermes Minimal Routing

This skill adds a lightweight routing layer on top of your current OpenCode stack.
It does NOT replace superpowers workflows or oh-my-openagent orchestration.
It only inserts five focused subagents where they add the most value.

## Goals

- Keep `sisyphus`, `prometheus`, `hephaestus`, and your existing review flow intact.
- Add a fast discovery layer before implementation.
- Add a deep analysis layer before medium/high-risk changes.
- Add a root-cause layer before unknown-cause bug fixes.
- Add explicit test and security gates before completion.
- Insert `@code-reviewer` as the default static-review gate before `@hermes-tester`.

## Routing Rules

### 1. Start with `@hermes-finder` when the target area is not already obvious

Call `@hermes-finder` before implementation when:
- the task touches an unfamiliar module
- the relevant files are not yet known
- you need similar examples before planning or coding
- the user asks where something is implemented

Skip it only when the exact target files are already clear.

### 2. Use `@hermes-analyst` before medium or high-impact changes

Call `@hermes-analyst` before implementation when the task involves any of:
- multiple files or modules
- APIs, schemas, DB queries, caching, messaging, concurrency
- refactors with possible side effects
- compatibility or rollback concerns
- behavior changes that need blast-radius analysis

### 3. Use `@hermes-debugger` before bug fixes with unclear cause

Call `@hermes-debugger` when:
- the bug symptom is known but the root cause is not
- a test fails for unclear reasons
- behavior differs by environment, data, or timing
- there was already one failed or uncertain fix attempt

Do NOT let `@hephaestus` jump straight into editing unless the cause is already known or `@hermes-debugger` has produced a credible fix direction.

### 4. Always run `@code-reviewer` before `@hermes-tester` after meaningful code changes

After any meaningful implementation, refactor, or bug fix:
- call `@code-reviewer` first for static review and correctness/risk findings
- resolve blocking issues or explicitly record why they are acceptable
- then call `@hermes-tester` for executed verification

`@code-reviewer` answers: “Does this look safe and sane?”
`@hermes-tester` answers: “Did we actually execute enough proof that it works?”

### 5. Always run `@hermes-tester` after meaningful code changes

After static review passes:
- call `@hermes-tester`
- require executed verification, not claimed verification
- prefer targeted tests before broad suites
- return a clear gate result: PASS / PASS with caveats / BLOCKED

This test gate complements superpowers TDD. TDD governs how code gets written; `@code-reviewer` governs static quality review; `@hermes-tester` governs whether the finished change is actually verified.

### 6. Run `@hermes-security` for security-sensitive work

Call `@hermes-security` before declaring done when the task touches:
- auth, session, JWT, token, API key, permission, role
- secrets, credentials, env handling
- user data, PII, email, uploads, exports
- query building, templating, shell execution, external callbacks
- trust boundaries, webhook handlers, external integrations

If there is tension between speed and safety, prefer the security gate.

## Scenario Playbooks

### New feature
1. `@hermes-finder` if targets are not obvious
2. `@hermes-analyst` for scope and blast radius
3. `@prometheus` for design/plan when needed
4. `@hephaestus` for implementation
5. existing review flow + `@code-reviewer`
6. `@hermes-tester`
7. `@hermes-security` if sensitive

### Unknown-cause bug
1. `@hermes-finder` if the failure area is unclear
2. `@hermes-debugger`
3. `@hephaestus`
4. existing review flow + `@code-reviewer`
5. `@hermes-tester`

### Refactor
1. `@hermes-finder` if needed
2. `@hermes-analyst`
3. `@hephaestus`
4. existing review flow + `@code-reviewer`
5. `@hermes-tester`

### Auth/secrets/user-data change
1. `@hermes-finder` if needed
2. `@hermes-analyst`
3. `@prometheus` if design decisions exist
4. `@hephaestus`
5. existing review flow + `@code-reviewer`
6. `@hermes-security`
7. `@hermes-tester`

## Non-Goals

Do NOT:
- replace superpowers planning/TDD/review workflow
- replace `sisyphus` as orchestrator
- replace `hephaestus` as implementation agent
- invoke all five agents on every trivial task

## Priority Order

When in doubt, use this priority order:
1. Root cause clarity
2. Blast-radius clarity
3. Security
4. Verification
5. Speed

## Success Criteria

This routing layer is working correctly when:
- unfamiliar tasks start with discovery instead of immediate editing
- bug fixes stop being attempted before root cause is understood
- medium/high-risk changes include dependency and blast-radius analysis
- meaningful code changes end with executed verification
- security-sensitive work gets a dedicated security pass before completion
