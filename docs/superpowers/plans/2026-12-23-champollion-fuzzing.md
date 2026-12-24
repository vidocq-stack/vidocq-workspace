# Champollion Fuzzing Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans. Steps use checkbox (`- [ ]`) syntax.

**Goal:** Fuzz Champollion's JSON-P parser, JSON-B deserialization and Protobuf binary decoding (Vidocq/vidocq#271).

**Architecture:** A non-published `champollion-fuzz` module on the class path, run by the existing `etc/fuzz/run.sh`
through its `targets.txt`. Each target checks an oracle beyond "no crash": two ways of reading agree, or a value
written back reads the same.

**Tech Stack:** JDK 25, Jazzer 0.30.0 (`jazzer-junit`, version managed by `vidocq-parent`), JUnit 6.

**Spec:** `docs/superpowers/specs/2026-12-22-robustness-design.md`

## Global Constraints

- Branch `test/champollion-fuzz`, worktree `vidocq/test/champollion-fuzz`; `C` =
  `vidocq-components/vidocq-components-jakartaee/vidocq-components-jakartaee-core/champollion`.
- `champollion-fuzz` copies the build settings of `chappe-fuzz` (class path, `jacoco.skip`, never published).
- Allowed refusals: `jakarta.json.JsonException` (JSON-P), `jakarta.json.bind.JsonbException` (JSON-B),
  `java.io.IOException` (Protobuf). Anything else, `StackOverflowError` and `OutOfMemoryError` included, is a finding.
- A finding: a failing test in the module that owns the code, the fix, a `BUG.md` entry `BUG-20261222-61` to `-80`,
  worded as an ordinary bug. Nothing unfixed is pushed. A remotely exploitable one is told to SECU in private.
- No `vauban/` or Cassini change. Signed and signed-off commits. `-Dmaven.repo.local=<scratch>`, never `~/.m2`.
- New files carry the licence header of a sibling, byte for byte.

## Review Focus

1. A chunk boundary inside a `\uXXXX` escape, a surrogate pair, a number or a multi-byte character: same events.
2. A UTF-16 or UTF-32 body, with or without a byte order mark, cut short: refused with `JsonException`.
3. A `Jsonb` instance reused after a refused document: the next document reads correctly.
4. A patch whose pointer is malformed (`~2`, leading zeros, huge index): refused with `JsonException`.
5. A length prefix larger than the input, in an array decoder and in a stream decoder: `IOException`, no large allocation.

### Task 1: Module and streaming parser target

**Files:** Modify `C/pom.xml` (module after `champollion-architecture-tests`). Create `C/champollion-fuzz/pom.xml`,
`targets.txt`, `src/test/java/io/vidocq/champollion/fuzz/{ChunkedReader,TargetsListedTest}.java`,
`.../fuzz/JsonParserFuzzTest.java`, seeds under `src/test/resources/io/vidocq/champollion/fuzz/`.

**Interfaces:** Produces `ChunkedReader(Reader source, int chunk)`, `ChunkedReader.chunkSize(byte) = 1 << (b & 0x0F)`,
`ChunkedInputStream(byte[] data, int chunk)`; `static List<String> Events.of(JsonParser)` (event names with string and
number values).

- [ ] `TargetsListedTest` red with an unlisted target, then green.
- [ ] `parseText`: `Events` of `new ChampollionJsonParser(String)` equals that of
  `createParser(new ChunkedReader(new StringReader(s), n))`, refusals included (class name of the `JsonException`).
- [ ] Seeds: an object with every value kind, escapes and a surrogate pair across a 512-char boundary, deep nesting.
- [ ] Verify (`-pl C/champollion-fuzz -am verify`), fuzz 90 s, commit.

### Task 2: Byte input and encoding detection

- [ ] `JsonParserFuzzTest#parseBytes`: `createParser(InputStream)` whole versus `ChunkedInputStream`: same `Events`.
- [ ] Seeds: the same document in UTF-8, UTF-16LE/BE and UTF-32LE/BE, with and without a byte order mark.
- [ ] Verify, fuzz, commit.

### Task 3: Values, pointers and patches

- [ ] `JsonValueFuzzTest#readAndWrite`: `createReader(..).readValue()`, written with `createWriter`, read again: equal.
- [ ] `JsonPatchFuzzTest#apply`: the input as a patch array (`createPatch(..).apply`), as a merge patch and as a
  pointer (`createPointer(..).getValue`) on a fixed document: a value or `JsonException`.
- [ ] Verify, fuzz, commit.

### Task 4: JSON-B

- [ ] `JsonbFuzzTest#fromJson`: first byte picks the target type among a record of scalars, a POJO with collections,
  maps, enums, `java.time`, `BigInteger`, `BigDecimal`, `byte[]`, `Object`, `List<Object>`. One shared `Jsonb`.
  `fromJson(String)` and `fromJson(Reader)` give equal results or both `JsonbException`; after it, a fixed valid
  document still reads as expected.
- [ ] Verify, fuzz, commit.

### Task 5: Protobuf binary decoding

- [ ] `ProtobufDecodeFuzzTest#decode`: first byte picks the message among a record with every scalar, repeated, map,
  enum and recursive field, and the `Struct`, `Value`, `ListValue`, `Any` types. `parseFrom(byte[])` and
  `parseFrom(ChunkedInputStream)` give equal messages or both `IOException`; a parsed message serialized and parsed
  again is equal.
- [ ] Verify, fuzz, commit.

### Task 6: Long pass, documentation, review, pull request

- [ ] `etc/fuzz/run.sh` on the Champollion targets, 5 minutes each, private directory in the scratchpad.
- [ ] "Fuzz testing" section in `C/docs/en/modules/ROOT/pages/internals.adoc`; a bullet in `C/AGENTS.md`.
- [ ] One fresh reviewer (Sonnet, effort high) on the whole diff; fix Critical and Important.
- [ ] SonarQube branch analysis: 0 new issue. Push, pull request `[CHAMPOLLION] test(fuzz): … (#271)`.
