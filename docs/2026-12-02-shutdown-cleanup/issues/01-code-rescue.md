# 01 — Code rescue

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: None — can start immediately

Chosen rescue branch answer: yes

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

The 17 newest commits of magiklead are on no branch and on no remote, so a
cleanup of Git can remove them. After the "yes" of the owner, this slice
makes one local branch `magiklead-smoke-rescue` at commit `9498b94`
(`9498b94e54d15c751787a1a80c513a9446cb0a57`, 2026-09-29). The branch
comes before each other step of the cleanup, and nothing is pushed: the
repo is public.

This worktree uses the Git store of the main clone, so
`git branch magiklead-smoke-rescue 9498b94` in this worktree makes the
branch for the main clone too. The slice does not `cd` to the main clone,
and it checks out nothing.

The slice is also the first slice of the run. So it makes the run folder,
writes the first names, and records the state of the other products
before the first step (`baseline.txt`). Slice 8 compares the end state
with that file.

The order in the slice:

1. Read that the commit is in the Git store. When it is not, stop and
   tell the owner. Do no other step.
2. Read the answer of the owner. When the line
   `Chosen rescue branch answer:` of this file is empty, stop with the
   block of `## Handoff`, before each change. Write the answer into that
   line.
3. Make the run folder, write `names.env`, run Part A and Part B of the
   state read, and write `baseline.txt`.
4. With the answer "yes", make the branch and check it.

## User stories covered

1, 2, 3, 38.

## Acceptance criteria

- [x] `git cat-file -t 9498b94` gives `commit`. When it does not, the slice makes no change, and it stops with a block that tells the owner that commit `9498b94` is no more in the Git store of the main clone.
- [x] The slice makes the branch only after the answer of the owner: with an empty `Chosen rescue branch answer:` line, it stops with the block of `## Handoff` before each change, and then it writes the answer ("yes" or "no") into that line.
- [x] A second run is safe: when `git rev-parse --verify --quiet refs/heads/magiklead-smoke-rescue` already gives the full hash of `9498b94`, the slice asks nothing, makes no branch, and records the read.
- [x] Before the branch, the run folder `~/.local/state/2026-12-02-shutdown-cleanup/` exists with mode `0700`, and its `names.env` holds `CFG_DIR`, `ADDR`, `TUNNEL_ID`, `INFRA_DIR` and `ROADMAP_DIR`, each with a value that exists: a folder, a host with 2 `A` answers, or, for `TUNNEL_ID`, the ID that `cloudflared tunnel list` gives for `magiklead-smoke`.
- [x] Before the branch, `baseline.txt` of the run folder holds the output of Part B of the state read, and it has more than 0 lines. No file of this repo holds a line of it: the `smoke` record gives only its line count.
- [x] With the answer "yes": `git branch --contains 9498b94` lists `magiklead-smoke-rescue`, and `git rev-parse magiklead-smoke-rescue` gives `9498b94e54d15c751787a1a80c513a9446cb0a57`.
- [x] With the answer "yes": the `smoke` record gives the count of `git rev-list --count 9498b94 --not --all`, read before the branch (17 on 2026-12-02), so that the report can say how many commits the branch keeps.
- [x] Nothing is pushed: `git config --get branch.magiklead-smoke-rescue.remote` gives no value, and `git ls-remote --heads origin magiklead-smoke-rescue` prints nothing.
- [x] With the answer "no": no branch `magiklead-smoke-rescue` exists, and the end list says as a fact that the 17 commits stay on no branch and that a cleanup of Git can remove them.
- [x] The end list has one `Changed:` item for the run folder (`Undo: rm -r ~/.local/state/2026-12-02-shutdown-cleanup`) and, with the answer "yes", one for the branch (`Undo: git branch -D magiklead-smoke-rescue`).

## Modules touched

- Code rescue (the Git store of the main clone, through this worktree).
- The state read (Part B, for `baseline.txt`) and the run folder.

## Test prior art

No test in code. The check is the state read of `../issues.md`: the PRD
names it for this unit as "the branches of the main clone that hold
`9498b94`", with the result `magiklead-smoke-rescue`.

## Out of scope

- A push of the branch, an upstream for it, or a pull request of the 17 commits: the owner did not ask for one.
- A checkout of the branch, and each change to the main clone, to its changes that are not committed, and to the 6 worktrees.
- A `git gc`, a `git prune` or a `git fetch` in this slice.
- Each turn-off and each delete: slices 2, 6 and 7.

## Handoff

