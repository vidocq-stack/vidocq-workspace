# Lessons for coding agents

What went wrong at least once in this ecosystem, and how to avoid it. It is written for an agent that works alone,
whatever its model. `AGENTS.md` prevails, and a component's own `AGENTS.md` on that component. A lesson can go stale:
check that the file, the option or the test it names still exists.

**Read section 1 before every task, section 2 before the first line of code, section 6 before saying it is done.** The
others are for when you touch what they cover.

## 1. Before you design: find what exists

Most wasted work here was code that already existed, or that another branch was writing.

Answer these five questions in your plan, with the file or the command that gives the answer:

1. **Does the code already do it?** Search the whole monorepo, not only your component:
   `git grep -n "<element, annotation or interface name>" -- '*.java' '*.adoc'`.
   Example: Foy already reads every environment element of `web.xml`, fragments merged
   (`ApplicationSources.environment(loader)`); a second parser would have been a second set of bugs.
2. **Is someone writing it?** `git fetch`, then `git branch -r --sort=-committerdate | head -30`, the open pull
   requests, and `git worktree list`: a local worktree shows what is not pushed yet. Read the branch before you write
   yours. If you still doubt, ask the maintainer.
3. **Does a Jakarta or MicroProfile mechanism cover it?** Use it before inventing an SPI: a JNDI lookup serves every
   client, a private SPI serves one. Vauban Naming has `JndiBindings` for beans and `JndiNameProvider` for any object.
4. **Which component owns it?** A brick depends on APIs, its runtime extension assembles. Code that names two bricks
   goes in an extension of its own, so that each works without the other.
5. **Who else answers the same question?** Two providers for one name, one bean or one route make it ambiguous. Look
   for the existing ones, and say in the plan why yours never overlaps.

## 2. Before you code: test the assumption the design rests on

- Name the one assumption that would make the design fall, and test it with the smallest program or test that can
  fail. Example: a design let a build compatible extension read `web.xml` to add a bean. One compiled class showed
  that the extension does not see that file during the compilation, where the bean is needed. Ten minutes of test
  replaced a component that could not work.
- Read the specification for the behaviour you implement, and quote its section in the plan or the test. A memory of
  the specification is not a source.
- Write the plan in one page: the answers of section 1, the assumption and its result, the files, the tests, what is
  out of scope. Then code.
- **Stop and ask the maintainer** when the plan changes a public API, adds a dependency, adds reflection, weakens a
  default that protects the user, or departs from what the ticket says. Ask one question, with your recommendation.

## 3. Code

- **Fix the cause where it is.** When a brick needs reflection or a workaround because an upstream brick lacks
  something, fix the upstream brick first. A `REFLECTIVE_FALLBACKS` entry is for another CDI container or for a case
  that cannot be generated, and it says which.
- **Add a method, do not change a signature.** Snapshots are published apart: a changed return type gives a
  `NoSuchMethodError` to whoever has the other half.
- **`provides` in `module-info` is ignored on the class path**, where the TCK runners and Arquillian deploy. Add the
  `META-INF/services/<service>` file in the same commit, with a test that reads it. The symptom of a missing one is
  "nothing registered", with no error.
- **A build compatible extension runs at build only**: `docs/writing-a-build-compatible-extension.md`.
- **For a race, give the shared state one owner.** Do not catch what the other thread leaves behind. A loop of green
  runs proves nothing: write a test that forces the order.
- **A virtual thread blocked in `accept()` keeps the port** for a moment after `close()`: keep that thread and join it
  before saying the server is stopped.
- **An error message never quotes a configuration value, nor the message of a parser that read one.** Give the
  file, the line and the name of the setting.
- **New file: copy the licence header of a file next to it**, byte for byte (`etc/license-header.txt`). The build does
  not check it.
- **Inject by constructor** in resources and examples (Sonar S6813).

## 4. Tests

- **See the test fail first, for the right reason.** A test that was green from the start proves nothing.
- **`BUILD SUCCESS` is not a result: read `Tests run:`.** `-Dtest` takes commas (`A,B`), and with
  `-Dsurefire.failIfNoSpecifiedTests=false` a wrong name runs nothing and is green. Delete the old logs before the run.
  To add up a reactor, count only the summary lines, those without `Time elapsed`.
