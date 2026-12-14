@AGENTS.md

<!--
  AGENTS.md is the single source of agent instructions for the Vidocq workspace.
  Edit the shared rules there; keep this file to the Claude Code specific tooling below.
-->

## Claude Code agents and skills available in this workspace

Defined in `.claude/agents/` and `.claude/skills/` — use proactively when the context is suitable:

- Agents: `java-modules-guardian` (`module-info.java` audit), `classfile-codegen` (Class-File API + APT), `tck-runner` (official Jakarta TCK runners), `virtual-threads-reviewer` (concurrency review), `dependency-gatekeeper` (zero-dep `pom.xml` review).
- Skills: `/log-bug` (adds an entry to the `BUG.md` of a component folder of the monorepo, or of a repository outside it), `/log-bench` (same, for `BENCH.md`), `/viduke-illustration` (the Viduke images of a vidocq.dev blog post, made through Claude in Chrome in Gemini or another image generator).
