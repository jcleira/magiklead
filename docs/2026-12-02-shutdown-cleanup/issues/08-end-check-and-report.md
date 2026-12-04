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

- [x] The slice runs Part A and Part B of the state read, and the report gives the end state of each item of the table "The items" of the PRD, each from a read of this slice.
- [x] When Part A shows an item of magiklead that is not in the report as "stays" and that no answer of the owner covers, the slice stops, and its block asks the owner about that item. It deletes nothing.
- [x] The slice compares Part B with `baseline.txt`: the dev pods and the tunnels of the other products and the shared proxy container run as before the cleanup. Each line that differs goes to the owner in the chat, with its state and its time, and with no cause that no test shows.
- [x] Each part that must stay is read and is there: the login certificate, the shared proxy container and its network, the shared Go cache volumes, the base images, `Linger=yes`, the key files of the test copy, the other dumps of the downloads folder, the worktrees, the GitHub repo as public and not archived, and its 3 secrets.
- [x] The rescue branch is still local: `git ls-remote --heads origin magiklead-smoke-rescue` prints nothing. (With the answer "no" of slice 1, the report says that no branch exists.)
- [x] The report has one row for each of the 10 work units of the PRD, with the step, its check and its result.
- [x] The report gives each change outside the repo with how to undo it, or the words "cannot be undone", and the end list of the slice has no change of its own other than the report file.
- [x] Each check that cannot run is a `Not checked:` line of the report with its reason, also the Unipile proof. The report gives the state of the two pull requests from a read of this slice (`gh pr view`), with their words, not their URLs.
- [x] A second run is safe: the slice writes the report again in full, and it never adds a second copy of a part.
- [x] The slice changes nothing live: its commands hold no delete, no stop, no `disable`, no merge and no call that writes to an account.
- [x] `../report.md` and this file hold no name of another repo or product, no domain of another product and no home path.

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

## Evidence

- 1 smoke: Part A + Part B of the state read, 2026-12-04 05:31 UTC (run folder slice08-partA/partB) — Part A 18 lines: no Docker item, no unit, 4 data paths no such file, tunnel folder cert.pem only, 2 tunnels none of magiklead, DNS Status 3 answers 0, e2e disabled_manually, rescue branch; report.md gives 15 items, each with its end state and read
- 2 smoke: find of Part A (the search for an item that the plan does not list) — 1 path: the config folder of the test copy, which stays by the plan: the condition is false, so the criterion asks for no work
- 3 smoke: diff of Part B (no cloudflared WRN line) against baseline.txt + docker inspect of each new line — 48 new lines, 2 gone lines (2 networks), all of other products; 40 of 40 containers that ran before run; 2 tunnels the same, connected; the shared proxy container runs; states and times to the owner in the chat, cause: probably, no test
- 4 smoke: Part B lines + GET ruleset + git worktree list --porcelain + gh repo view + gh secret list — cert.pem -rw------- 282; proxy container running, its network there; 2 Go cache volumes; 10 base image lines, the same; Linger=yes; 4 zone rules (RULE_COUNT 5 - 1), IDs the same as after slice 7; 6 key files; 4 other dumps; 8 worktrees, each folder exists, 0 prunable; PUBLIC, isArchived false; 3 secrets
- 5 smoke: git ls-remote --heads origin magiklead-smoke-rescue; git rev-parse magiklead-smoke-rescue — no line (rc=0); 9498b94e54d15c751787a1a80c513a9446cb0a57; rev-list --count 9498b94 --not --all: 0
- 6 smoke: awk of the 10 work unit rows in report.md part 1 — 10 rows (code rescue to end check), each with the step, its check and the result of the end check
- 7 smoke: report.md part 2 against the reports of slices 1 to 7 and the reads of this slice — 10 changes, each with its end read and an undo or 'Cannot be undone'; the end list of this slice has no Changed item, only the report file
- 8 smoke: report.md part 3 + gh pr view of ROADMAP_PR and ADDRESS_PR + gh pr checks — 3 Not checked lines (the Unipile proof first); the roadmap pull request OPEN, pytest pass; the address pull request MERGED 2026-12-03T13:09:47Z, 11 of 11 checks pass; the report gives the words, no URL
- 9 smoke: second full write of report.md (Write tool overwrite), cmp with the copy of the first write, grep -cx of each heading — second write: byte-equal, 118 lines; the title and each of the 5 part headings 1 time; Part A read a second time: the same, except the mtime of the home folder line
- 10 smoke: the commands of this slice — docker ps/volume/network/images/inspect/events, systemctl list-units/list-unit-files, find, du, ls, cloudflared tunnel list, curl GET (DNS + one ruleset GET), gh workflow list/repo view/secret list/pr view/pr checks, git branch/rev-parse/rev-list/ls-remote/worktree list: no delete, no stop, no disable, no merge, no write call
- 11 smoke: grep -i of report.md and this file for other product and repo names, the home folder prefix, the user name, the domain of the tunnel address and the tunnel ID — 0 hits in each file

