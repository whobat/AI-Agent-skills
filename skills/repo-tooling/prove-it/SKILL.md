---
name: prove-it
description: Verifies work before it is reported as done. Picks the smallest real check that could prove the claim wrong (a test that fails without the change and passes with it, a build, a repro, a screenshot that is actually looked at), runs it after the last edit, shows the evidence, and states exactly what was checked and what was not. Use before committing, opening a PR, or saying "done", "fixed", "works", "passing", "ready" or "ship it", and when the user asks "is it done?" or "did you actually test it?". Knowledge-only, no scripts.
license: MIT
metadata:
  version: "0.2.0"
---

# Prove It

A claim without a check is a guess. Before you say done, run the check.
Most bad "done" messages share one shape: the work probably is fine, and
nobody can tell from the message whether it was ever tried. This skill is
the habit that fixes that. It takes two minutes and it is the whole
difference between "trust me" and "here is the evidence".

## What you (the agent) do

1. **Name the claim.** One sentence: what exactly is supposed to work now.
   "The login fix is in" is not a claim. "A user with a wrong password now
   sees the error message instead of a blank page" is.
2. **Pick the smallest check that could prove it wrong.** A test that fails
   without the change and passes with it, a build, running the thing
   itself, a screenshot for anything visual. Reading the code again is
   not a check.
3. **Run it for real, after the last edit.** Show the output, or a short
   summary that says where the full output lives. Never report a result
   you did not see, and never reuse a result from before the last change.
4. **State the scope plainly.** "Checked X on Y" is honest. "The app
   works" from one passing test is not. If you used a formal check, say
   whether it was exhaustive, bounded or sampled, and on what model.
5. **Say what is unverified.** If a check cannot run here, name it, say
   why, and say what would settle it. An honest "not checked" beats a
   confident guess.

Match the check to the claim, smallest first:

| Claim | Smallest real check |
|---|---|
| A bug is fixed | Reproduce the bug on the old code, then show it gone on the new code |
| Code changed | The failing-then-passing test, or the existing suite for that area |
| A build or config change | Run the build or the command the config controls |
| Something visual | A screenshot, actually looked at, not just taken |
| A refactor changed nothing | The same tests, same results, before and after |
| Words only (docs, copy) | Say so. The check is names, links and commands spelled right |
| Data or migration | Row counts or a spot check against the source, before and after |

If the smallest check is expensive (a full end-to-end suite), run the
cheap one now and name the expensive one as unverified, with the command
that would run it.

End with one plain sentence: what was checked, on what, and what was
not checked. Like: "Ran the 42 unit tests on this commit, all pass; the
export flow is not checked."

## Gotchas

**Old green.** Reporting CI or test results from before the last change →
the result describes code that no longer exists, so it proves nothing
about the current state → re-run the check after the final edit, every
time, even when the edit looks trivial.

**The test that cannot fail.** A new test that also passes on the broken
code → it passes for an unrelated reason (wrong fixture, mocked-away
dependency, assertion that never runs) and certifies nothing → watch it
fail on the old code first, or say plainly that you did not.

**Screenshot taken, not looked at.** The file existing is treated as
visual evidence → nobody actually saw the layout, so the check never
happened → open the image and describe what is in it, or mark the visual
check unverified.

**Happy path only.** Checking the case that already worked → the broken
case stays broken and ships → include the originally failing case in the
check, plus one neighbouring edge case.

**Scope creep in words.** One route checked, "the API works" claimed →
the sentence is bigger than the evidence and readers trust the sentence
→ make the claim exactly as large as the check, and list what was not
covered.

**Effort as evidence.** "I spent an hour on it" offered as proof →
time spent says nothing about correctness → report outputs, not effort.

**Environment-specific gotchas (local).** At the start of a run, read `gotchas.local.md`
in this skill's folder if it exists — it holds traps learned in *this* environment (real
server/DB names, local quirks). When you discover a new environment-specific pitfall,
**append it there**, not to this file. `gotchas.local.md` is gitignored and is preserved
across skill updates, so the skill gets more useful every time it's used here.

## Verification

This skill *is* a verification habit; applied to itself it means:

1. **Before changes** — establish the baseline the claim will be measured
   against: reproduce the bug on the current code, or run the relevant
   tests and note the starting result. Never propose "fixed" without a
   before-check that shows the broken state.
2. **Output** — after the last edit, re-run the smallest check that could
   prove the claim wrong and show its actual output. State the scope
   (what the check covered, on what), and name anything unverified with
   the command that would settle it. **Fail loud**: if the check fails
   or cannot run, say so in the report — never report "done" unverified.

## Errors

- **No check can run in this environment** → do not fall back to "should
  work". Say which check is blocked, why (missing runtime, no browser,
  no credentials), and the exact command that would settle it elsewhere.
- **The check fails** → report the failure output as-is, do not soften
  it into "mostly works". Offer the next debugging step instead.
- **There is no test runner or repro at all** → say that no automated
  check exists, do the smallest manual run-through instead, and describe
  exactly what you did so the reader can repeat it.

---

Vendored from the [100x Engineer Skill](https://github.com/DeadInternetStudios/100x-engineer-skill) suite (MIT, upstream version 0.2.0, standalone `prove-it` skill). This skill works on its own; no other files needed.
