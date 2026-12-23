---
name: mutation-check
description: Prove that the tests would catch it if the decisions in a change were broken — invert each condition, delete each call, drop each wiring, run the tests, and restore — with a harness that cannot leave a mutation behind. Reports "N of M decisions go red", separately for the tests that existed before the change. Use before opening a PR on logic AI wrote, when the user asks "do these tests actually protect this?", "mutation test", "would the tests catch this", "are these tests real", or when coverage looks fine but you do not trust it.
---

<!-- From receptron/centaur (MIT, see LICENSE). The harness is changed here: <DELETE>, restore on interrupt, exit codes and logs. -->

# /mutation-check — break each decision, and watch a test go red

Coverage says a line ran. It does not say any test would notice if the line were wrong. A change
can be fully covered with every decision in it silently invertible: `??` turned into `||`, a guard
removed, a call wired to a no-op. This skill finds those, one decision at a time.

## 1. List the decisions

From the diff (`git diff <base>...HEAD`), write down every place the change DECIDES something:

- a condition (`if`, ternary, `&&` / `||` / `??`, a comparison and its boundary);
- a call whose absence would matter (a guard, a cleanup, a notification, an ordering);
- wiring: a dependency passed in, a route registered, a value forwarded.

For each, write the **mutation** as an exact replacement — the original text and what it becomes:
invert the condition, flip `<` to `<=`, delete the call, swap two calls whose order matters, pass
a no-op instead of the real function. One change per mutation. A mutation that changes two
things at once cannot tell you which one the test noticed.

## 2. The harness

These rules are what keep the result honest:

- **Copy every file you will mutate to a pristine copy before starting.**
- **Before each mutation, assert the file equals its pristine copy.** If something else edited the
  file meanwhile (another agent, a formatter, a watcher), you would otherwise be mutating on top of
  a change and measuring the wrong thing.
- **Assert the replacement matched exactly once.** A pattern that matched nothing "survives" every
  test and reads as a gap in the suite.
- **Restore from the pristine copy, never from git.** `git checkout` throws away uncommitted work
  that is not yours.
- **After each restore, assert the file equals its pristine copy again.**
- **Keep lists in arrays.** In zsh, an unquoted `$FILES` is NOT split into words, so a loop over a
  space-separated string runs once over the whole string. Use bash, or arrays in either shell.

A minimal version, in bash:

```bash
#!/usr/bin/env bash
set -euo pipefail
WORK=$(mktemp -d)
CURRENT=""
# Put the file back, unless something other than this script changed it while the tests ran.
restore() {
  [ -n "$CURRENT" ] || return 0
  if ! cmp -s "$CURRENT" "$WORK/mutated"; then
    echo "EDITED DURING THE RUN, not restored: $CURRENT (pristine copy: $pristine)" >&2
    CURRENT=""; return 1
  fi
  cp "$pristine" "$CURRENT"
  cmp -s "$CURRENT" "$pristine" || { echo "RESTORE FAILED: $CURRENT" >&2; return 1; }
  CURRENT=""
}
trap restore EXIT
trap 'exit 130' INT TERM

n=0
# Each line: file<TAB>original<TAB>replacement<TAB>test command. To delete the original, write
# <DELETE> as the replacement: read merges consecutive tabs, so an empty field shifts the rest.
# Read on fd 3 so the tests and the python step below cannot consume the list (works on bash 3.2).
while IFS=$'\t' read -r file original replacement testcmd <&3; do
  [ -n "$testcmd" ] || { echo "MISSING FIELD: $file $original"; exit 1; }
  [ "$replacement" != "<DELETE>" ] || replacement=""
  n=$((n + 1))
  pristine="$WORK/$(echo "$file" | tr / _)"
  [ -f "$pristine" ] || cp "$file" "$pristine"
  cmp -s "$file" "$pristine" || { echo "NOT PRISTINE before: $file"; exit 1; }

  ORIG="$original" REPL="$replacement" python3 - "$file" "$WORK/mutated" <<'PY'
import os, sys
path, out = sys.argv[1:]
text = open(path, encoding="utf-8", newline="").read()
orig, repl = os.environ["ORIG"], os.environ["REPL"]
if text.count(orig) != 1:
    sys.exit(f"pattern matched {text.count(orig)} times in {path}: {orig!r}")
open(out, "w", encoding="utf-8", newline="").write(text.replace(orig, repl))
PY
  CURRENT="$file"
  cp "$WORK/mutated" "$file"

  code=0
  bash -c "$testcmd" >"$WORK/$n.log" 2>&1 || code=$?
  case $code in
    0) verdict=SURVIVED ;;
    124 | 126 | 127) verdict="NOT-RUN($code)" ;; # timed out, not executable, not found
    *) verdict="red($code)" ;;
  esac
  restore
  printf '%s\t%s\t%s\t%s\n' "$verdict" "$file" "$original" "$WORK/$n.log"
done 3< mutations.tsv
```

Run each test command once unmutated first: it must be green, or every row is red for free. Then read
the log of each `red` row and confirm that a test failed on the broken decision, not on the environment.

Use the test command that would really run in CI for that area, not one hand-picked test: a
mutation caught only by a test you did not run is still caught.

## 3. Two denominators

Run the sweep twice when the change added tests:

1. **With every test** — what the PR as a whole protects.
2. **With only the tests that existed before the change** (exclude the files the PR added or
   changed from the test command). This is the number that says how much the change relied on its
   own new tests. A sweep counted only with your new tests always looks perfect.

Report both as "N of M decisions go red", with the command that produced them.

## 4. What a survivor means

Each SURVIVED row is one of:

- **A missing test.** Write the test, confirm it is red under that mutation, and green restored.
- **An equivalent mutation**: the change truly does not alter behaviour (a redundant guard, an
  order that does not matter). Say why in one line, and consider deleting the code it points at.
- **A test that is wrong**: it passes for a reason other than the behaviour. Fix the test.

Never leave a survivor unexplained.

## Pitfalls

- A **timeout under load** is not "red". If the machine is busy, re-run a red verdict that looks
  like a timeout alone, with a longer timeout, before counting it.
- **Watch mode** (`vitest`, `jest --watch`) will react to every mutation. Stop it first, and run
  the tests in single-run mode.
- **Type errors are red too**, if CI runs the type checker: include it in the test command for
  mutations that change types or signatures, or a mutation the compiler would reject looks like a
  survivor.
