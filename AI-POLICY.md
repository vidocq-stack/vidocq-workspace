# AI policy

**Status: draft, not adopted yet.** Section 8 lists what the maintainers still have to decide; it goes away when they
adopt the text. Until then, `AGENTS.md` applies as it is.

This policy covers every contribution to Vidocq, human or machine-assisted: code, tests, documentation, issues, reviews
and posts on [vidocq.dev](https://vidocq.dev). In case of doubt, it prevails over the other documents.

## 1. Where we stand

**Vidocq is AI-assisted, human-owned and TCK-verified.** AI tools are welcome, and nobody has to use one. Three things do
not change with the tool:

- a person answers for each contribution;
- the use of AI is said, not hidden;
- the official TCKs and our tests judge the result, not the reputation of a model or of an author.

## 2. The author is a person

- **The author and the committer of a commit are the person who submits it**, never a tool.
- **Only a person signs.** The GPG signature, the `Signed-off-by:` line and the signature of the CLA commit the person who
  gives them. An agent may run `git commit` on your machine, with your agreement: the signature is still yours, and so is
  what it certifies.
- **You answer for what you submit as if you had typed it.** With the CLA (section 5), you state that the contribution is
  your original creation and that, to the best of your knowledge, it violates no right of a third party. "The tool wrote
  it" is not an answer to a question about your code.

Why: a program cannot be the author of a work under United States copyright law (*Thaler v. Perlmutter*, D.C. Circuit,
18 March 2025; the Supreme Court declined to hear the case on 2 March 2026). The same decision says that this rule does
not prevent the protection of a work that a person made with the assistance of AI. It does not say how much
of the work the person must do, and it does not settle the question in other countries.

## 3. Say that an AI helped

Add one `Co-Authored-By:` trailer for each tool that produced part of a commit, with its real name and model:

```text
Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
```

It records **where the content comes from**. It does not make the tool an author, despite the name of the trailer.

| Say it | No need to |
|---|---|
| code, tests, configuration or documentation that a tool wrote or rewrote, even if you edited it after | completion of a line, spelling, formatting, renaming by the IDE |
| a fix or a design that you took from a tool's proposal | a question asked to understand the code or a specification |
| an issue, a review or a report drafted by a tool: one sentence in the text | |

- A post on vidocq.dev written with an AI ends with a line that says so.
- If you forgot the trailer, say it in the pull request. Never rewrite `main` for it.
- Never remove the trailer of a commit to make it look written by hand.

## 4. What stays with a person

An agent prepares, a person decides. An agent never does these on its own:

- **merge** a pull request, or arm its merge;
- **report a vulnerability**, in public or in private: it tells its user, who follows
  [`SECURITY.md`](https://codefloe.com/Vidocq/governance/src/branch/main/SECURITY.md);
- **publish** a release, a post or a message in the name of the project;
- **change** an access right, a secret or a branch protection;
- **claim** a certification or a compatibility.

## 5. Review and origin of the code

- **Read the whole diff before you submit it**, and be able to explain each part. What you cannot explain does not go in.
- **Prove it.** A test that failed before the change, the build, and the TCK when the change touches what it covers. Say
  what you did not check. A tool that says "all tests pass" proves nothing: read the output.
- **Write from the specification, not from another implementation.** Do not ask a tool to copy, translate or rewrite the
  source of an existing implementation (Weld, Jersey, Tomcat, Hibernate, SmallRye, ...), and do not give it that source as a model.
  If you reuse third-party code on purpose, say so: its origin and its licence go in the pull request.
- **We measure it.** [`PROVENANCE-AUDIT.md`](PROVENANCE-AUDIT.md) compares our sources with those of the reference
  implementations. The run of 27 July 2026 found no reproduced code in the 13 components it covers, within the
  limits stated in its section 5.

## 6. What you give to a tool

Most AI tools send what they read to a provider. Check its terms, and never give it:

- a password, a token, a private key or the content of a file that holds one;
- personal data about somebody else;
- a vulnerability that is not public yet, its proof of concept or the input that triggers it, unless a maintainer agreed
  to the tool;
- the code or documents of your employer or of a client, without their agreement.

## 7. How we review

- The same criteria apply with or without AI. A pull request is not refused because a tool helped, nor accepted faster.
- Keep it small. A reviewer may ask you to explain a passage or to split a change, and may close a pull request whose
  author cannot answer for it.
- The review of an AI tool helps; it does not replace the review of a maintainer.
- Check an issue before you open it: reproduce the problem yourself. A list of suspicions produced by a tool is not a
  bug report.

## 8. To be decided by the maintainers

1. **`Co-Authored-By:` or `Assisted-by:`?** The Eclipse Foundation notes that `Assisted-by` is becoming the usual tag for an
   AI assistant. It would say better what section 3 explains, but nearly all our history uses `Co-Authored-By:`.
2. **Merging on order.** Is a merge done by an agent on the explicit order of a maintainer a merge by a person? `AGENTS.md`
   and `TESTING-AND-REPORTING.md` say that a human merges; section 4 says "on its own".
3. **What is new here.** The threshold of section 3, the ban on giving another implementation as a model (section 5) and most
   of sections 6 and 7 were not written anywhere before. Do they match the practice, past and present?
4. **Vulnerabilities (section 6).** Which tools are accepted for security work?
5. **The audit.** It covers neither the runtime nor seven components (Peano, Ibarra, Bodoni, Humboldt, Kerckhoffs, Noether,
   Tassis), and the code it read has changed since. When do we run it again, and does a component need it to become stable?
6. **`AI-AUTHORSHIP-STATUS.md`**, cited by `PROVENANCE-AUDIT.md`, is not in the repository. Publish it, or remove the
   mention?
7. **Legal review.** Sections 2 and 5 touch on copyright. Should a lawyer read them before adoption?

## Sources

- [`AGENTS.md`](AGENTS.md): rules for coding agents; [`docs/agent-lessons.md`](docs/agent-lessons.md): how to apply them.
- [`CLA.md`](https://codefloe.com/Vidocq/governance/src/branch/main/CLA.md),
  [`CONTRIBUTING.md`](https://codefloe.com/Vidocq/governance/src/branch/main/CONTRIBUTING.md) and
  [`TESTING-AND-REPORTING.md`](https://codefloe.com/Vidocq/governance/src/branch/main/TESTING-AND-REPORTING.md) of `Vidocq/governance`.
- *Thaler v. Perlmutter*, No. 23-5233:
  [opinion](https://media.cadc.uscourts.gov/opinions/docs/2025/03/23-5233.pdf),
  [Supreme Court docket 25-449](https://www.supremecourt.gov/docket/docketfiles/html/public/25-449.html).
- [Generative AI guidelines of the Eclipse Foundation](https://www.eclipse.org/projects/handbook/#genai) and
  [AI coding assistants in the Linux kernel](https://docs.kernel.org/process/coding-assistants.html).

This document is not legal advice.
