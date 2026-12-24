# Mansart JDQL fuzzing Implementation Plan

**Goal:** fuzz the JDQL parser (`JdqlAst.parse`, shared by the annotation processor, the runtime and the dev console). Last Mansart item of vidocq#271.

**Spec:** `docs/superpowers/specs/2026-12-22-robustness-design.md`

**Worktree:** `vidocq/test/mansart-fuzz`, branch `test/mansart-fuzz`.

## Task 1: module and target

- Create `mansart/mansart-fuzz/` (pom modelled on `foy/foy-fuzz`, parent the Mansart POM, dependency `mansart-data-core`), listed in `mansart/pom.xml` before `mansart-architecture-tests`; `targets.txt`: `JdqlFuzzTest#parse`.
- Oracle: `parse` returns a statement or throws `JdqlAst.ParseException`, nothing else. A statement it accepts only names attributes of the entity (head of a dotted path), positional parameters are 1 or more, and the parts its kind needs are there.
- Seeds: one per statement kind and predicate form. Dictionary: keywords, functions, attribute names, punctuation.

## Task 2: fuzz, fix, review

- Fuzz 5 minutes locally; every finding becomes a red test in `mansart-data-tests`, then a fix, a `BUG.md` entry (ids from BUG-20261222-67) and a private ticket.
- Independent review: does green prove anything?
- SonarQube branch analysis, Error Prone, PR `[MANSART] test(data): fuzz the JDQL parser (#271)`.

## Review focus

Numbers out of range (`?99999999999`, `1.2.3`, a long past `Long`), `?0`, deep nesting, a very long `AND`/`OR` chain, a dotted path ending in a dot.