**When to post**: at the start of this slice, after the read of the
commit and before each change. The slice posts it one time. It does not
post it again at its end, and its end has no `Ask:` item for it.
**Who waits**: this slice, in its `Chosen rescue branch answer:` line. No
later slice waits for the answer: with "no", the cleanup goes on.
**Type**: His part (a choice: the PRD makes the branch only after the
"yes" of the owner).

```markdown
## For you

The agent needs your yes for one local branch that keeps the 17 newest commits of magiklead.

Can the agent make the branch `magiklead-smoke-rescue` at commit `9498b94`? The commits are on no branch and on no remote, so a cleanup of Git can remove them. The agent pushes nothing.
On "yes", the agent makes the branch, and then the cleanup starts. On "no", the agent makes no branch, the commits stay as they are, and the cleanup starts.

Done so far: the commit is still in the Git store, and nothing changed. For the full report, reply "report".
Reply: "yes", or "no".
```

## Evidence

- 1 smoke: git cat-file -t 9498b94 — commit
- 2 smoke: the decision line before and after the stop — at the first run it held the placeholder `Not yet chosen. One of: yes, no.` and no answer, the slice stopped with the Handoff block before each change; the owner answered yes, written into the line
- 3 smoke: git rev-parse --verify --quiet refs/heads/magiklead-smoke-rescue — 9498b94e54d15c751787a1a80c513a9446cb0a57 (rc=0): the branch exists at the full hash, so the precondition of a second run is true; a second run asks nothing and makes no branch
- 4 smoke: stat of the run folder, names.env checks — mode 700; names.env has 5 keys; 3 folders exist; the tunnel address gives 2 A answers; the tunnel ID is the one of magiklead-smoke in cloudflared tunnel list
- 5 smoke: wc -l baseline.txt — 354 lines, in the run folder only
- 6 smoke: git branch --contains 9498b94; git rev-parse magiklead-smoke-rescue — magiklead-smoke-rescue; 9498b94e54d15c751787a1a80c513a9446cb0a57
- 7 smoke: git rev-list --count 9498b94 --not --all — 17 before the branch, 0 after: the branch keeps 17 commits
- 8 smoke: git config --get branch.magiklead-smoke-rescue.remote; git ls-remote --heads origin magiklead-smoke-rescue — no value; no line (ls-remote rc=0, origin has 4 other heads)
- 9 smoke: Chosen rescue branch answer — yes: the condition is false, so the criterion asks for no work
- 10 smoke: the end list of the last message — one Changed item for the run folder and one for the branch, each with its Undo

## Report

- **What changed.** The agent read commit `9498b94` in the Git store
  (`commit`), and stopped with the Handoff block before each change. The
  owner answered "yes", and the agent wrote it into the decision line.
  Then the agent made the run folder (mode `0700`), wrote `names.env` with
  the five keys, ran Part A and Part B of the state read, and wrote
  `baseline.txt` (354 lines, in the run folder only). Then it made the
  local branch `magiklead-smoke-rescue` at
  `9498b94e54d15c751787a1a80c513a9446cb0a57`. The branch keeps 17 commits
  that were on no branch (`rev-list --count … --not --all`: 17 before,
  0 after). Nothing is pushed: the branch has no remote, and
  `ls-remote` of `origin` (4 heads) has no such branch. No checkout, and
  the current branch stays `shutdown`.
- **The run folder** also holds `part-a-before.txt`, the output of Part A
  before the first change (52 lines). The file list of `issues.md` does
  not name it. Slice 9 deletes the whole folder.
- **Part A before the branch**: no branch held `9498b94`; the tunnel
  address gave 2 `A` answers; the test copy has 9 containers (1
  running), 1 network, 4 volumes, 3 images, 3 user units and 1 timer
  stamp file.
- **Tests and suite.** No code changed. Per `## Decisions` of
  `../issues.md`, the slice runs no type check and no test suite. Each
  criterion is a live read.
- **Evidence records:** 10 `smoke`; 0 `red`, `green`, `prefactor`,
  `screenshot`.
- **Review findings** (`code-review medium --fix`, on the diff of the
  issue file):
  - Record 2 said "empty"; the line held the placeholder. Fixed by the
    review: the record now names the placeholder. Kept: the text of a
    record only.
  - Record 3 claimed a second run, which did not happen. Fixed by the
    review: the record now states the read first. Kept: the text of a
    record only.
  - Criterion 9 ("no" answer) has a tick with the answer "yes". Skipped
    by the review: record 9 gives the condition read, as the skill
    asks for a criterion whose condition is false.
- **Spec findings:** (a) none, (b) none, (c) none.
- **Files marked with `git add -N`:** none. The slice made no file in
  the repo.
- **Time of the checks:** 45 s (17:26:52 to 17:27:37 CET), one parallel
  wait.
- **Surprise:** none against the PRD.
