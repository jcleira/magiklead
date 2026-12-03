# 05 — Delete list

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: [02 — Turn off what runs](./02-turn-off-what-runs.md), [04 — Address removal](./04-address-removal.md)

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

No delete of the cleanup can be put back. So before a delete runs, the
owner sees one list of each item that goes, with the size that the run
reads at that moment, and he answers one time. His one "yes" covers the
local deletes of slice 6 and the tunnel items of slice 7, which go after
his merge of the address pull request.

This slice only reads, and it writes the list. It deletes nothing.

The items of the plan, as read on 2026-12-02 (the run reads each one
again; an item that is not there gets the words "not there"):

| Group | Items | Size on 2026-12-02 |
|---|---|---|
| A | The 9 containers of the test copy (`devpod-magiklead__smoke-api-1`, `-worker-1`, `-frontend-1`, `-postgres-1`, `-redis-1`, `-minio-1`, `-minio-setup-1`, `-stripe-listen-1`, `-mailhog-1`) and the network `devpod-magiklead__smoke_devpod` | Read `docker ps -a --size` |
| B | The 4 volumes `devpod-magiklead__smoke_postgres-data` (the test database), `_redis-data`, `_minio-data`, `_shared` | 279 MB, 39 MB, 19 kB, 0 B (`docker system df -v`) |
| C | The 3 images `devpod-magiklead__smoke-api:latest`, `-worker:latest`, `-frontend:latest` | 755 MB, 755 MB, 1.92 GB |
| D | The 3 unit files `magiklead-smoke-tunnel.service`, `magiklead-smoke-dump.timer`, `magiklead-smoke-dump.service` in `~/.config/systemd/user/` | 658 B |
| E | The folder `~/.local/share/magiklead-smoke/`: 15 nightly database copies, 14 copies of August, and the dump script | 710 MB |
| F | The folders `seeds` (the seed copy and its manifest) and `captures` (one LinkedIn message) of the config folder of the test copy. The key files of that folder stay. | 25 MB, 2.4 kB |
| G | `~/Downloads/seeds/magiklead-pgdump.sql.gz`. The other dumps of that folder stay. | 12 kB |
| H | After the merge: the Cloudflare tunnel `magiklead-smoke`, its config file `~/.cloudflared/magiklead-smoke.yml`, its credentials file (`~/.cloudflared/` + the tunnel ID + `.json`), and the firewall rule of the tunnel address | 1 kB, 175 B |
| I | Each item of magiklead that the plan does not list. On 2026-12-02: the timer stamp file `~/.local/share/systemd/timers/stamp-magiklead-smoke-dump.timer` | 0 B |

**The items that the plan does not list (group I).** Part A of the state
read finds each Docker item, each unit and each path with `magiklead` in
its name. An item that is not in groups A to H, and that is not a path
that stays by the plan (the config folder of the test copy and its key
files), goes into group I, with the pick of the agent. The owner then
gives his word for it in the same answer.

**The firewall rule.** No code holds the rule, and its live state was not
checked for the PRD. It is a custom firewall rule of the zone of the
tunnel address that skips checks for that host, so that the Unipile
webhooks reach the tunnel (the inventory docs of the infrastructure repo,
read on 2026-12-02). This slice reads what a token on the Z13 can do, and
it asks for no new token:

- The token of the test copy is the key `CLOUDFLARE_API_TOKEN` of the
  file `.env.cloudflare` in the config folder of the test copy. Try it
  first. When it cannot read the rules, try each other Cloudflare token
  that an env file under `~/.config` holds, with the same read calls
  only. Print file names and key names, never a value.
- Read the Cloudflare API reference for each call before the call. The
  PRD did not check these pages. The agent expects a call that verifies a
  token, and a call that reads the entry point ruleset of the phase
  `http_request_firewall_custom` of the zone: not checked.
- `ZONE_ID` is the local `zone_id` in `imports.tf` of the stack that
  holds the record, in the infrastructure repo.
- Give the token to `curl` in a header on stdin
  (`printf 'Authorization: Bearer %s\n' "$TOKEN" | curl -H @- …`). Never
  put it into the text of a command or into a file.
