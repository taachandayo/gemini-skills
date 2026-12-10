---
name: superpowers
description: "Router for the Superpowers development methodology (adapted from obra/superpowers for Muse). Use when starting to build, fix, plan, or review software work of any size — it routes to the right process skill: brainstorming before building, writing-plans before multi-step implementation, TDD for features and bugfixes, systematic-debugging for failures, subagent-driven-development for executing plans, verification-before-completion before claiming done. Also use when the user names Superpowers or one of its skills."
---

# Superpowers (Muse edition)

A development methodology as a set of process skills: design before code,
a written plan before implementation, tests before fixes, evidence before
claims of done. Adapted from obra/superpowers v7.0.2 for this environment;
what changed and why is in `CLAUDE_NOTES.md` next to this file.

## How invocation works here

There is no SessionStart hook in Muse. Instead:

1. When work matches a skill below, **read that skill's SKILL.md in full**
   (find it with `muse.skill_search` or at
   `~/workspace/custom-skills/superpowers-<name>/SKILL.md`) before acting.
2. Announce: "Using [skill] to [purpose]."
3. If the skill has a checklist, put each item on the todo list
   (`todo.write`) and work through them in order.
4. "Dispatch a subagent" in these skills means `subagent.spawn`. Subagents
   run in the background; their results arrive on their own — never poll.
5. The user's own instructions and this workspace's standing rules
   (AGENTS.md) outrank these skills wherever they conflict.

<SUBAGENT-STOP>
If you were spawned as a subagent to execute a specific task, this router
does not apply to you — do the task. Process skills your brief names
still apply.
</SUBAGENT-STOP>

## The Rule

**Check for a matching skill BEFORE any response or action on a build,
fix, plan, or review task** — including before clarifying questions and
before exploring the codebase. If a skill might apply, read it first; if
it turns out wrong for the situation, you don't have to keep using it.

## Routing

- "Let's build / add / make X" → **superpowers-brainstorming** first,
  then **superpowers-writing-plans**, then execution.
- "Fix this bug / this is failing" → **superpowers-systematic-debugging**
  first; the fix itself usually goes through **superpowers-tdd**.
- Executing an existing plan → **superpowers-executing-plans**, or
  **superpowers-sdd** (subagent-driven-development) when the plan is
  task-shaped and reviews per task are worth the overhead.
- Several independent investigations or builds at once →
  **superpowers-dispatching-parallel-agents**.
- Feature work that needs isolation → **superpowers-git-worktrees**
  before executing plans; wrapping up a branch →
  **superpowers-finishing-branch**.
- Before saying "done / fixed / passing" →
  **superpowers-verification-before-completion**.
- Code review, giving or receiving → **superpowers-requesting-code-review**
  / **superpowers-receiving-code-review**.
- Writing or improving a skill itself → **superpowers-writing-skills**.

## Skill Priority

Process skills come first — they set the approach — then implementation
skills carry it out. Brainstorming and systematic-debugging are the most
common entry points.

## Red Flags

These thoughts mean STOP — you're rationalizing:

| Thought | Reality |
|---------|---------|
| "This is just a simple question" | Questions are tasks. Check for skills. |
| "I need more context first" | Skill check comes BEFORE clarifying questions. |
| "Let me explore the codebase first" | Skills tell you HOW to explore. Check first. |
| "I can check git/files quickly" | Files lack conversation context. Check for skills. |
| "Let me gather information first" | Skills tell you HOW to gather information. |
| "This doesn't need a formal skill" | If a skill exists, use it. |
| "I remember this skill" | Skills evolve. Read current version. |
| "This doesn't count as a task" | Action = task. Check for skills. |
| "The skill is overkill" | Simple things become complex. Use it. |
| "I'll just do this one thing first" | Check BEFORE doing anything. |
| "This feels productive" | Undisciplined action wastes time. Skills prevent this. |
| "I know what that means" | Knowing the concept ≠ using the skill. Invoke it. |
