---
name: blast-radius
description: Find what a change can break outside its diff, before it ships — name the one fact the change is safe because of, follow it past where a symbol search stops (serialized data, config and flags, where a throw is caught, timing, the library's own code), and prove that fact with a run against the real code instead of arguing it. Reports risks with file:line, what was checked and cleared, and the cheapest check to run before merging; it does not fix. Use when the user asks "what could this break", "blast radius of X", "is this safe to merge", when a small diff touches something many callers pass through, or before trusting a change you did not write.
argument-hint: "[PR number, branch, or commit range — default: the current branch against its base]"
---

# /blast-radius — what does this change break somewhere else?

Listing the callers takes one grep, and it is not the job. The job is the breakage a grep does not
show: the JSON another service parses, the column a report reads, the flag that turns the path on
in production, the `catch` three frames up that decides whether a new throw is loud or silent.

A write-up of risks reads as convincing whether or not it is true. So the result here is not the
write-up — it is the one or two facts the change's safety rests on, each proved by a run.

## The evidence ladder

Grade every fact the verdict depends on, and say where it stopped:

1. **Asserted** — you said so. Worth nothing alone.
2. **Located** — a real `file:line`, in this repo or in the dependency's source at the pinned
   version (read `node_modules/<pkg>` or the lockfile's version, not the latest docs).
3. **Walked** — you followed the failure path step by step and showed it cannot be reached, naming
   the caller that would have to supply the input.
4. **Run** — a script or test that calls the real code and fails loudly if the fact is false.
5. **Reproduced** — seen in the running app.

Get the facts the verdict rests on to **4** whenever that is cheap; it usually is — one small
script importing the same module the app ships and calling the function in question.

## Steps

1. **Read the change.** `gh pr diff <n>` or `git diff <base>...HEAD`, and the commit messages. List
   what it adds, changes and deletes, then write in one line what it now does *differently* —
   including what the diff does not spell out (a default that moved, an order that changed, an error
   that is now thrown or no longer thrown).
2. **Name the fact it is safe because of.** Most changes that look risky are safe because of one
   fact ("this only ever sees already-validated IDs", "nothing reads this field after the write").
   Find it and state it. If it holds, most of the worries fall at once — spend the effort here, not
   on a long list of maybes. If there are two, name both; more than that means the change is doing
   too much to judge in one piece.
3. **Follow it past where grep stops.** For each changed symbol, check what a symbol search misses:
   - **Data that outlives the process** — wire formats, stored JSON, DB columns, cache keys, file
     layouts, anything another program or an older version reads back.
   - **Configuration** — feature flags, env vars, build-time defines, per-platform branches.
   - **Where errors land** — for each throw or rejection that is new or removed, find the `catch`
     that receives it. Where it is caught decides the blast radius, not where it is thrown.
   - **Timing** — order of async work, teardown and unmount, retries, a handler now running twice.
   - **The dependency itself** — its source at the pinned version, and any local patch.
   - **Who can now reach what** — when the repository has `.gatecrasher/` and Node ≥ 24,
     `npx -y gatecrasher@0.1 cells --base origin/<base> --json --fail-on-uncovered`, `<base>` being
     the branch the change merges into (a PR's `baseRefName`), lists the
     entry points the change touches and every role's cell for them; a shared auth helper reaches
     every entry that imports it, which `cells` does not follow — add those by hand. Details and
     exit codes: https://github.com/receptron/centaur/blob/main/docs/gatecrasher.md
   - **Other call sites deciding the same rule** — classify each as the same behaviour, a copy that
     must change too, or deliberately different (`rules/debugging.md` → *バグ調査のルール*).
4. **Weigh each risk honestly.** Give each one how it breaks, the `file:line`, how likely and how
   bad. A search that finds nothing is an answer — say what was searched. Never invent a caller or
   an API to make a risk sound real.
5. **Prove the fact from step 2.** Write the script or test, run it, and keep the command and its
   output. If it cannot be run, say why and leave the fact marked **unproven**.
6. **When the radius includes something every request passes through** (a route entry, a
   middleware, a handler signature, a shared function with many call sites), a green suite is not
   enough: start the app and drive the real path, the happy path and the rejection. Name what could not be
   exercised locally and why.

## Report

- **What it changes** — one or two lines, including the part that is not obvious from the diff.
- **What it is safe because of** — the fact, its rung on the ladder, and the proof (command and
  output), or **unproven** with the reason.
- **Risks** — each with how it breaks, `file:line`, likelihood and cost, and how to check it.
- **Cleared** — what was checked and why it is fine, so nobody re-checks it.
- **Before merging** — the cheapest test or repro that would catch the real failure. When it is a
  script worth keeping, propose it as a regression test in the PR.

Do not fix anything here. If a risk is real, the fix is a separate change with its own proof.
