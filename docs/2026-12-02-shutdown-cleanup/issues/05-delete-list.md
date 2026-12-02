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

- [ ] The slice reads each item of groups A to H and its size in this run, with Part A of the state read, `docker ps -a --size`, `docker system df -v`, `docker images`, `ls -la` and `du -sh`. An item that is not there has the words "not there" in the list.
- [ ] `delete-list.md` of the run folder has one line for each item that cannot be put back: the 9 containers, the network, the 4 volumes, the 3 images, the 3 unit files, the folder of the database copies, the folders `seeds` and `captures`, the old dump, the tunnel, its 2 files, and the firewall rule when a token can read the rules (`RULE_ID` in `names.env`). Each line has the group letter, the exact name or path, the size and the state.
- [ ] Each item of magiklead that Part A finds and that the plan does not list is a line of group I in `delete-list.md` and in the block, with the pick of the agent. The slice does not put such an item into another group.
- [ ] The slice reads what a Cloudflare token on the Z13 can do with the rules of the zone, after a read of the API reference for each call. With a token that can read: `names.env` holds `ZONE_ID`, `RULESET_ID`, `RULE_ID`, `RULE_COUNT` and `RULE_TOKEN_FILE`. With no such token: the `smoke` record says so, with the status of each call.
- [ ] The slice makes no call that writes: no Cloudflare call other than a `GET`, no `docker` command that removes or stops, no `rm`, and no `cloudflared tunnel delete`. Part A of the state read after the slice gives the same lines as before it.
- [ ] No command of the slice prints a token, and no file of the run folder holds one.
- [ ] The block of `## Handoff` names each group with the sizes of this run, has the URL of the address pull request in the line of group H, has 15 lines or fewer that are not blank, and passes the stop check.
- [ ] The Report of this file gives the count of items and the sum of the sizes for each group, with no name of another product and no path of another product.
- [ ] A second run is safe: when the `Chosen delete answer:` line of slice 6 holds an answer, the slice writes no new list and posts no new block, and it records the read.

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
