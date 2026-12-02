# 09 — Unipile proof

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: [08 — End check and report](./08-end-check-and-report.md)

Chosen firewall rule answer: Not yet chosen. One of: deleted; keep. (Only when slice 7 gave the owner the dashboard step.)

## Rules of this run

- **This repo is public.** Write no private name into a file of this
  folder, an Evidence record, a commit message or the pull request of
  this repo. Use the words of `../issues.md`
  (`## The words of this feature`). No file of this repo holds an
  amount, an account name or a card name of the budget: they go to the
  chat only.
- **No code changes.** Run no type check and no test suite of this repo,
  and start no dev pod and no container of magiklead. The checks of this
  slice are the live reads of its criteria: record each one as a `smoke`
  record.
- **The run folder and the state read** are in `../issues.md`
  (`## The run folder`, `## The state read`). Read both before the first
  step.

## What to build

Unipile was the one paid service of magiklead. The owner says that he
cancelled it, and the run cannot read the Unipile account. So the only
proof of the cancel is in the rows of the card that paid it: no Unipile
row after the cancel. On 2026-12-02 those rows ended on 2026-11-17, so
they cannot show the cancel yet. The owner imports his card rows by
hand, as he does each week. This slice reads the rows after an import
that reaches the proof date, in late December, and adds the result to
the report. Then it opens the one pull request of this repo, with the
docs of this folder, and deletes the run folder.

**The read.** The budget tool is in the worktree of the roadmap repo
(`ROADMAP_DIR` of the run folder): its wrapper `scripts/ingest-actual.sh`
loads the cached login, and `scripts/personal_finance/actual_client.py`
has `connect`, `get_accounts` and `get_transactions`. The budget server
is on the home network. Read the rows with one Python command that calls
those functions. Write no new script file, and call no function that
writes to the budget. The wrapper makes a `.venv` in that worktree when
none is there: name it in the end list as `Changed:`.

**The dates.**

- The Unipile rows are the rows whose payee or note holds "unipile", with
  no case. The card is the account of those rows.
- The charge day is the day of the month of the newest Unipile rows from
  before 2026-12-02. The proof date is the first charge day after
  2026-12-01, plus 7 days. When the rows show no fixed day, the proof
  date is 2026-12-31.
- 2026-12-01 is the day of the owner's word that he cancelled. No repo
  and no row records the day of the cancel itself.

**The result.**

- The rows of the card end before the proof date: no result yet. The
  slice stops with the first block of `## Handoff`. It writes no verdict.
- The rows reach the proof date, and no Unipile row is dated after
  2026-12-01: the proof. The charge stopped.
- A Unipile row is dated after 2026-12-01: the cancel failed. The owner
  gets each such row in the chat, with its date and its amount.
- A Unipile row dated from 2026-11-18 to 2026-12-01 is a fact with no
  verdict: the owner gets it in the chat, with its date and its amount.

**The report.** In `../report.md`, the result takes the place of the
`Not checked:` line of the Unipile proof, with dates and counts only.
The slice also reads again each other `Not checked:` line of the report
whose check can run now, for example the firewall rule after a dashboard
step of the owner, and the state of the roadmap pull request. It writes
the new result of each one.

**The pull request of this repo.** The branch of this worktree holds
only docs: this folder. The slice commits, pushes the branch, and opens
one pull request into the default branch of `origin`. With the workflow
`e2e` off, the pull request has no check. Its title and its body hold no
private name.

## User stories covered

34, 35, 36. (Story 33, in part: the read of the state of the roadmap
pull request.)

## Acceptance criteria