- **No wall-clock bound**: a CI runner can be ten times slower than your machine. Compare a growth, not a duration.
- **A TCK result is worth the jar it tested**: check with `dependency:list` on the runner that it resolves the version
  you just built. Compare the total, the failures and the skipped with the recorded baseline, not only the failures.
- **Test the packaged form too** when you touch packaging or resource lookup: the tests run from jars, an image from
  `jrt:`.
- **The Maven plugin's own builds** (`vidocq-runtime-maven-plugin/src/it`) run only under `-Pit`. A change of what
  the plugin writes needs them before the push.

## 5. Build, Git and forge

- **Never install into `~/.m2` from a branch**: every session reads it. Private repository:
  `-Dmaven.repo.local=<scratch>/m2 -Dmaven.repo.local.tail=$HOME/.m2/repository`. Read a TCK script before you run it,
  to see where it installs.
- **An online Maven run can replace your local SNAPSHOT by a published one, built from older code.** After a local
  install, use `-o` or `-nsu`. Never run Sonar and a TCK at the same time on the same private repository.
- **A local jar's `build-info` lies in a worktree**: it names the commit of the main checkout. Compare the classes.
- **Start from `origin/main`**, not from the local `main`: `git fetch`, then `BASE=origin/main` for `wt-add`.
- **After a rebase, look at what `main` brought.** A clean rebase can bring new callers of an API you removed: search
  them, and run their tests.
- **Re-sign with `git rebase -S origin/main`, never `--root`.** `git log --format='%h %G?' origin/main..` must
  show `G` everywhere.
- **Never a bare `git stash`** in a worktree: the stack is shared with every other one.
- **Every CI job "cancelled"** usually means a conflict with `main`: read `mergeable` on the pull request, and rebase.
- **A branch named `docs/…` that touches `docs/en` rebuilds the site.** Use another prefix for a study or a report.
- **BUG ids**: read `BUG.md` on the open branches too, before you take one.
- **Stop only the processes you started**, by their id. Never `pkill -f`: other sessions run `vidocq dev` too.

## 6. Before you say it is done

No other agent reviews your work before the maintainer. This list is the review: do it in a **new session**, with the
diff and the plan only, not with the conversation that wrote the code.

1. **Reread the whole diff** (`git diff origin/main...`) and look for a reason to refuse it: a case the test does not
   cover, an error path never run, a value printed, a name answered twice, documentation that is now false.
2. **Redo section 1 on the diff**: is one of these new classes already somewhere else?
3. **Run the tests of what depends on your change**, not only those of the component you changed.
4. **Build with `-Pquality,errorprone`** for Chappe and Foy; for Chappe, also `spotless:apply`. Then the local
   SonarQube analysis (`AGENTS.md`, "Code quality"). Read the gate **and** the list of issues, once the server has
   finished. A missing token is said in the pull request, not skipped in silence.
5. **Look for the rules that come back** in the lines you changed: `System.out` (S106), several calls that can throw
   in one `assertThrows` lambda (S5778), `Thread.sleep` in a test (S2925), a repeated literal (S1192), a method too
   complex (S3776), an unused `catch` parameter not named `_` (S7467), more than one `break` or `continue` in a loop
   (S135). A line you only move counts as new.
6. **What CI alone checks**: OpenGrep refuses `new ProcessBuilder(<not a literal>)` and `Class.forName(<not a
   literal>)`.
7. **Update the status** where the component keeps it (`AGENTS.md`, `PLAN.md`, `TCK.md`): the next session believes it.
8. **Report what you ran, with its numbers, and what you did not run.** "Should pass" is not a result.

A bug found on the way is fixed before the next milestone, or written in `BUG.md` if it is out of the scope; a possible
vulnerability goes to the maintainer in private, never in a public file.

## Adding a lesson

Add one when a mistake cost a CI round, a wrong claim or a rewrite, and when the code cannot say it. One bullet: the
rule first, then the symptom. Prefer a test or a CI check over a lesson: when one exists, delete the lesson. No
private data: no token, no host name, no quotation of a person.