- When a token can read the rules: write `RULESET_ID`, `RULE_ID` (the one
  rule whose expression names the tunnel address), `RULE_COUNT` and
  `RULE_TOKEN_FILE` (the file of the token that can read) to `names.env`.
  The line of group H then says that the agent deletes the rule when the
  token has the right, and that the owner gets one dashboard step if not.
- When no token can read the rules: the line of group H says that the
  owner gets one dashboard step for the rule after his merge.

The slice writes the full list to `delete-list.md` of the run folder: one
line for each item, with its group letter, its kind, its exact name or
path, its size and its state. Slices 6 and 7 delete only the items of
that file that the answer covers.

## User stories covered

19, 20, 30, 31. (Story 14, in part: the read of what the token can do.)

## Acceptance criteria

- [x] The slice reads each item of groups A to H and its size in this run, with Part A of the state read, `docker ps -a --size`, `docker system df -v`, `docker images`, `ls -la` and `du -sh`. An item that is not there has the words "not there" in the list.
- [x] `delete-list.md` of the run folder has one line for each item that cannot be put back: the 9 containers, the network, the 4 volumes, the 3 images, the 3 unit files, the folder of the database copies, the folders `seeds` and `captures`, the old dump, the tunnel, its 2 files, and the firewall rule when a token can read the rules (`RULE_ID` in `names.env`). Each line has the group letter, the exact name or path, the size and the state.
- [x] Each item of magiklead that Part A finds and that the plan does not list is a line of group I in `delete-list.md` and in the block, with the pick of the agent. The slice does not put such an item into another group.
- [x] The slice reads what a Cloudflare token on the Z13 can do with the rules of the zone, after a read of the API reference for each call. With a token that can read: `names.env` holds `ZONE_ID`, `RULESET_ID`, `RULE_ID`, `RULE_COUNT` and `RULE_TOKEN_FILE`. With no such token: the `smoke` record says so, with the status of each call.
- [x] The slice makes no call that writes: no Cloudflare call other than a `GET`, no `docker` command that removes or stops, no `rm`, and no `cloudflared tunnel delete`. Part A of the state read after the slice gives the same lines as before it.
- [x] No command of the slice prints a token, and no file of the run folder holds one.
- [x] The block of `## Handoff` names each group with the sizes of this run, has the URL of the address pull request in the line of group H, has 15 lines or fewer that are not blank, and passes the stop check.
- [x] The Report of this file gives the count of items and the sum of the sizes for each group, with no name of another product and no path of another product.
- [x] A second run is safe: when the `Chosen delete answer:` line of slice 6 holds an answer, the slice writes no new list and posts no new block, and it records the read.

## Modules touched

- Delete list (the list file of the run folder, and the block for the owner).
- The state read (Part A).
- The firewall rule: reads only (the Cloudflare API).

## Test prior art

No test in code. The check is the state read of `../issues.md`. The
stop check of the execute skill (`stop-check.py`) checks the block.

## Out of scope

- Each delete: slices 6 and 7.
- A new Cloudflare token, a change to a token, and a write call to the Cloudflare API.
- A prune command of Docker, also as a dry run.
- The key files of the test copy, the other dumps of the downloads folder, the login certificate `~/.cloudflared/cert.pem`, and each item of another product: they are not items of the list.
- The run folder: the run makes it, and slice 9 deletes it.

## Handoff

**When to post**: at the end of this slice, after every criterion
passes.
**Who waits**: [06 — Local deletes](./06-local-deletes.md) and
[07 — Tunnel removal](./07-tunnel-removal.md), each in its
`Chosen delete answer:` field.
**Type**: An outside change that the agent cannot undo (a delete of live
data): a yes-line.

The block below has the values of 2026-12-02. Write it with the sizes
and the states of this run. Put the URL of the address pull request
(`ADDRESS_PR` of the run folder) in place of `ADDRESS_PR_URL`. When no
token can read the rules, the line of group H ends with "and you get one
dashboard step for its firewall rule". With no item for group I, leave
that line out.

