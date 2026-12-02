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

- [ ] Before the first edit, the slice reads the rules of the plan check for a delete, and its `smoke` record says what the check asks for a delete of a DNS record (a body line, or nothing).
- [ ] The stack that holds the zone has no entry and no import ID for the tunnel address: `command grep -rn 'magiklead-smoke' stacks` in that worktree prints nothing.
- [ ] The stack test asserts the new record set (23 records, and the proxied list without the tunnel record), and it passes. Its red run is the old test on the new record set.
- [ ] No row and no sentence of the inventory docs and of `docs/bootstrap.md` names the record, its firewall rule or the tunnel `magiklead-smoke` as a live part, and the Go tests of `internal/repocheck` expect the new rows and pass. Their red run is the old tests on the new docs.
- [ ] `make test` passes in that worktree (`go vet`, `go test`, and `tofu validate` and `tofu test` for each stack and module).
- [ ] The slice changes no file of that repo other than the tests and the inventory docs that name the record, its firewall rule or the tunnel (10 files on 2026-12-02; the `smoke` record gives the count), and no old feature folder under `docs/`.
- [ ] The slice commits on the branch of that worktree, pushes the branch (never the main branch, never with `--force`), and opens one pull request into the main branch, not as a draft.
- [ ] The checks of the pull request pass: the slice waits for them with `python3 ~/.claude/skills/code-shared/code-flow.py publish checks --repo "$INFRA_DIR"`, and the `smoke` record gives their state with the words "the address pull request", not its URL.
- [ ] The plan comments of the pull request show the delete of one DNS record in the stack of the zone, with no add and no other change, and no change in each other stack. When a plan shows another change, the slice stops, and its block names the stack and the change: the merge applies it too.
- [ ] While the address pull request is not merged, the record is still live after this slice: the DNS line of the state read gives 2 answers, and no command of the slice called the Cloudflare API or a `tofu apply`.
- [ ] `names.env` of the run folder holds `ADDRESS_PR` with the URL of the pull request; no command of the slice merges it (no `gh pr merge`); the block of `## Handoff` gives the owner its URL and the state of its checks from a read of `gh pr checks` just before the message; and the end list has one `Changed:` item for the pushed branch and the open pull request, with its `Undo:` (close the pull request).
- [ ] A second run is safe: before the first edit, the slice reads the pull requests of its branch (`gh pr list --head` with the branch name, `--state all`). With one open or merged, it makes no edit and opens no second pull request, and it records the read.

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
