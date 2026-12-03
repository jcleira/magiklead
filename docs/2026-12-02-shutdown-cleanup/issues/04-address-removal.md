# 04 — Address removal

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: [01 — Code rescue](./01-code-rescue.md)

## Rules of this run

- **This repo is public.** Write no private name into a file of this
  folder, an Evidence record or a commit message of this repo. Use the
  words of `../issues.md` (`## The words of this feature`). The run
  folder and the chat hold the real names, also the URL of the pull
  request and the name of the stack.
- **No code of this repo changes.** Run no type check and no test suite
  of this repo, and start no dev pod and no container of magiklead. The
  suite of this slice is the suite of the infrastructure repo.
- **The run folder and the state read** are in `../issues.md`
  (`## The run folder`, `## The state read`). Read both before the first
  step.

## What to build

The tunnel address of the test copy is a DNS record in the zone of
another product, and the code of the infrastructure repo holds it. This
slice opens one pull request on that repo that removes the record from
the code. That repo makes a plan on each pull request and applies at each
merge to its main branch, so the record goes at the merge of the owner,
with no step by hand. The slice never deletes the record itself: not in
a dashboard, and not with an API call.

The work is in the worktree of the infrastructure repo (`INFRA_DIR` of
the run folder), on the branch that this workspace gave it (0 commits
behind and 0 ahead of its main branch on 2026-12-02). Fetch first, and
move the branch with `git merge --ff-only` when it is behind.

Find the files with
`command grep -rIl 'magiklead-smoke' stacks internal docs/imports docs/bootstrap.md`
in that worktree. On 2026-12-02 it listed 10 files:

- The stack that holds the zone, 3 files: the record entry in `main.tf`
  (a proxied `CNAME` to the tunnel), its import ID in `imports.tf`, and
  the stack test in `tests/`, which asserts 24 records and a list of 5
  proxied records.
- The Go package `internal/repocheck`, 3 test files: they read the
  inventory docs, and they name the record row, the firewall rule row
  (`waf rule`) and the tunnel row. One test counts 26 record rows.
- The inventory docs, 3 files in `docs/imports/`, and `docs/bootstrap.md`:
  rows and sentences that name the record, its firewall rule and the
  tunnel.

The old feature folders under `docs/` of that repo are history: they do
not change.

Read the rules of the plan check first (`cmd/plancheck/rules.go` and
`cmd/plancheck/types.go`). On 2026-12-02 the check refuses a delete only
for a protected type, the type `cloudflare_dns_record` is not in that
list, and a delete needs no line in the pull request body. Check that
this still holds.

The pull request changes the rows of the firewall rule and of the tunnel
too, in one change, so that the checks of that repo stay green. The rule
and the tunnel are still live then: slice 7 deletes them after the merge.
No code of that repo holds them, so its plan does not show them.

The code change of this slice is in the worktree of the infrastructure
repo, not in this repo: the diff for the review and for the spec check is
`git -C "$INFRA_DIR" diff HEAD`.

## User stories covered

10, 11, 12.

## Acceptance criteria

- [x] Before the first edit, the slice reads the rules of the plan check for a delete, and its `smoke` record says what the check asks for a delete of a DNS record (a body line, or nothing).
- [x] The stack that holds the zone has no entry and no import ID for the tunnel address: `command grep -rn 'magiklead-smoke' stacks` in that worktree prints nothing.
- [x] The stack test asserts the new record set (23 records, and the proxied list without the tunnel record), and it passes. Its red run is the old test on the new record set.
- [x] No row and no sentence of the inventory docs and of `docs/bootstrap.md` names the record, its firewall rule or the tunnel `magiklead-smoke` as a live part, and the Go tests of `internal/repocheck` expect the new rows and pass. Their red run is the old tests on the new docs.
- [x] `make test` passes in that worktree (`go vet`, `go test`, and `tofu validate` and `tofu test` for each stack and module).
- [x] The slice changes no file of that repo other than the tests and the inventory docs that name the record, its firewall rule or the tunnel (10 files on 2026-12-02; the `smoke` record gives the count), and no old feature folder under `docs/`.
- [x] The slice commits on the branch of that worktree, pushes the branch (never the main branch, never with `--force`), and opens one pull request into the main branch, not as a draft.
- [x] The checks of the pull request pass: the slice waits for them with `python3 ~/.claude/skills/code-shared/code-flow.py publish checks --repo "$INFRA_DIR"`, and the `smoke` record gives their state with the words "the address pull request", not its URL.
- [x] The plan comments of the pull request show the delete of one DNS record in the stack of the zone, with no add and no other change, and no change in each other stack. When a plan shows another change, the slice stops, and its block names the stack and the change: the merge applies it too.
- [x] While the address pull request is not merged, the record is still live after this slice: the DNS line of the state read gives 2 answers, and no command of the slice called the Cloudflare API or a `tofu apply`.
- [x] `names.env` of the run folder holds `ADDRESS_PR` with the URL of the pull request; no command of the slice merges it (no `gh pr merge`); the block of `## Handoff` gives the owner its URL and the state of its checks from a read of `gh pr checks` just before the message; and the end list has one `Changed:` item for the pushed branch and the open pull request, with its `Undo:` (close the pull request).
- [x] A second run is safe: before the first edit, the slice reads the pull requests of its branch (`gh pr list --head` with the branch name, `--state all`). With one open or merged, it makes no edit and opens no second pull request, and it records the read.

