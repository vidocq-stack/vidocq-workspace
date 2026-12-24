# Cervantes Fuzzing Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: superpowers:executing-plans.

**Goal:** fuzz Cervantes' JWT parsing (#271) in one pull request.

**Spec:** `docs/superpowers/specs/2026-12-22-robustness-design.md`

## Global Constraints

- Jazzer only, test scope; `cervantes-fuzz` is never published, class path, no `module-info.java`.
- Every defect: red unit test in `cervantes-core` first, `BUG.md` entry (BUG-20261222-72 on), private ticket.
- Public text describes a defect as an ordinary bug.

## Review Focus

- A green target that never reaches the claims: the claims target signs its input, its seeds include one accepted token.
- A weak oracle: an accepted token is checked against its claims with `BigDecimal`, not with the code's own `long`.
- JWE: acceptance checked against the protected header.

## Tasks

### Task 1: module `cervantes-fuzz`

`JwtFuzzTest` (package `io.vidocq.cervantes.internal`), `targets.txt`, seeds. Targets and oracles:

| Target | Input | Oracle |
|---|---|---|
| `token` | the token text | always a `JwtValidationException` |
| `claims` | payload bytes, signed RS256 | refused, or accepted with `exp`, `nbf`, `iat`, `iss`, `aud` really satisfied and every accessor answering |
| `header` | protected header bytes, signed RS256 | refused, or accepted only if `alg` is `RS256` |
| `encryptionHeader` | JWE protected header | refused, or accepted only with a supported `alg`, `A256GCM`, `cty=JWT` |
| `ecSignature` | signature bytes of an ES256 token | always refused |
| `jwks` | JWK(S) document | keys, or a `JwtValidationException` |

### Task 2: run each target, fix what they find (TDD), run again

### Task 3: docs (`BUG.md`, `AGENTS.md`, `internals.adoc`), Error Prone, local Sonar, review, PR, fuzz nightly and TCK nightly (CERVANTES) on the branch
