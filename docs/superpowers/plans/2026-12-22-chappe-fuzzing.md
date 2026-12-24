# Chappe Fuzzing (lots 0 and 1) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Jazzer fuzz targets for every network-facing parser of Chappe, replayed in `verify` and fuzzed one hour every night.

**Architecture:** A non-published module `chappe-fuzz` without `module-info.java` holds the targets, each in the package of the class it fuzzes (class path, so package-private classes are reachable). A root script runs one Maven invocation per target and keeps findings on the runner host.

**Tech Stack:** Java 25, JUnit 6.0.3, Jazzer (`com.code-intelligence:jazzer-junit:0.30.0`, Apache-2.0, test scope), Maven via `./mvnw`, Forgejo Actions.

**Spec:** `/Users/yblazart/projects/perso/vidocq-workspace/docs/superpowers/specs/2026-12-22-robustness-design.md`
Ticket: Vidocq/vidocq#271. Later plans: Champollion, Foy, Mansart/Cervantes/Ravel, chaos, soak.

## Global Constraints

- Worktree `vidocq/test/chappe-fuzz`, from `origin/main` (`BRANCH=test/chappe-fuzz BASE=origin/main mani run wt-add -p vidocq`, after `git fetch`). All paths below are relative to it. `$C` = `vidocq-components/vidocq-components-transport/chappe`.
- Every Maven call: `./mvnw -ntp -Dmaven.repo.local=<scratch>/m2-fuzz -Dmaven.repo.local.tail=$HOME/.m2/repository`. Never install into `~/.m2`.
- Jazzer only, test scope, only in `*-fuzz` modules; no runtime dependency; no change to any published module's sources in this branch.
- A target accepts the parser's documented rejection only. Any `RuntimeException` or `Error` (including `StackOverflowError`, `OutOfMemoryError`) fails it.
- `verify` replays committed inputs only (no `JAZZER_FUZZ`): deterministic, no wall-clock assertion.
- **A finding stops the task.** Its input (saved by Jazzer under `src/test/resources`) is never committed to this branch and never pasted in a commit, PR, ticket or CI log. It gets a red test plus fix in a separate PR, a `BUG.md` entry worded as an ordinary bug (ids BUG-20261222-61 to -80), and, if remotely exploitable, a private report to SECU.
- Commits: `git commit -S -s`, Conventional Commits in English, trailers `Co-Authored-By: <model> <noreply@anthropic.com>` and `Claude-Session: <session link>`.
- File headers copied byte for byte from a sibling. Cognitive complexity <= 15. No code under `vauban/` or Cassini.

## Review Focus

- A truncated frame or message (channel closes mid-read): rejected with an I/O exception, never a loop.
- A read that returns progress of zero bytes or one byte at a time: same result as a single read.
- A second message on a reused decoder or parser (HPACK table, `parser.reset()`): no state leaks from the first.
- Declared lengths far larger than the bytes sent: no allocation of the declared size.
- The nightly log of a failing target: names the target and nothing of the input.

The first three are exercised by the targets of Tasks 2 to 5 (fragmented channel, two messages); the fourth by Jazzer's memory sanitizer and a bounded heap (Task 1); the fifth by Task 7.

---

### Task 1: `chappe-fuzz` module and HPACK target (the spike)

**Files:**
- Modify: `vidocq-parent/pom.xml` (property `jazzer.version` = `0.30.0`, `jazzer-junit` in `dependencyManagement`), `$C/pom.xml` (add `<module>chappe-fuzz</module>` after `chappe-grpc-client`), root `.gitignore` (`.cifuzz-corpus/`), `.gitattributes` (`**/*Inputs/** binary`)
- Create: `$C/chappe-fuzz/pom.xml`, `$C/chappe-fuzz/src/test/java/io/vidocq/chappe/http/h2/HpackDecoderFuzzTest.java`, seeds under `$C/chappe-fuzz/src/test/resources/io/vidocq/chappe/http/h2/HpackDecoderFuzzTestInputs/decode/`

