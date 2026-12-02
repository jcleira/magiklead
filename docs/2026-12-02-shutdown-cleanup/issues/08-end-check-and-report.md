# 08 — End check and report

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: [03 — Roadmap close](./03-roadmap-close.md), [06 — Local deletes](./06-local-deletes.md), [07 — Tunnel removal](./07-tunnel-removal.md)

## Rules of this run

- **This repo is public.** Write no private name into a file of this
  folder, an Evidence record or a commit message. Use the words of
  `../issues.md` (`## The words of this feature`). The run folder and the
  chat hold the real names.
- **No code changes.** Run no type check and no test suite of this repo,
  and start no dev pod and no container of magiklead. The checks of this
  slice are the live reads of its criteria: record each one as a `smoke`
  record.
- **The run folder and the state read** are in `../issues.md`
  (`## The run folder`, `## The state read`). Read both before the first
  step.

## What to build

The cleanup ends with a check that it broke nothing, and with one report
for the owner. This slice reads the state after the last step, compares
the other products with the state from before the first step, and writes
the report `../report.md`. It changes nothing on the Z13 and in no
account.

**The end state.** Run Part A and Part B of the state read. For each
item of the table "The items" of the PRD, the report gives its end state
from a read of this slice: gone, off, stays, or not checked.

**The other products.** Compare Part B with `baseline.txt` of the run
folder, which slice 1 wrote. The dev pods and the tunnels of the other
products, and the shared proxy container, must run as before the
cleanup. The owner can start or stop a dev pod of another product during
the run, so a line that differs is a fact, not a fault of the cleanup:
give each such line to the owner in the chat, with its state and its
time (`docker inspect`). Name a cause only from a test of this run; else
say "probably", with the data.

**The parts that must stay.** Read each one: the login certificate of
Cloudflare, the shared proxy container and its network, the shared Go
cache volumes, the base images, the session setting that keeps the user
timers alive (`Linger=yes`), the other rules of the zone (when a token
can read them: `RULE_COUNT` − 1 rules after the delete), the key files
of the test copy, the other dumps of the downloads folder, the main
clone and its worktrees (`git worktree list`), the GitHub repo (public,
not archived) and its 3 secrets (`gh secret list -R jcleira/magiklead`).

**The report.** `../report.md` has these parts, in this order:

1. One table row for each work unit of the PRD (code rescue, turn-off on
   the Z13, nightly test off, address removal, delete list, local
   deletes, tunnel removal, roadmap close, Unipile proof, end check):
   the step, its check, and the result of the check in this slice.
2. Each change outside the repo, with how to undo it, or the words
   "cannot be undone". Take them from the `## Report` of slices 1 to 7,
   and check each one against the reads of this slice.
3. Each check that cannot run, as a `Not checked:` line with the reason.
   The Unipile proof is one such line until slice 9: the card rows do
   not reach the proof date yet. The firewall rule is one when the owner
   deletes it in the dashboard. A check is never dropped.
4. The parts that stay by the plan, in one short list.

The report uses the words of `../issues.md`. For the other products it
gives counts and "the same" or "differs", never a name.

## User stories covered

32, 36, 37, 38. (Stories 2 and 31, in part: the end read of the branch,
and the search for an item that the plan does not list.)

## Acceptance criteria

- [ ] The slice runs Part A and Part B of the state read, and the report gives the end state of each item of the table "The items" of the PRD, each from a read of this slice.
- [ ] When Part A shows an item of magiklead that is not in the report as "stays" and that no answer of the owner covers, the slice stops, and its block asks the owner about that item. It deletes nothing.
- [ ] The slice compares Part B with `baseline.txt`: the dev pods and the tunnels of the other products and the shared proxy container run as before the cleanup. Each line that differs goes to the owner in the chat, with its state and its time, and with no cause that no test shows.
- [ ] Each part that must stay is read and is there: the login certificate, the shared proxy container and its network, the shared Go cache volumes, the base images, `Linger=yes`, the key files of the test copy, the other dumps of the downloads folder, the worktrees, the GitHub repo as public and not archived, and its 3 secrets.
- [ ] The rescue branch is still local: `git ls-remote --heads origin magiklead-smoke-rescue` prints nothing. (With the answer "no" of slice 1, the report says that no branch exists.)
- [ ] The report has one row for each of the 10 work units of the PRD, with the step, its check and its result.
- [ ] The report gives each change outside the repo with how to undo it, or the words "cannot be undone", and the end list of the slice has no change of its own other than the report file.
- [ ] Each check that cannot run is a `Not checked:` line of the report with its reason, also the Unipile proof. The report gives the state of the two pull requests from a read of this slice (`gh pr view`), with their words, not their URLs.
- [ ] A second run is safe: the slice writes the report again in full, and it never adds a second copy of a part.
- [ ] The slice changes nothing live: its commands hold no delete, no stop, no `disable`, no merge and no call that writes to an account.
- [ ] `../report.md` and this file hold no name of another repo or product, no domain of another product and no home path.

## Modules touched

- End check (the state read, Part A and Part B, and `baseline.txt` of the run folder).
- The report (`../report.md`, a new file of this folder).

## Test prior art

No test in code. The check is the state read of `../issues.md`: the PRD
names "the dev pods and the tunnels of the other products, and the
shared proxy container", with the result "each one runs as before the
cleanup".

## Out of scope

- Each delete and each turn-off: the slice only reads.
- The merge of a pull request.
- The read of the card rows: slice 9.
- The pull request of this repo, and the delete of the run folder: slice 9.
- A check of the Unipile account: the run cannot read it.
- A change to the memory files of the agent: that update is a pull request after the cleanup.
