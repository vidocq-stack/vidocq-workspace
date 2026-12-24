# Foy Fuzzing Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: superpowers:executing-plans. Steps use checkbox syntax.

**Goal:** Fuzz Foy's parsers of request bytes and of deployment descriptors every night (Vidocq/vidocq#271).

**Architecture:** A non-published `foy-fuzz` module, copy of `champollion-fuzz` (class path, `jazzer-junit`, `targets.txt`), depending on `foy-core`. A target sits in the package of the class it fuzzes. `etc/fuzz/run.sh` finds it by itself.

**Tech Stack:** Jazzer 0.30.0 (managed by `vidocq-parent`), JUnit 5, JDK 25.

**Spec:** `docs/superpowers/specs/2026-12-22-robustness-design.md`

## Global Constraints

- Test code only; no published module gains a dependency. One PR, `[FOY]`.
- A defect found: red unit test in `foy-core` first, then the fix, then a `BUG.md` entry (ids `BUG-20261222-65` to `-80`). Public text describes it as an ordinary bug.
- Zero new SonarQube issue (and Error Prone clean) before push. Never install into `~/.m2`.

## Review Focus

- A canonical path that still holds a `.` or `..` segment, a `\` or a control character (`;` parameters, `%2e`, overlong UTF-8).
- A parameter list that passes the configured limit through malformed pairs.
- Multipart temporary files left behind after a refused body.
- A parser leaving with an exception its caller does not expect (500 instead of 400).
- A `web.xml` that costs much more than its size.

## Tasks

### Task 1: module, cookies, paths
**Files:** `foy/foy-fuzz/{pom.xml,targets.txt}`, `foy/pom.xml`, `src/test/java/io/vidocq/foy/internal/http/{CookieHeaderFuzzTest,RequestPathsFuzzTest}.java`, seeds.
- [ ] `parseCookieHeader(String)`: throws nothing; no cookie with an empty name.
- [ ] `RequestPaths.canonicalize(String)`: null, or starts with `/`, no `.`/`..` segment, no `//`, no `\`, no char `< 0x20` or `0x7f`; `normalize(result)` equals `result`.
- [ ] Replay seeds, then 90 s per target.

### Task 2: request parameters
**Files:** `src/test/java/io/vidocq/foy/internal/bridge/ParametersFuzzTest.java`.
- [ ] `HttpServletRequestImpl.decodeInto(map, String, UTF_8, new ParameterCount(100, 0))`: only `TooManyParametersException`; at most 100 values.

### Task 3: multipart
**Files:** `src/test/java/io/vidocq/foy/internal/http/MultipartFuzzTest.java`.
- [ ] `extractBoundary(contentType)`: throws nothing.
- [ ] `parse(body, "B", Limits(1024, 4096, 64, 8, 512, 8), PartStorage(tmp))`: only `IOException` or `MultipartLimitException`; at most 8 parts of at most 1024 bytes; after `storage.close()` or a refusal the directory is empty. Short reads of 1 byte give the same parts.

### Task 4: descriptors
**Files:** `src/test/java/io/vidocq/foy/internal/webxml/WebXmlFuzzTest.java`.
- [ ] `WebXmlParser.parse` and `parseFragment`: only `IOException`.

### Task 5: close
- [ ] `foy/AGENTS.md` and docs "Fuzz testing" as for Champollion; `BUG.md`.
- [ ] Five minutes per target, review of the branch by one fresh agent, Sonar, Error Prone, push, PR.