**Interfaces:**
- Produces: module `chappe-fuzz`; convention "one class `<Target>FuzzTest`, one `@FuzzTest void <method>(FuzzedDataProvider data)`, seeds in `<Class>Inputs/<method>/`".

pom: parent `chappe-parent`; dependencies `chappe-api`, `chappe-http`, `chappe-websocket`, `chappe-grpc`, and `junit-jupiter`, `jazzer-junit` (test). Properties as in `chappe-test-support` (deploy, install, javadoc, source, gpg skipped; `sonar.coverage.exclusions`) plus `jacoco.skip=true` (Jazzer#1035), central publishing skipped, **no** `maven-deploy-plugin` override. Surefire: `useModulePath=false`, `argLine` = `@{argLine} -XX:+EnableDynamicAgentLoading -Xmx1g`.

- [ ] **Step 1: Write the target**

```java
@FuzzTest(maxDuration = "1m")
void decode(FuzzedDataProvider data) {
    var decoder = new HpackDecoder(4096, 8192, 65536);
    byte[] first = data.consumeBytes(data.consumeInt(0, 4096));
    byte[] second = data.consumeRemainingAsBytes();
    for (byte[] block : List.of(first, second)) {
        long[] size = {0};
        try {
            decoder.decode(ByteBuffer.wrap(block), (n, v) -> size[0] += n.length() + v.length() + 32);
        } catch (Http2ConnectionException expected) {
            return;
        }
        assertTrue(size[0] <= 65536);
    }
}
```

- [ ] **Step 2: Seeds.** Commit at least: an indexed static field (`0x82`), a literal with incremental indexing, a Huffman-coded literal, a dynamic table size update; take the bytes from the existing HPACK tests of `chappe-http`.
- [ ] **Step 3: Regression mode.** `./mvnw ... -Dgib.disable=true -pl $C/chappe-fuzz -am verify` → BUILD SUCCESS, and the surefire report of `chappe-fuzz` shows `Tests run` > 0 (one per seed).
- [ ] **Step 4: Prove it can fail.** Temporarily lower the last assertion to `<= 10`, rerun Step 3 → FAIL; revert.
- [ ] **Step 5: Fuzzing mode and override.** `JAZZER_FUZZ=1 ./mvnw ... -pl $C/chappe-fuzz -am test -Djazzer.max_duration=20s -Dtest='HpackDecoderFuzzTest#decode' -Dsurefire.failIfNoSpecifiedTests=false` → libFuzzer statistics in the output, stops after about 20 s (not 1m), coverage counters (`cov:`) above 0.
- [ ] **Step 6: Report the spike.** If Step 3 or 5 fails (JUnit 6, JDK 25, instrumentation), stop and return to the spec; do not work around it.
- [ ] **Step 7: Commit** `test(chappe): fuzz the HPACK decoder`

### Task 2: HTTP/1.1 request head and chunked body

**Files:** Create `$C/chappe-fuzz/src/test/java/io/vidocq/chappe/http/HttpRequestParserFuzzTest.java`, `ChunkedInputStreamFuzzTest.java`, `$C/chappe-fuzz/src/test/java/io/vidocq/chappe/fuzz/FragmentedChannel.java`, seeds.

**Interfaces:**
- Produces: `public final class FragmentedChannel implements ReadableByteChannel { FragmentedChannel(byte[] bytes, int chunk) }`: returns at most `chunk` bytes per read, then -1. Used by Tasks 3 to 5.
- Consumes: `HttpRequestParser.parse(ByteBuffer, ReadableByteChannel, HttpRequestImpl, ServerConfig)`, `new ChunkedInputStream(ByteBuffer, ReadableByteChannel, Consumer<Headers>, long maxBodySize)`. Read `HttpRequestParserTest` for how buffer and target are built.

- [ ] **Step 1: Targets.** `parseHead`: chunk size `consumeInt(1, 64)`, `ServerConfig.DEFAULT`; accepts `ParseException`, `EOFException`; after a complete result, `parser.reset()` and parse the remaining bytes the same way. `readChunked`: `maxBodySize` 65536; read to EOF; accepts `IOException`; assert the bytes returned <= 65536.
- [ ] **Step 2: Seeds** from `HttpRequestParserTest` and the chunked tests: GET, POST with headers, chunked with trailers, chunk extension, and each smuggling shape already tested (bare CR, bare LF).
- [ ] **Step 3: Verify** regression mode (Task 1 Step 3) → SUCCESS; then each target 10 minutes in fuzzing mode (Task 1 Step 5 command) → no finding.
- [ ] **Step 4: Commit** `test(chappe): fuzz the HTTP/1.1 head and chunked body parsers`

### Task 3: HTTP/2 frame reader

**Files:** Create `$C/chappe-fuzz/src/test/java/io/vidocq/chappe/http/h2/Http2FrameReaderFuzzTest.java`, seeds.

- [ ] **Step 1: Target** `readFrames`: `new Http2FrameReader(ByteBuffer, FragmentedChannel)` with a 32 KiB buffer prepared as `HttpConnection`/`H2Peer` do; call `readFrame(16384)` until an `IOException`; assert the number of frames returned <= input length / 9, and for each `DataFrame` `data().remaining() <= 16384`.
- [ ] **Step 2: Seeds:** one frame of each type of `Http2Frame`, built with `H2Wire`'s layout, plus a padded DATA and a padded HEADERS with priority.
- [ ] **Step 3: Verify** regression, then 10 minutes of fuzzing.
- [ ] **Step 4: Commit** `test(chappe): fuzz the HTTP/2 frame reader`

### Task 4: WebSocket frame reader

**Files:** Create `$C/chappe-fuzz/src/test/java/io/vidocq/chappe/websocket/internal/WebSocketFrameReaderFuzzTest.java`, seeds.

- [ ] **Step 1: Target** `readFrames`: `new WebSocketFrameReader(65536).readFrame(ByteBuffer, FragmentedChannel)` in a loop until `IOException` (`WebSocketProtocolException` is one); assert each `payload().remaining() <= 65536` and control frames <= 125.
- [ ] **Step 2: Seeds:** masked text, masked binary with 16-bit length, 64-bit length header, ping, close, continuation.
- [ ] **Step 3: Verify** regression, then 10 minutes of fuzzing.
- [ ] **Step 4: Commit** `test(chappe): fuzz the WebSocket frame reader`

### Task 5: gRPC framing, gzip and gRPC-Web

**Files:** Create `$C/chappe-fuzz/src/test/java/io/vidocq/chappe/grpc/internal/GrpcFrameReaderFuzzTest.java`, `GrpcWebFramingFuzzTest.java`, seeds.

- [ ] **Step 1: Targets.** `readMessages`: `new GrpcFrameReader(65536, decompressor)` where the decompressor reads through `GzipMessageInputStream` up to 65537 bytes (as `GrpcInflateBudget` does, `GrpcInflateBudget.java:148`; use `GrpcInflation` instead if its construction needs no server); `readMessage` until `null` or `IOException`; assert message length <= 65536. `trailers`: `base64Decode` then `parseTrailerPayload`; accepts `IllegalArgumentException` from `base64Decode` only if its Javadoc or callers document it, otherwise that is a finding.
- [ ] **Step 2: Seeds:** empty message, plain, gzip, two members concatenated, base64 trailer frame.
- [ ] **Step 3: Verify** regression, then 10 minutes of fuzzing per target.
- [ ] **Step 4: Commit** `test(chappe): fuzz gRPC framing and gzip messages`

### Task 6: TLS handshake and buffer loop

**Files:** Create `$C/chappe-fuzz/src/test/java/io/vidocq/chappe/http/SslHandlerFuzzTest.java`, seeds, test keystore generated the way `TlsTest` obtains its own.

- [ ] **Step 1: Targets** over a loopback `SocketChannel` pair, server-mode engine. `handshake`: the client writes the fuzz bytes and shuts its output; `doHandshake(Duration.ofSeconds(2))` must end in `IOException` or return. `afterHandshake`: a client `SSLSocket` layered over a plain socket completes the handshake, then the bytes are written raw to the plain socket and the output shut; `read` until -1 or `IOException`. Client on a virtual thread, both ends closed in `finally`.
- [ ] **Step 2: Seeds:** a captured ClientHello, a truncated record, an oversized record length, a bad content type.
- [ ] **Step 3: Verify** regression, then 10 minutes per target; open descriptors after the run of a single seed replayed 1000 times are back to the start value.
- [ ] **Step 4: Commit** `test(chappe): fuzz the TLS handshake and record loop`

### Task 7: Nightly run

**Files:** Create `etc/fuzz/run.sh`, `$C/chappe-fuzz/targets.txt` (one `Class#method` per line), `$C/chappe-fuzz/src/test/java/io/vidocq/chappe/fuzz/TargetsListedTest.java`, `.forgejo/workflows/fuzz-nightly.yml`.

**Interfaces:** `etc/fuzz/run.sh <total-seconds> <private-dir>`: finds every `*-fuzz/targets.txt`, gives each target `total/count` seconds, one Maven call per target, prints only `<module> <Class#method> PASS|FAIL <seconds>`, sends all Maven output to `<private-dir>/<date>/<target>.log`, moves files newly created under `src/test/resources` there, exits 1 if any target failed. `FUZZ_MAVEN` overrides `./mvnw` (for tests).

- [ ] **Step 1: `TargetsListedTest`** asserts that the set of `@FuzzTest` methods found in the module equals the lines of `targets.txt`. Run it with an incomplete file → FAIL; complete it → PASS.
- [ ] **Step 2: Script test.** With `FUZZ_MAVEN` set to a stub that prints `SECRET-INPUT` and exits 1: `etc/fuzz/run.sh 80 <tmp>` prints a `FAIL` line per target, never `SECRET-INPUT`; the logs in `<tmp>` contain it; exit code 1. With a stub exiting 0: exit 0.
- [ ] **Step 3: Workflow**, modelled on `zap-nightly-chappe.yml`: cron `30 5 * * *` shifted if `sbom-scan.yml` uses it, `workflow_dispatch`, `runs-on: fuzz-private`, `timeout-minutes: 100`, `JAZZER_FUZZ=1`, `etc/fuzz/run.sh 3600 /fuzz-findings`, Slack on failure on `main` only, no artifact upload.
- [ ] **Step 4: Ask Yann** to add the `fuzz-private` label and the `/fuzz-findings` host volume to one runner of `macuntu` (runner configuration, not done by the agent). Without it the job stays queued.
- [ ] **Step 5: Commit** `ci(fuzz): fuzz every target one hour each night`

### Task 8: Documentation, analysis, pull request

**Files:** Modify `$C/docs/en/modules/ROOT/pages/internals.adoc` (section "Fuzz testing": targets, both modes, Jazzer named as a test dependency, how a finding is handled), `$C/AGENTS.md` (one line: class path module, why).

- [ ] **Step 1: Documentation**, then commit `docs(chappe): describe the fuzz tests`
- [ ] **Step 2: Full check** `./mvnw ... verify` from the root on the branch → SUCCESS.
- [ ] **Step 3: SonarQube** branch analysis as in the workspace `AGENTS.md`, "Code quality" → zero new issue (needs `SONAR_TOKEN`; if absent, ask Yann).
- [ ] **Step 4: Open the PR** titled `[WIP] [CHAPPE] [PARENT] [CI] test(fuzz): fuzz Chappe's network parsers (#271)`; remove `[WIP]` once green; dispatch the workflow on the branch once the runner label exists.
- [ ] **Step 5: Report** to Yann and KIKANUX_VIDOCQ; comment #271 (no box ticked before merge). Do not post `/merge`.
