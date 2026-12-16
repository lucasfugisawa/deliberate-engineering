# Orchestration templates

The three contracts that carry a program, read from `SKILL.md` before you author one. Each skeleton **prescribes the fields, not the formatting**: the fields are the part that made real handoffs work, so keep them all; the headings, order, and prose are yours to adapt. Start flat and grow a structure only when a section actually overflows.

Two of these are per-dispatch (handoff, work report); the tracker is per-program and rewritten on every disposition. The orchestration session **generates** the mechanical fields from a live-state read at dispatch and hand-writes only the judgment fields (marked below); a worker fills the whole work report.

**The two per-dispatch contracts are carried by a human**: the handoff to a fresh worker session, the work report back to the orchestration session. When you deliver one into the conversation for the operator to copy, rather than writing it straight to a file in the tracker's repo, emit it as a single self-contained block fenced with **four** backticks, holding the contract and nothing else (no preamble, no commentary inside the fence), so it copies in one action and the three-backtick command and code fences inside it survive rather than closing the block early. Written to a file instead, it needs no wrapper. This is delivery, not internal structure: the headings and prose inside stay yours to adapt.

---

## 1. Handoff (outbound contract)

The orchestration session writes this; a fresh session executes from it holding nothing else. It must be resolvable on its own (the bar Rule 9 sets for shipped artifacts, reused here), and its binding premise must be frozen against a live-state read taken **at dispatch time**, not from the orchestration session's last-known snapshot (Rule 3, premise-freshness).

```markdown
# Handoff: <one-line unit title>

## Mandate & why        (author-filled: the judgment)
<what this unit is for, and why it is worth dispatching now>

## Premise freeze        (generated: a live read taken at dispatch)
- Repo / branch: <name> @ <SHA read now>
- Base / target: <PR #, base branch @ SHA, or "n/a">
- Any fact this work binds to: <value + where it was read>
- Read at: <timestamp>            # if the premise has since moved, re-issue before dispatch

## Operator overrides in force        (author-filled: the judgment)
<the lenses carrying an operator override that the decomposition already honored, and the operator's standing rules in force, both overrides of a shipped rule and rules the operator added themselves; with the operation applied to each. **Three answers, not two**: the list; "none" when there are none; and "unreadable" when the file could not be consulted, saying why and that every shipped rule was held in force. The worker inherits this calibration rather than rediscovering it, which matters most for the added rules: a fresh worker session may never read the override file itself. That is exactly why "none" must not stand in for unknown here, since the worker cannot check it and will act on it as fact.>

## Resource budget        (generated: from the tracker's recovery anchor)
<the program's real limits that bind this unit (a deadline, a time box, a token or cost ceiling) and its pace: finish quickly, or use what the work needs. When the operator stated none, write "No limit stated: use what the work needs", so the worker reads the default as a decision rather than a gap. If the unit cannot be done well inside the limit, the worker reports that instead of quietly doing less.>

## Scope: exact change
<the specific change to make, concretely: files, behavior, boundary>

## DO NOT / out of scope  (author-filled: the judgment)
- <what to leave untouched; adjacent work that is explicitly not this unit>
- <no outward or irreversible action; that returns to the operator (Rule 1)>

## Gates to run
<the exact build/test/lint/type commands that must pass, copy-pasteable>

## Verification steps
<how to confirm the change is correct at the source, not just that a tool exited 0>

## Required WORK REPORT format
<point at section 2 below, or inline the fields you require back>
```

---

## 2. Work report (inbound contract)

The worker writes this and returns it; then it is done. The orchestration session verifies it at source before trusting any line of it.

```markdown
# Work report: <unit title>

## New state
- Repo / branch: <name> @ <new SHA>
- PR / commits: <links or SHAs the orchestration session can fetch>

## What changed
<what was actually done, concretely>

## Gate & test evidence
<the commands run and their real output: not "tests pass" but the pass line>

## Decisions & judgment calls
<anything decided that the handoff left open, and why>

## Not done per dispatch
<anything in scope that was deliberately not done, and why: explicit, never silent>

## Problems with the task or environment
<anything that got in the way and was not the work itself: a file or access the handoff assumed and that was missing, a credential that did not work, a tool that failed or returned nothing without an error, a handoff instruction that contradicted the repository. For each, what you saw and what you did about it (worked around, stopped, guessed). Write "None" only when nothing got in the way; these reports are how a broken handoff or environment reaches the orchestration session before the next unit runs into it.>
```

---

## 3. Program tracker (+ recovery anchor)

One per program, the single source of truth `deliberate-engineering-state` delegates to. Rewritten on every disposition, with a read-back after the write (Rule 6). The recovery anchor at the top is what lets any fresh session re-instantiate the orchestration role, so keep it always-current.

```markdown
# Program: <name>

## Recovery anchor        (always-current: read this first on resume)
- Goal / definition of done: <one or two lines>
- Where things stand: <the one-paragraph state of the whole program>
- Next action: <the single next thing the orchestration session would do>
- Resource budget: <the operator's real limits and pace, or "none stated: use what the work needs">
- Key locations: <tracker, handoffs/, reports/, the work repo(s) + branches>

## Operator queue          (top: what needs a human now)
- [ ] <dispatch to approve / outward action to trigger / decision to make>

## Streams                 (per-unit status rows)
| Unit | Shape (inline/session/subagent) | State (queued/in-flight/verifying/done) | Disposition | Evidence |
|------|--------------------------------|------------------------------------------|-------------|----------|
| <unit> | <shape> | <state> | <accept/reject/FUP/-> | <link to report/commit> |

## Done log                (bottom: chronological, append-only)
- <date> <unit>: <disposition>, <one-line why + commit ref>
```

The tracker self-audits on each disposition: before committing, re-read it and reconcile any stale row, date, or recovery-anchor line rather than letting drift accumulate silently. Scrub or gitignore any credential a handoff may have pulled in before committing, especially once the repo is synced.