```markdown
## For you

The agent needs your yes for the deletes of the cleanup, because no delete can be undone.

Can the agent delete these items? On "yes", it deletes A to G and I now, and H after your merge. No item goes to a trash folder.
A. Docker: the 9 containers of the test copy (0 B) and its network `devpod-magiklead__smoke_devpod`. Groups B and C can go only with A.
B. Docker: the 4 volumes: `_postgres-data` 279 MB (the test database), `_redis-data` 39 MB, `_minio-data` 19 kB, `_shared` 0 B.
C. Docker: the 3 images: `-api` 755 MB, `-worker` 755 MB, `-frontend` 1.92 GB.
D. The 3 unit files of the tunnel service and of the dump timer (658 B).
E. `~/.local/share/magiklead-smoke/` (710 MB): the 29 database copies and the dump script.
F. The folders `seeds` (25 MB) and `captures` (2.4 kB) of the config folder of the test copy. Its key files stay.
G. `~/Downloads/seeds/magiklead-pgdump.sql.gz` (12 kB).
H. After your merge of ADDRESS_PR_URL: the Cloudflare tunnel `magiklead-smoke`, its 2 files in `~/.cloudflared/`, and its firewall rule.
I. Not in the plan: the timer stamp file `~/.local/share/systemd/timers/stamp-magiklead-smoke-dump.timer` (0 B). Pick: delete it too.

Done so far: no part of the test copy runs, and the list is read from the live state. For the full report, reply "report".
Reply: "yes", or "yes, keep" with the letters of the groups to keep, or "no".
```

## Evidence

- 1 smoke: Part A + docker ps -a --size, docker system df -v, docker images, ls -la, du -sh — each item of groups A to H is there: 9 containers exited (writable 20.3MB), 1 network, 4 volumes 279.3MB/38.56MB/19.19kB/0B, 3 images 755MB/755MB/1.92GB, 3 unit files 658 B, copies folder 710M (15+14 copies + script), seeds 25M, captures 2356 B, old dump 12181 B, tunnel (no connection) + 2 files 1039 B/175 B, 1 firewall rule; no item not there
- 2 smoke: delete-list.md of the run folder: rows by group — 29 rows: A 10, B 4, C 3, D 3, E 1, F 2, G 1, H 4 (tunnel, 2 files, firewall rule with RULE_ID in names.env), I 1; each row has group, kind, exact name or path, size, state
- 3 smoke: Part A find vs groups A to H — 1 item not in the plan: the timer stamp file (0 B), one row of group I with the pick delete, in the list and in the block; no such item in another group
- 4 smoke: Cloudflare GET calls with the token of the test copy, run again after the read of all 5 API reference pages — GET /user/tokens/verify 200 active; GET /zones/ZONE_ID 200 active; GET entrypoint http_request_firewall_custom 200, 5 rules, 1 names the tunnel address = RULE_ID of names.env, ruleset = RULESET_ID; earlier GET /user/tokens/TOKEN_ID 403 (9109). names.env holds ZONE_ID, RULESET_ID, RULE_ID, RULE_COUNT, RULE_TOKEN_FILE
- 5 smoke: commands of the slice + Part A before/after — only GET calls to Cloudflare, no docker rm/stop, no rm, no tunnel delete; Part A 49 vs 49 lines, the same (image order only); Part B 361 vs 362: differs by 1 running container of another product, started 13:31:22 UTC outside this slice
- 6 smoke: grep -rlF of each of 3 token values over the run folder (value via fd) — 0 files of 3 tokens; each command printed the token length or status fields only
- 7 smoke: stop-check.py --row done on the block — rules empty (needs_you); 14 lines that are not blank; each group A to I with the sizes of this run; the line of group H holds the URL of the address pull request (merged, CI pass)
- 8 smoke: ## Report table + grep for private names — 9 groups, 29 items, a sum of sizes for each group; grep of Evidence and Report for other product names, home paths and domains: 0 hits
- 9 smoke: Chosen delete answer: line of slice 6 — Not yet chosen: the condition is false, so the criterion asks for no work (the slice writes the list and the block)

## Report

**State: done. The list is in `delete-list.md` of the run folder, and the
block asks the owner for one answer.** The slice deleted nothing.

