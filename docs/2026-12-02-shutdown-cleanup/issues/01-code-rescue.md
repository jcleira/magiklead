# 01 — Code rescue

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: None — can start immediately

Chosen rescue branch answer: Not yet chosen. One of: yes, no.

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

- [ ] `git cat-file -t 9498b94` gives `commit`. When it does not, the slice makes no change, and it stops with a block that tells the owner that commit `9498b94` is no more in the Git store of the main clone.
- [ ] The slice makes the branch only after the answer of the owner: with an empty `Chosen rescue branch answer:` line, it stops with the block of `## Handoff` before each change, and then it writes the answer ("yes" or "no") into that line.
- [ ] A second run is safe: when `git rev-parse --verify --quiet refs/heads/magiklead-smoke-rescue` already gives the full hash of `9498b94`, the slice asks nothing, makes no branch, and records the read.
- [ ] Before the branch, the run folder `~/.local/state/2026-12-02-shutdown-cleanup/` exists with mode `0700`, and its `names.env` holds `CFG_DIR`, `ADDR`, `TUNNEL_ID`, `INFRA_DIR` and `ROADMAP_DIR`, each with a value that exists: a folder, a host with 2 `A` answers, or, for `TUNNEL_ID`, the ID that `cloudflared tunnel list` gives for `magiklead-smoke`.
- [ ] Before the branch, `baseline.txt` of the run folder holds the output of Part B of the state read, and it has more than 0 lines. No file of this repo holds a line of it: the `smoke` record gives only its line count.
- [ ] With the answer "yes": `git branch --contains 9498b94` lists `magiklead-smoke-rescue`, and `git rev-parse magiklead-smoke-rescue` gives `9498b94e54d15c751787a1a80c513a9446cb0a57`.
- [ ] With the answer "yes": the `smoke` record gives the count of `git rev-list --count 9498b94 --not --all`, read before the branch (17 on 2026-12-02), so that the report can say how many commits the branch keeps.
- [ ] Nothing is pushed: `git config --get branch.magiklead-smoke-rescue.remote` gives no value, and `git ls-remote --heads origin magiklead-smoke-rescue` prints nothing.
- [ ] With the answer "no": no branch `magiklead-smoke-rescue` exists, and the end list says as a fact that the 17 commits stay on no branch and that a cleanup of Git can remove them.
- [ ] The end list has one `Changed:` item for the run folder (`Undo: rm -r ~/.local/state/2026-12-02-shutdown-cleanup`) and, with the answer "yes", one for the branch (`Undo: git branch -D magiklead-smoke-rescue`).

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