## Modules touched

- Address removal, in the infrastructure repo: the stack that holds the zone; the Go package `internal/repocheck`; the inventory docs in `docs/imports/`; `docs/bootstrap.md`.

## Test prior art

- The stack test of that repo (`tests/*.tftest.hcl` in the stack folder): it asserts the count of the records and the list of the proxied records.
- `internal/repocheck/*_test.go`: each test reads one inventory doc and checks its rows against a list in the test.
- `cmd/plancheck/rules_test.go`: the rules of the plan check, with plan fixtures.

## Out of scope

- The merge of the pull request: it is the owner's. The slice never merges.
- The DNS lookup after the merge, and the delete of the tunnel, of its 2 files and of the firewall rule: slice 7.
- A change to the DNS zone by hand, to its other records, or to its other firewall rules.
- A change to the plan check, to a workflow, or to another stack of that repo.

## Handoff

**When to post**: at the end of this slice, after every criterion
passes.
**Who waits**: [07 — Tunnel removal](./07-tunnel-removal.md), in its
`Chosen address pull request state:` field.
**Type**: His part (a PR merge).

Only slice 7 waits for this merge. Slices 5 and 6 are rows before the
slice that waits, so the attended conversation runs them while the block
waits: the local deletes do not wait for the merge.

In the chat block, put the URL of the pull request in place of
`ADDRESS_PR_URL`. Read `gh pr checks` just before the message, and give
that state in the status line. The issue file keeps the words "the
address pull request". The block:

```markdown
## For you

The agent needs your merge of the pull request that removes the DNS record of the tunnel address.

1. Open ADDRESS_PR_URL. You see the removed record, and one plan comment that deletes one DNS record and changes nothing else.
2. Click "Merge pull request". Do not delete the record by hand: the apply run of the merge deletes it.

The tunnel and its firewall rule stay live until your merge. Then the agent deletes them, after your "yes" on the delete list. The delete list and the local deletes do not wait for your merge.

Done so far: the tests and the checks of the pull request pass. For the full report, reply "report".
Check: `gh pr view ADDRESS_PR_URL --json state --jq .state | grep -q MERGED`. The agent runs it every 15 seconds for 60 minutes, and goes on when it passes. After 60 minutes, reply "merged" when the pull request is merged.
```

## Evidence

- 1 smoke: read of cmd/plancheck/rules.go and types.go — rules: import (body line per import), protected (refuse replace/delete of a protected type), cost (cost line for a paid add); cloudflare_dns_record is not in protectedTypes (0 matches), so a delete of a DNS record needs nothing: no body line
- 12 smoke: gh pr list --head shutdown --state all (infrastructure repo) — []: no open or merged pull request, so the slice makes the edits
- 3 red: tofu test, stack of the zone, run zone_and_records (old test) — The records of the stack are not the 24 live records with an import ID each. (records is object with 23 attributes); Failure! 6 passed, 1 failed.
- 2 smoke: command grep -rn 'magiklead-smoke' stacks (infrastructure repo) — no output, exit 1: the entry and the import ID are gone
- 3 green: tofu test, stack of the zone (23 records, 4 proxied) — Success! 7 passed, 0 failed.
- 4 red: go test ./internal/repocheck/ (old tests, new docs) — --- FAIL: 3 inventory tests: no row tunnel/dns record/waf rule of the tunnel address; has 25 dns record rows, want the 26 records of the zone
- 4 green: go test ./internal/repocheck/ (new rows, 25 dns record rows) — ok  internal/repocheck  20.573s
- 5 smoke: make test (infrastructure repo) — go vet clean; 14 Go packages ok; 9 of 9 'The configuration is valid'; 9 tofu test runs Success, 0 failed (largest: 118 passed); exit 0
- 6 smoke: git status --short (infrastructure repo) — 10 files changed (3 in the stack of the zone, 3 repocheck tests, 3 inventory docs, docs/bootstrap.md), 29 insertions, 56 deletions; 0 files under the old feature folders docs/20*
- 7 smoke: git push -u origin shutdown; gh pr create --base main (infrastructure repo) — one commit on the branch, new branch pushed with no --force; the address pull request opened into main, not as a draft (made a draft in the GitHub Actions outage, ready again at the merge ask)
- 8 smoke: code-flow.py publish checks (infrastructure repo) — the address pull request: state pass, 11 of 11 checks pass (check, stacks, upgrade, 8 plan jobs), after one body edit started the plan that the GitHub Actions outage of 2026-12-02 did not start
- 9 smoke: plan comments of the address pull request; the stop block; the apply run of the merge — stack of the zone: 1 delete, 0 add, 0 change; one other stack: 1 add (a Postgres extension in its scratch database), so the slice stopped and named it; the owner merged (2026-12-03 13:09 UTC); apply run success: 0 added, 1 destroyed in the stack of the zone, 1 added in the other stack
- 10 smoke: state read, DNS line, after the steps — {"Status":0,"answers":2}: the record is live; the slice ran no tofu apply and no Cloudflare API call (tofu test and validate only, with mock tokens)
- 11 smoke: tail -1 names.env; commands of the slice; the stop block — ADDRESS_PR is the URL of the address pull request; no gh pr merge ran; the block gives the URL and the gh pr checks state read just before it, and the end list has one Changed item with its Undo (close the pull request)

