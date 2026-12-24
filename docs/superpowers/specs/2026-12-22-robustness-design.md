# Robustness for 1.0.0: fuzzing, chaos and soak tests

Status: in progress since 2026-12-22: fuzzing delivered for Chappe, Champollion, Foy, Mansart and Cervantes; chaos and
soak to do. Progress is tracked in #279.
Tickets: Vidocq/vidocq#271, #272, #273, under umbrella #279. RC1: 2027-01-15; 1.0.0: 2027-01-31 (dates may move).

## Intent

1.0.0 adds the proof that the runtime holds in production: network-facing parsers survive arbitrary input,
the server behaves in a bounded way with hostile clients and failing dependencies, and the assembled
runtime does not drift over 24 hours.

**Goals**: a fuzz target and corpus for every parser listed in #271; repeatable chaos tests with an expected,
bounded behaviour each; a soak harness with a 30-minute nightly run and a 24-hour run before each release,
recorded in `BENCH.md`.

**Non-goals**: DAST (done: the two ZAP nightlies passed on 2026-12-21 and 22); comparison with competitors and
native image soak (#272 comment, ADR 0001; see open points); performance tuning.

**Failure even if it "works"**: flaky tests in `./mvnw verify`; a runtime dependency added; a crashing input
published before its fix; fuzz targets that only reach the first validation check.

## Constraints

- Java 25, no runtime dependency. Jazzer is a test dependency of non-published modules, justified in the PR
  and named in the reference page of the module concerned.
- TDD. One PR per component. A `vauban/` change goes in its own PR. Cassini code is not modified (defects are
  reported to its author).
- A defect: red test first, then the fix, in a PR separate from the harness; a `BUG.md` entry (ids
  BUG-20261222-61 to -80 for that day). A remotely exploitable defect is worded as an ordinary bug in all
  public text, and reported privately.

## Decisions taken (Yann, 2026-12-22)

- Engine: Jazzer only. No home-made fuzzer.
- Long mode: every night, about one hour in total.
- 24-hour soak: on `macuntu`.

## Where the fuzz tests live

Jazzer does not work on the Java module path (split package between `jazzer` and `jazzer-junit`,
CodeIntelligenceTesting/jazzer#1064, open). Fuzz tests therefore run on the class path.

| Approach | Trade-off |
|---|---|
| **A. One non-published `<brick>-fuzz` module per component (proposed)** | Parser modules' builds are untouched and Jazzer stays out of them; the class path reaches internal packages without `--add-exports`. Costs about six small modules, and a documented exception to the strict Java Modules rule. |
| B. Tests in each parser module, second surefire execution with `useModulePath=false` | No new module; fragile surefire setup in shipped modules, Jazzer on their test classpath. |
| C. A single fuzz module at the root | One setup; breaks one-PR-per-component and is rebuilt by any change. |

## Design

**Targets.** One `@FuzzTest` per entry point. A target accepts the documented rejection of the parser
(its own exception type, a limit error) and fails on anything else: undeclared exception,
`StackOverflowError`, `OutOfMemoryError`, timeout, broken invariant (for example decode/encode/decode).

| Component | Targets |
|---|---|
| Chappe | HTTP/1.1 request line, headers, chunked body; HTTP/2 frames; HPACK decoder; the handshake and buffer loop of `SslHandler` (records themselves are decoded by the JDK); WebSocket frames; gRPC framing and gzip |
| Champollion | JSON-P parser; JSON-B deserialization; Protobuf binary decoding (`.proto` parsing is build time: out) |
| Foy | multipart; `web.xml` and fragments; cookies; URL decoding and path normalisation |
| Mansart, Cervantes, Ravel | JDQL parser; JWT and JWK; `${}` expression expansion and converters (file formats are decoded by the JDK) |

**In `verify`.** Jazzer's regression mode replays the committed inputs: seconds, deterministic, no mutation.
Seeds are taken from existing hardening tests and `BUG.md` cases. Inputs live in Jazzer's inputs directory
(`src/test/resources/<package>/<Class>Inputs/<method>`), marked `binary` in `.gitattributes`.

**At night.** `.forgejo/workflows/fuzz-nightly.yml`, modelled on the ZAP ones. Jazzer fuzzes one test per JVM,
so a script loops over the targets and splits the hour between them. JaCoCo is off in fuzz modules
(Jazzer#1035: crash with JDK 25).

**Chaos (#273).** JDK-only tests on virtual threads, in `verify`, built on `chappe-test-support` (HTTP/2
fixtures only today: the HTTP/1.1 and TLS ones are to be written): slow and
stalled readers, resets mid-request and mid-response (HTTP/1.1, HTTP/2, TLS), oversized headers and bodies,
then exhausted JDBC pool, thread limits and a database going away at runtime level. Each test states its
bound (memory, connections released, status returned) and waits on events, never on wall-clock bounds.
Includes the fix of foy BUG-20261010-03, in its own
Foy PR. The failing database is an H2 server in a separate process, killed during the test.

**Soak (#272).** A reference application (REST, Servlet, JSP, Data), grown from the petstore example; a load
driver; a sampler every 10 s (heap, old generation, RSS, threads, descriptors, connections, p50/p99/p999,
errors) and a verdict script (no growth trend, no error). 30 minutes nightly in CI; 24 hours on `macuntu`
with its runners stopped, raw series kept, summary in `BENCH.md`.

## Order

0. Spike: one Jazzer target on Chappe with JDK 25. Confirms class path setup, regression mode, the command-line
   override of the duration, and behaviour on the CI runners. A failure comes back to this design.
1. Chappe fuzz and the nightly workflow. 2. Champollion. 3. Foy. 4. Mansart, Cervantes, Ravel.
5. Chappe chaos, then runtime chaos. 6. Soak harness, early enough for a full 24-hour run before RC1.

Each delivered lot updates its ticket and the line of #279.

## Open points

1. **Crashing inputs on a public forge** (needs Yann): CI logs and artifacts are readable by others.
   Proposed: the nightly job runs on a runner label of its own on `macuntu` (today `vidocq-runner` is shared by
   several hosts), prints only the target name and its result, and writes inputs and stack traces to a host
   directory. This needs a runner configuration change on `macuntu`. A crashing input becomes public only in
   the PR that also holds its fix.
2. The #272 comment also asks for competitor comparison and native image runs: proposed out of 1.0.0.
3. Cassini's form and multipart decoders are network-facing but not listed in #271: proposed out of this
   campaign, and suggested to Cassini's author.

## Left to the builder

Module names, surefire settings, load driver, sampler format, thresholds of the verdict script (justified by
a first calibration run).
