# 03 — Roadmap close

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: [01 — Code rescue](./01-code-rescue.md)

## Rules of this run

- **This repo is public.** Write no private name into a file of this
  folder, an Evidence record or a commit message of this repo. Use the
  words of `../issues.md` (`## The words of this feature`). The run
  folder and the chat hold the real names, also the URL of the pull
  request.
- **No code of this repo changes.** Run no type check and no test suite
  of this repo, and start no dev pod and no container of magiklead. The
  suite of this slice is the suite of the roadmap repo.
- **The run folder and the state read** are in `../issues.md`
  (`## The run folder`, `## The state read`). Read both before the first
  step.

## What to build

The release roadmap of the owner still has magiklead in its queue, so his
goal score counts a delay for a closed product. This slice opens one pull
request on the roadmap repo that removes magiklead from the queue and
closes it in the projects file. The owner merges it. No slice waits for
that merge.

The work is in the worktree of the roadmap repo (`ROADMAP_DIR` of the run
folder), on the branch that this workspace gave it. Read the `CLAUDE.md`
at the top of that worktree first, and follow its rules for a change and
for a pull request: the two files of this slice change only by a pull
request. Before the first edit, fetch, and move the branch to the default
branch of `origin` with `git merge --ff-only` (on 2026-12-02 the branch
was 13 commits behind and 0 ahead).

The change, as read on 2026-12-02:

- `telos/RELEASE-ROADMAP.md`, `## Queue`: remove the row of magiklead
  (`2026-09-20`). Then move each later row one cadence (30 days) earlier,
  so that the rows stay about 30 days apart. The first row does not
  change. The first lines of the pull request body say that the dates
  moved, and that the owner can change them at the review.
- `telos/PROJECTS.md`, the section `## 3. magiklead.com`: the `Status`
  line says that the product is closed, with the date 2026-12-01 and one
  line that says why: the owner shut it down, to end its cost. The dated
  notes of the section stay.
- `tests/goal_driver/test_roadmap_file.py`: the set `IN_DEVELOPMENT`
  holds no `magiklead`. This test reads the real roadmap file. Its test
  `test_queue_is_ordered_and_spaced_about_a_cadence_apart` fails on a gap
  of 60 days, and that is why the later rows move.

The code change of this slice is in the worktree of the roadmap repo, not
in this repo: the diff for the review and for the spec check is
`git -C "$ROADMAP_DIR" diff HEAD`.

## User stories covered

33.

## Acceptance criteria

- [ ] The queue of `telos/RELEASE-ROADMAP.md` has no row of magiklead, its first row did not change, and each later row is 30 days earlier than on the default branch at the base of the pull request.
- [ ] `telos/PROJECTS.md` says in the `Status` line of the magiklead section that the product is closed, with the date 2026-12-01 and one line that says why. No dated note of the section is removed.
- [ ] `IN_DEVELOPMENT` of `tests/goal_driver/test_roadmap_file.py` holds no `magiklead`, and the tests of that file pass. The red run is the same tests on the roadmap file after the row removal and before the date move and the test change.
- [ ] The full suite of the roadmap repo passes in its worktree, with the command of its CI workflow (`.github/workflows/tests.yml`).
- [ ] No file under `memory/` of the roadmap repo changes, and no file other than the three files of this slice.
- [ ] The slice commits on the branch of that worktree, pushes the branch (never the default branch, never with `--force`), and opens one pull request into the default branch. The body starts with the lines about the moved dates.
- [ ] The checks of the pull request pass: the slice waits for them with `python3 ~/.claude/skills/code-shared/code-flow.py publish checks --repo "$ROADMAP_DIR"`, and the `smoke` record gives their state with the words "the roadmap pull request", not its URL.
- [ ] `names.env` of the run folder holds `ROADMAP_PR` with the URL of the pull request.
- [ ] The end list has one `Ask:` item for the merge, with the URL and the state of the checks, and one `Changed:` item for the pushed branch and the open pull request, with its `Undo:` (close the pull request).
- [ ] A second run is safe: before the first edit, the slice reads the queue on the default branch of `origin` and the pull requests of its branch (`gh pr list --head` with the branch name, `--state all`). When the default branch has no row of magiklead, or a pull request of the branch is open or merged, the slice makes no edit and opens no second pull request, and it records the read.

## Modules touched

- Roadmap close: the release roadmap, the projects file, and the test of the roadmap file, in the roadmap repo.

## Test prior art

- `tests/goal_driver/test_roadmap_file.py` of the roadmap repo: it asserts that the real roadmap file parses, that its queue rows are about one cadence apart, and that the queue holds the products of `IN_DEVELOPMENT`.
- `tests/goal_driver/test_release_roadmap.py`: the parser tests, on text that the test writes. They do not read the real file and do not change.

## Out of scope

- A change to the memory files of the agent: that update is a pull request after the cleanup.
- A change to another file of the roadmap repo that names magiklead (its `CLAUDE.md`, old reports, test fixtures).
- The merge of the pull request: it is the owner's. The slice never merges.
- Each change on the Z13 and each delete.

## Handoff

**When to post**: at the end of this slice, after every criterion
passes.
**Who waits**: None. The ask goes on the end list as `Ask:`, and the run
does not stop.
**Type**: His part (a PR merge).

The ask is an item of the end list, not a block: no slice waits, so the
run does not wait for the merge. In the item, put the URL of the pull
request in place of `ROADMAP_PR_URL`, and the state of its checks, from
a read of `gh pr checks` just before the message, in place of
`CHECKS_STATE`. The issue file keeps the words "the roadmap pull
request". The text of the item:

```markdown
Ask: merge the roadmap pull request ROADMAP_PR_URL (checks: CHECKS_STATE). It removes the queue row of magiklead, moves each later row 30 days earlier, and sets the status "closed" in the projects file. You can change the dates of the later rows in the pull request before the merge. Pick: merge, because your goal score then counts no delay for a closed product.
```
