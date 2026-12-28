# nonlissax

A compact [Codex skill](https://developers.openai.com/codex/skills/) for spending fewer model calls on routine work while keeping the checks that catch real regressions.

I adapted this skill from [Nonhuman by Quan Duong](https://github.com/nagisanzenin/nonhuman). Its most useful idea for my workflow was to reduce repeated model calls first. Find the relevant code, read it once, group independent edits, and stop when the work is verified.

## Why I made a separate version

Nonhuman was consistently economical in my own trials. On changes with several independent conditions, I kept running into a problem with the [original rules](https://github.com/nagisanzenin/nonhuman/blob/8c9cfa016ea55b14a47764c5d93b54db4dd362cf/rules/AGENTS.md). They cap new tests at one per task and tell the agent to leave passing code alone. A green test suite sometimes gave me too little evidence that the whole contract still held.

One example changed how I ask agents to test. I had an agent make a database query process records in batches. The implementation preserved both filters. Then I deliberately disabled one of them. **All 174 tests still passed.**

That led to the question at the heart of this version.

> Which test would fail if each required filter or guard vanished?

In a follow-up run, a fresh agent with this skill wrote a test that checked each filter alone, both together, and a conflicting pair that should return nothing. I removed each filter in a separate copy. The test failed on the corresponding assertion both times and passed on the intact implementation.

That's one example from my own work. The original can still be the cheaper choice. I'm willing to spend a little more when an extra check can show exactly what would break.

## What changes in practice

| Decision | How nonlissax handles it |
| --- | --- |
| How many tests to write | Look for gaps in existing coverage. Extend a shared setup with the smallest set of fast cases that closes them. One case can be enough. |
| When to revisit passing code | Reopen it for a concrete gap, a changed requirement or state, a failure, or an inconclusive result. Skip unrelated cleanup. |
| Where to explain behavior | Keep names precise and update affected project docs and specs. Check that documented commands work in a normal checkout. Reserve comments for requirements and subtle invariants. |
| What to report | For routine tasks, give the result, verification, and remaining risk in up to three lines. Expand when the user asks or a material issue needs explanation. |

The full behavior fits in [SKILL.md](SKILL.md). The skill adds no hooks, background processes, or runtime dependencies.

## Install

For your user account, run the following in a POSIX shell.

```sh
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/shlegeldavid/nonlissax.git "$HOME/.agents/skills/nonlissax"
```

For a single project, place [SKILL.md](SKILL.md) and [LICENSE](LICENSE) in `.agents/skills/nonlissax/` at the project root instead. Pick one location to avoid duplicate entries.

## Use

Try an explicit invocation in Codex.

```text
$nonlissax Refactor the query to stream records in batches. Preserve the existing filters and verify the behavior.
```

To make the skill the default for coding tasks in a project, add this line to its `AGENTS.md`.

```md
Use $nonlissax when writing or changing code. If its rules are already in context, apply them without rereading the file.
```

## Origin and license

This is an independent adaptation of [Nonhuman](https://github.com/nagisanzenin/nonhuman), based on [revision 8c9cfa0](https://github.com/nagisanzenin/nonhuman/tree/8c9cfa016ea55b14a47764c5d93b54db4dd362cf). Thanks to Quan Duong for the original rules and the focus on cost per correct result.

The [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE) applies to this adaptation. It carries additional restrictions in Section 2. Please keep the license and copyright notice with copies and derivative works.
