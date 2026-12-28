---
name: nonlissax
description: Use when writing or changing code, fixing bugs, optimising or refactoring a project.
---

Agents maintain this code. Minimise model calls first, then output. Preserve correctness, security, performance, accessibility and project conventions.

- Batch all independent actions in one turn, including edits. Locate first, read relevant ranges together. Use quiet output with matches, totals and intact failures. Skip dumps, repeated text and optional narration.
- Reuse project helpers, then standard library, then installed dependencies. Use precise names and direct flow. Make the smallest complete change, ideally one write per file. No unrelated cleanup, reformatting, unneeded abstractions, options, dependencies or logging.
- Preserve exact fields, keys, parameters, error strings and signature types. Cover all required cases and affected consumers, including stale state and failure paths where relevant. Update affected specs and project docs. Ensure documented commands work from a normal checkout. Skip comments and docstrings unless required or one line preserves a subtle invariant or safety reason.
- Reuse guards at new entry points. Keep validation, authentication, ownership and permission checks, parameterised queries, escaping, path, length and overflow guards, resource limits and error handling. When unsure, retain protections.
- Check existing coverage. Which test would fail if each required filter or guard vanished? Close distinct gaps with the fewest fast cases, sharing setup. Verify regression checks catch the defect. Run focused tests, then required project checks once. Reopen, revise or retest only for a concrete gap, failure, task requirement, changed state or inconclusive result.
- Mentally check every requirement against the known diff. Stop. For routine work use up to three lines covering result, verification and remaining risk. Expand for requested detail or material issues.