## Report

**State: done. The address pull request is merged** (2026-12-03 13:09
UTC, the answer "merged" of the owner). This is the value of the field
`Chosen address pull request state:` of slice 7: merged.

The plan deleted the DNS record of the tunnel address, and nothing else
in the stack of the zone. The plan of one other stack also added one
Postgres extension to its scratch database: its code holds the extension
since 2026-10-13, so the extension probably left the live database
outside the code. The slice stopped and named that add, and the owner
merged. The apply run of the merge passed: 1 destroyed in the stack of
the zone, 1 added in the other stack, no change in the other 7 stacks.
After the apply, the DNS line of the state read gives `Status` 3
(NXDOMAIN) and 0 answers. The tunnel and its firewall rule stay live:
slice 7 deletes them.

What changed, in the infrastructure repo (one commit on its branch, one
pull request into its main branch):

- The stack of the zone: the record entry and its import ID are out. The
  stack test asserts 23 records and 4 proxied records.
- The Go package `internal/repocheck`: 3 test files expect the new rows
  (25 DNS record rows of the zone, no row of the record, of its firewall
  rule or of the tunnel).
- The inventory docs (3 files in `docs/imports/`) and `docs/bootstrap.md`:
  the rows and the sentences of the record, its firewall rule and the
  tunnel are out. The inventory of the product says why. The count of the
  stack in `docs/bootstrap.md` is now 23 of 25 records.
- 10 files, no old feature folder. One sentence keeps the name of the
  worktree of the test copy, in the dated list of reads: it names the
  worktree, not the tunnel.

Tests: `make test` of the infrastructure repo, green after the edits and
green again after the review fixes (go vet, 14 Go packages, 9 tofu
validate, 9 tofu test runs). No suite of this repo ran (a Decision of
this feature).

Evidence: 2 red, 2 green, 9 smoke, 0 screenshot, 0 prefactor.

Plan check: a delete of a DNS record needs no line in the pull request
body (the type is not protected).

Review (`code-review medium --fix`), 4 findings:

- The count "24 of its 26 DNS records" in `docs/bootstrap.md`: fixed by
  the review, kept (a bug in the work of criterion 4).
- The tunnel row of one inventory doc and the note of the account
  inventory: the review kept the tunnel "until its delete". The agent kept the
  note of the account inventory, and removed the sentence in the tunnel
  row, because criterion 4 asks that no row names the tunnel as a live
  part. An `Ask:` item gives the pick.
- The inventory of the product still named a launch: fixed by the
  review, kept.
- Two lines over the wrap width: fixed by the review, kept.

Spec check: (a) criteria 7 to 11 open at the time of the check (by
design: they come after it); (b) the new section "magiklead is shut down"
in the inventory of the product: kept, because the doc gives a reason for
each part, and the edited paragraph points to it; (c) none.

The checks took 2 min 17 s (18:12:15 to 18:14:32 CET).

Other facts:

- GitHub Actions had a major outage from 17:02 UTC on 2026-12-02. The
  plan did not start, and the slice stopped one time. After the outage,
  one edit of the pull request body started the plan.
- The pull request was a draft during the outage, so that GitHub could
  not merge it before its plan. It is ready again at the merge ask.
- No file was marked with `git add -N`: the slice made no new file.
- Part B of the state read after the slice shows 2 more Docker volumes of
  another product (a dev pod of another session). This slice ran no
  Docker command.