## Report

**What changed.** One new file, `../report.md`, with its 4 parts: the 10
work units (step, check, result), the end state of each of the 15 items,
the 10 changes outside the repo with their undo, the 3 `Not checked:`
lines, the Part B compare in counts, and the parts that stay. This issue
file has its criteria, Evidence and this Report. Row 8 of `../issues.md`
is `[x]`. Nothing changed outside the repo: each command of the slice
only read.

**The end state.** Part A (2026-12-04 05:31 UTC) shows no item of
magiklead other than the config folder of the test copy, which stays by
the plan. Criterion 2 asked for no work. Each item of the PRD table is
gone, off (the workflow `e2e`) or stays (the commit, on the local
branch). The rescue branch is on no remote.

**Part B against `baseline.txt`.** 48 new lines and 2 gone lines, all of
other products: 11 new containers that run, 31 new volumes, 2 new and 2
gone networks, 4 new images. Each of the 40 containers that ran before
the cleanup runs now. The 2 tunnels of the other products, the shared
proxy container, the certificate, `Linger=yes`, the key files and the
other dumps are the same. `docker inspect` gave the state and the time
of each new line; the run folder holds them (`slice08-differs.txt`). One
new container (a Docker random name) ran at 05:31:10 UTC and was gone at
the inspect 2 minutes later. `docker events` gave no event for the 2 gone
networks. The reads of the run folder show them up to 2026-12-03 13:32
UTC and not from 2026-12-04 05:22 UTC. No test shows a cause, so the
report says "probably".

**The pull requests.** The roadmap pull request: `OPEN`, `pytest` pass.
The address pull request: `MERGED`, 11 of 11 checks pass.

**Suites.** None. The Decision of `../issues.md` says that the slices
change no code, so §5 steps 1 and 5 ran no type check and no suite.

**Evidence records.** 11 `smoke`; 0 `red`, `green`, `prefactor`,
`screenshot`.

**Review** (`code-review medium --fix` on the diff of the slice), 5
findings:

1. The undo of the address pull request named the record only, and not
   the Postgres extension that the same apply added. Fixed by the
   review, kept: a fix in the work of criterion 7.
2. "Its one change is this file" left out this issue file. Fixed by the
   review, kept.
3. The row of the tunnel removal left out its deviation (the credentials
   file went with `cloudflared tunnel delete`). Fixed by the review,
   kept.
4. The undo `gh pr close --delete-branch` named no pull request. Fixed
   by the review with `"$ROADMAP_PR"`. The agent changed that text: the last
   slice deletes the run folder, so the undo now names the URL of the
   roadmap pull request, from the run folder or the chat.
5. "Each of the 40 still runs" was not checked against the random-name
   container of the tunnel removal. Skipped by the review. The agent read it:
   that container is a new line (`>`) of the compare, not one of the 40,
   and the compare has no gone container line. The claim holds.

No review fix changed behavior; each one is text of the report, so no
test applies.

**Spec check:** (a) 1, (b) 1, (c) 1.
- (a) The Postgres extension had no undo. The review fix 1 closed it
  before the spec result came.
- (b) Part 4 named the 3 secrets. Removed: the report now gives the
  count and the command only.
- (c) Criterion 9: no second write of the report. The slice wrote the
  report a second time in full: byte-equal with the first write, each
  heading 1 time. Record 9 is that run.

**Marked files.** `../report.md` (`git add -N`).

**Time of the checks.** 06:34:38 to 06:36:03 CET, about 1 min 25 s, one
parallel wait.

**Modules outside the list.** None.

**Surprise.** None against the PRD. The roadmap pull request is still
open: its merge is a step of the owner, from the end list of the roadmap
close.