- [ ] The slice reads the Unipile rows and the newest row date of their card with the functions of the budget tool, in one Python command, with no new script file and no write to the budget. The `smoke` record gives the count of the Unipile rows, the newest row date of the card and the proof date, with no amount and no account name.
- [ ] When the newest row date of the card is before the proof date, the slice writes no verdict, changes no line of the report, opens no pull request, and stops with the first block of `## Handoff`.
- [ ] With rows that reach the proof date and no Unipile row dated after 2026-12-01: the report says that the charge stopped, with the newest row date of the card and the date of the last Unipile row.
- [ ] With a Unipile row dated after 2026-12-01: the report says that the cancel failed, with the count of such rows and their dates, and the last message gives the owner each row with its date and its amount.
- [ ] Each Unipile row dated from 2026-11-18 to 2026-12-01 goes to the owner in the last message, with its date and its amount, as a fact with no verdict.
- [ ] The slice reads the rows of that one card only, and no file of this repo holds an amount, an account name or a card name.
- [ ] In `../report.md`, the Unipile result takes the place of its `Not checked:` line, and each other `Not checked:` line whose check can run now has the result of a read of this slice. When slice 7 gave the owner the dashboard step and no token can read the rules, the line of the firewall rule gives his word from the `Chosen firewall rule answer:` line; with an empty line it stays `Not checked:`, and the slice does not stop for it.
- [ ] The slice commits the docs of this folder on the branch of this worktree, pushes that branch (never the default branch, never with `--force`), and opens one pull request into the default branch of `origin`. The `smoke` record gives its URL and the state of its checks ("no checks reported" with `e2e` off).
- [ ] The diff of that pull request holds only files of this folder, and its title, its body and its commit messages hold no name of another repo or product.
- [ ] After the pull request is open, the run folder is gone: `ls ~/.local/state/2026-12-02-shutdown-cleanup` gives "No such file or directory", and the end list has one `Changed:` item for it with `Undo: cannot be undone`. When the wrapper made a `.venv` in the worktree of the roadmap repo, the end list has one `Changed:` item for it too, with `Undo: rm -r` of that `.venv`.
- [ ] The end list has one `Ask:` item for the merge of the pull request of this repo, with its URL and the state of its checks.
- [ ] A second run is safe: the slice reads first whether `../report.md` holds the Unipile result, whether a pull request of the branch of this worktree is open or merged, and whether the run folder is gone. It skips each step that is done, opens no second pull request, and records the read.

## Modules touched

- Unipile proof (the budget tool of the roadmap repo: reads only).
- The report (`../report.md`).
- The pull request of this repo (docs only), and the run folder.

## Test prior art

No test in code. The check of the PRD for this unit is "the December
rows of the card", with the result "no Unipile row after the cancel".
The tests of the budget tool are in `tests/` of the roadmap repo: they
do not change.

## Out of scope

- A check of a card that the budget rows do not hold: those rows show Unipile as the only charge of magiklead.
- A step at Unipile: its 3 webhooks and the linked LinkedIn account are not checked and not removed.
- An import of card rows by the agent, a bank sync, and each write to the budget.
- A change to a file of the roadmap repo.
- The merge of a pull request.
- A change to the memory files of the agent: that update is a pull request after the cleanup.

## Handoff

This slice has two asks.

### The wait for the card rows

**When to post**: at the start of this slice, and only when the rows of
the card end before the proof date.
**Who waits**: this slice, on its open row: the run stops here. The slice has no `Chosen` field for it: the answer is the pass of the `Check:` line, or the reply "imported", and the slice then reads the rows again.
**Type**: His part (the weekly import of his card rows), which he does
later. The block gives him no step for now.

Put the two real dates in the block, and end it with a `Check:` line
that holds the one-line read of this slice: it exits 0 when the newest
row date of the card is on or after the proof date, and it changes
nothing. The block below has the dates of 2026-12-02 and an example
proof date:

```markdown
## For you

Nothing to do for you now: the agent waits for the card rows up to 2026-12-24.

The rows of the card that paid Unipile end on 2026-11-17. Your weekly import brings the new rows. When they reach 2026-12-24, the agent reads them for a Unipile charge after your cancel, and it gives you the result.

Done so far: the cleanup is done, and its report is in the repo. For the full report, reply "report".
Check: `THE_ROW_DATE_READ`. The agent runs it every 15 seconds for 60 minutes, and goes on when it passes. After 60 minutes, reply "imported" after an import in late December.
```

### The merge of the pull request of this repo

**When to post**: at the end of this slice, after every criterion
passes.
**Who waits**: None. The ask goes on the end list as `Ask:`.
**Type**: His part (a PR merge).

The ask is an item of the end list, not a block: no slice waits, so the
run does not wait for the merge. Put the URL of the pull request in
place of `DOCS_PR_URL`, and the state of its checks, from a read of
`gh pr checks` just before the message, in place of `CHECKS_STATE`. The
text of the item:

```markdown
Ask: merge the pull request of this repo DOCS_PR_URL (checks: CHECKS_STATE). It holds only files of the cleanup folder: the plan, the issue files and the report. Pick: merge, because the cleanup and the Unipile proof are done.
```
