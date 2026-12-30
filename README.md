# nonlissax

A compact [Codex skill](https://developers.openai.com/codex/skills/) for spending fewer model calls on routine work while keeping the checks that catch real regressions.

I adapted this skill from [Nonhuman by Quan Duong](https://github.com/nagisanzenin/nonhuman). Its most useful idea for my workflow was to reduce repeated model calls first. Find the relevant code, read it once, group independent edits, and stop when the work is verified.

## Why I made a separate version

I wanted Nonhuman's low call count and tests I could trust when several conditions mattered independently. The [original rules](https://github.com/nagisanzenin/nonhuman/blob/8c9cfa016ea55b14a47764c5d93b54db4dd362cf/rules/AGENTS.md) cap new tests at one per task and tell the agent to leave passing code alone. I replaced that limit with a question.

> Which test would fail if each required filter or guard vanished?

### Why I started with Nonhuman

I first asked GPT-6.3 Astra Medium to add a similarity search feature. Each agent got the same task. I supplied the skill rules directly for the last three runs. All four implementations passed 18 primary checks, and each agent's tests caught all four faults I deliberately introduced.

| Instructions | Model calls | Estimated credits | Extra checks passed |
| --- | ---: | ---: | ---: |
| My usual instructions | 28 | 27.41 | 6/6 |
| [Ponytail Full](https://github.com/DietrichGebert/ponytail/blob/c01848810e995f356b91dfcf5d1d24fa8c5dda67/skills/ponytail/SKILL.md) | 32 | 29.60 | 5/6 |
| Nonhuman | 14 | 14.12 | 5/6 |
| My first prototype | 29 | 29.18 | 5/6 |

Nonhuman matched Ponytail Full on these checks at less than half the estimated cost. My first prototype missed the same extra check and cost almost as much as Ponytail. I kept Nonhuman's approach to reducing calls.

### What the passing checks missed

Next I tried three tasks covering a summary, HTTP 404 responses, and batched database reads. Every implementation passed all 27 independent checks across the three tasks. Then I introduced three faults per task, one at a time, and ran the tests each agent had written or changed.

| Instructions | Total model calls | Estimated credits | Faults caught by agent tests |
| --- | ---: | ---: | ---: |
| My usual instructions | 51 | 34.13 | 9/9 |
| Nonhuman | 28 | 20.96 | 7/9 |
| My second prototype | 43 | 27.83 | 9/9 |

Nonhuman's tests missed a state change in the 404 scenario and a missing query filter. The second prototype caught both, but it took 15 more calls across the three tasks.

### How the filter rule changed the result

On the database task, a leaner prototype preserved both filters. When I deliberately disabled one, **all 174 project tests still passed**. That's when I added the question above.

I repeated just that task in a fresh session. The agent loaded the current rules under their earlier name, `nonhuman-local`, without being told which fault I'd introduce.

| Database task only | Model calls | Estimated credits | Faults caught by agent tests |
| --- | ---: | ---: | ---: |
| Nonhuman (earlier run) | 10 | 5.84 | 2/3 |
| Leaner prototype before the filter rule | 9 | 6.35 | 2/3 |
| nonlissax | 11 | 7.91 | 3/3 |

The agent used one test to check each filter alone, both together, and a conflicting pair that should return nothing. I also removed each filter in a separate copy. The corresponding assertion failed both times. That's the trade-off I wanted. On this task, one extra call over Nonhuman bought a test that could catch a missing filter.

These are single runs per task and configuration on one project. Only the first prototype ran alongside Ponytail. The final run used automatic skill loading, so I can't isolate the effect of one sentence. I estimated credits from token counts at 200 per million fresh input tokens, 10 per million cached input tokens, and 1,000 per million output tokens.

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