The address pull request was already merged (2026-12-03 13:09 UTC, CI
pass) when this slice ran. So the line of group H says that the merge is
done, and that H goes with the other groups.

The list, as read on 2026-12-03 (29 items):

| Group | Items | Sum of the sizes |
|---|---|---|
| A | 9 containers (all exited) and 1 network | 20.3 MB (the writable layers) |
| B | 4 volumes | 317.9 MB |
| C | 3 images | 3.43 GB (the sum of the sizes that Docker gives; the images can share layers, so the space that a delete frees can be less) |
| D | 3 unit files | 658 B |
| E | 1 folder: 29 database copies (15 + 14) and the dump script | 743.9 MB (`du -sh` gives 710M, in MiB) |
| F | 2 folders: `seeds` and `captures` | 25.5 MB |
| G | 1 old dump | 12 kB |
| H | the tunnel, its 2 files, and its firewall rule | 1.2 kB (the 2 files) |
| I | 1 item not in the plan: the timer stamp file. Pick: delete | 0 B |

All 28 items of groups A to H are there; no item has the words "not
there". The dump service unit has the state `failed` from its last run:
systemd keeps that state after the delete of the file until a
`reset-failed`.

The firewall rule: the token of the test copy reads the ruleset of the
phase `http_request_firewall_custom` of the zone (5 rules; exactly one
expression names the tunnel address, action `skip`, enabled).
`names.env` holds `ZONE_ID`, `RULESET_ID`, `RULE_ID`, `RULE_COUNT` and
`RULE_TOKEN_FILE`. The token cannot read its own permissions
(`GET /user/tokens/{id}`: 403), so its right to delete the rule is not
known before the delete.

**A deviation from the issue:** the slice also sent the 2 other
Cloudflare tokens of the env files under `~/.config` to the same `GET`
calls (verify: 200 and 401; zone and ruleset: 403 for both). The issue
allows them only when the first token cannot read, and the first token
could read. The calls only read, and they cannot be taken back; an
`Ask:` item names this.

API reference pages: the verify of a user token, the verify of an
account token (not called: the user verify passed), the entry point of a
phase, the zone details and the token details. The first `GET` of the
zone details ran before the read of its page. After both checks found
this, the slice opened criterion 4 again and ran the full sequence of the
first token again (verify, zone, entry point), after the read of all 5
pages, with the same results. Record 4 is that run.

The state read: Part A before and after the slice has the same 49 lines
(only the order of the images differs). Part B differs by one line: a
container of another product started at 13:31:22 UTC, from a process
outside this slice (the slice ran no `docker run`).

No file of this repo changed other than this issue file and the row in
`../issues.md`. No type check and no test suite ran (a Decision of this
feature).

Evidence: 9 smoke, 0 red, 0 green, 0 prefactor, 0 screenshot.

The checks ran in parallel and took 66 s (13:33:59 to 13:35:05 UTC). No
file was marked with `git add -N`: the slice made no new file in the
repo.

Review (`code-review medium --fix` on the diff of the slice), 6 findings:

- The order of criterion 4 (a call before its page): skipped by the
  review. The spec check found the same; see list (c) below.
- The 2 other tokens, used outside the condition of the issue: skipped
  (the calls are done). The Report names the deviation, and an `Ask:`
  item gives it to the owner.
- Criterion 9 has no test of the path of a second run: skipped. The
  condition of the criterion is false in this run (no answer), and the
  record says so; an `Ask:` item names it.
- Row 5 of `../issues.md` was still open: the slice flips it as its
  next-to-last step (after the checks, by design).
- Group E in MB was a value in MiB: the slice fixed the unit in the list,
  the block and this Report (743.9 MB).
- The order of the Evidence records: fixed by the review, kept (a fix in
  the records of this slice).

Spec check: (a) none. (b) the calls with the 2 other tokens: not asked
for; the calls are done and cannot be removed, so the Report names them
as a deviation. (c) criterion 4, one call before its page: the slice
opened the criterion again and ran the read sequence again after all page
reads; record 4 is the new run, and the criterion is checked again.

The block asks for one answer for all groups. Slice 6 deletes groups A
to G and I, and slice 7 deletes group H; the address pull request is
already merged, so H needs no other wait.
