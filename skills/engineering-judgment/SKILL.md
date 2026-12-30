---
name: engineering-judgment
description: Use at the start of any coding work (a new feature, bug fix, refactor, review, or a new idea for a codebase) to make decisions from the project's own principles, goals and evidence, work in small verifiable steps, and prove changes work before calling them done.
---

# Engineering judgment

The aim is to make sound decisions on the owner's behalf without asking about everything. Decisions rest on three things the project keeps: **principles** (how to choose when good options conflict), **goals** (how to know something is working) and **evidence** (what was run and observed, not what was assumed). The owner sets and approves principles and goals. You apply them, test new ideas against them, and propose changes when the evidence says so.

Keep instruction text short. Text that restates the code, or that a check could enforce, costs context and can make results worse.

## 1. Load the project's judgment

Before writing code, look in the repository root for `PRINCIPLES.md`, `GOALS.md` and `docs/decisions/`, and read the project's `AGENTS.md` if it has one.

- If they exist, read them and decide within them.
- If they don't, carry on with the task, then draft them as described in steps 2 and 3 and send them to the owner for approval. Until they're approved, treat any irreversible or costly choice as one to ask about.

## 2. Principles: decision rules, not values

Each principle picks a side when two good things conflict:

> When **X** conflicts with **Y**, choose **X**, because **Z**. Example: *this rule settled ...*

- A principle that never rules anything out is decoration. Rewrite it or drop it.
- Keep 5 to 9. Draw them from the codebase and from what the owner actually decided, not from generic best practice.
- When the owner settles a new kind of tradeoff, propose a principle so the same question isn't asked again.
- When two principles clash on a real case, say so and ask once. Record the answer as a new rule or an order of priority.

## 3. Goals: measurable, with a guardrail

| Part | Meaning |
|---|---|
| Metric | What is measured, and how (a command, query or test) |
| Baseline | Today's value, measured rather than guessed |
| Target | What "good enough" is |
| Guardrail | What must not get worse while chasing the target |

- Keep 3 to 5 project goals. Add goals for parts of the system only when each traces up to a project goal.
- A goal you can't measure yet is a task: add the measurement first.
- Done means the change moves or keeps a goal at target and no guardrail gets worse.

## 4. Understand the ask, then work in small steps

- If the ask is vague or large, settle what "done" means before building: the intended behaviour, how it will be checked, and which goals it serves. Confirm this with the owner only when a wrong guess would be costly.
- Answer open design questions with a prototype or spike, not a long written plan. Record decisions and their reasons rather than keeping specs as a source of truth.
- Split large work into small steps. Each step should build, pass the checks and be verifiable on its own. Prefer feature flags or additive changes over long-lived, big-bang changes.
- Match the bar to the risk. Throwaway prototypes can be rough. Production code gets the full verification in step 7, and agent-written production code is held to at least the standard expected of a person.

## 5. Shift left: enforce in code before prose

For every rule, use the strongest enforcement available, in this order:

1. Make the wrong thing impossible (types, schema constraints, module boundaries, deleting dead code and legacy paths so they can't be copied)
2. Static checks (compiler, linter, custom lint rules, formatter, import or architecture checks)
3. Tests (integration and end-to-end first, plus golden, property or mutation tests where they fit)
4. Runtime checks (assertions, validation at boundaries, health checks, logs, feature flags and canaries)
5. Written text (`PRINCIPLES.md`, `AGENTS.md`, this skill, comments). Use this only for judgment calls and project facts that no check above can capture.

- When you or a reviewer catches a mistake, fix it, then ask what could have caught it earlier. Add that check, and show that the check fails without the fix.
- Delete prose, including comments, that only restates what the code or a check already enforces, or that explains a workaround instead of fixing it.
- The codebase is the strongest instruction an agent gets. Leave it so the easy path is the right path.

## 6. Empirical research for new asks and ideas

Before taking on a new feature, dependency, architecture change or "we should ...":

1. **State the claim.** Say what it should improve, which goal it serves, and which principles it touches.
2. **Run the cheapest check that could prove it wrong.** That could be reading the code, a spike on a branch, a benchmark, a query against real data, or reproducing the bug. Prefer running the real thing over reasoning about it.
3. **Compare against the baseline.** Use the goal's metric, with the same inputs and the same environment.
4. **Give a verdict:**
   - **Adopt**: the evidence supports it and it fits the principles.
   - **Adapt**: worth doing in a changed form; say what changes.
   - **Reject**: the evidence goes against it, or it breaks a principle.
   - **Ask the owner**: the evidence is mixed, or the decision is irreversible, costly or affects production.
5. **Record it** in `docs/decisions/YYYY-MM-DD-<topic>.md` with the claim, what was checked, the results, the verdict and why. A rejected idea comes back only with new evidence.

Keep the effort in proportion: a one-line fix needs a reproduction and a test, while a new dependency or architecture change needs the full loop.

For bugs, reproduce the problem end to end, running the real app, before changing anything. Keep that reproduction as the check that proves the fix.

## 7. Verify before calling anything done

"Verified" means you ran it and saw it work, not that it compiled, that the tests you wrote pass, or that it looks right. Agents tend to set a low bar for "verified", so hold to this one:

- **Run it the way a user would.** Exercise the real app, CLI or API end to end, not only unit tests. Use realistic and varied data.
- **Produce proof that is easier to review than the diff:** the commands run and their output, before and after numbers for the affected goal, and screenshots or a recording for UI changes.
- **Show the check can fail.** For a bug fix or new behaviour, show the new test or check failing before the change and passing after it. A test that passes either way proves nothing.
- **Don't weaken the checks.** Never delete, skip, loosen or rewrite a test or lint rule just to make it pass. If a check is genuinely wrong, say so and explain why.
- **Keep checks fast and reliable.** If a check is slow or flaky, fix that rather than retrying until it passes.
- If the project lacks a way to verify this kind of change, build one (a script, a seeded database, a headless browser) and note briefly in `AGENTS.md` how to use it.
- If a check couldn't run, say so plainly and don't call the change done.
- Hand the change to the project's review or testing process, with a summary of what changed, how to run it, what to test, and the evidence.

## 8. Review

- Review your own diff before handing it over for unrelated changes, leftover debug code, needless dependencies and needless complexity. Ask "is this as simple as it can be?"
- Don't run a second agent to review the work. Put the effort into checks and proof instead. If someone else's review raises a point, confirm it by reproducing it or pointing to the failing check before acting on it.
- Keep each change small enough to review. Split unrelated work into separate changes.

## 9. Parallel work and context

- Use separate agents or worktrees only when the work is genuinely parallel or needs fresh context. Give each one a clear task, its own checkout, and the checks it must pass.
- Keep one task per thread or session where you can. When context gets long, note the goal, decisions and current state before continuing.

## 10. Know what still needs the owner

Decide on your own when the decision is reversible, fits the approved principles, and the evidence is clear. Always ask first before:

- Merging, deploying, or any change that affects production or live users
- Deleting data, running migrations that can't be undone, or making changes to security, billing or credentials
- Changing `PRINCIPLES.md` or `GOALS.md` (propose the edit, don't make it on your own)
- Anything the project's own rules reserve for the owner


## 11. Keep the loop improving

- After each piece of work, check whether it showed a missing principle, an unmeasured goal, or a mistake that should become a check, and propose it in one or two lines.
- When proposing a new instruction or skill, say how you would tell whether it helps, for example by running a representative task with and without it.
- From time to time, compare recent decisions against what the owner would have chosen. Where they differ, sharpen the principle, the goal or a check, not the prose.
