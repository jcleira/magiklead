# 06 — Local deletes

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: [05 — Delete list](./05-delete-list.md)

Chosen delete answer: yes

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

After the "yes" of the owner on the delete list, this slice deletes the
parts of the test copy that are on the Z13: its Docker items, its unit
files and its data files. The test database and its copies hold data of
real people, so each delete is a real delete. These deletes do not wait
for the merge of the address pull request.

The answer is in the `Chosen delete answer:` line of this file. When the
line is empty, the `## Decisions` of `../issues.md` or the Report of
slice 5 can hold it. The list is `delete-list.md` of the run folder. The
slice deletes only the items of groups A to G and I of that list that the
answer covers. With "yes, keep" and letters, it does not touch the groups
of those letters. With "no", it deletes nothing.

The rules of each delete:

- Read the item before its delete (the state read). An item that is
  already gone is done: skip it and record the read.
- A turn-off comes before its delete. When a container of the test copy
  runs again, stop it with `docker stop` first. Before the delete of a
  unit file, read that its unit is not active and not enabled; when it
  is, turn it off with `systemctl --user disable --now` first.
- The order for Docker: the 9 containers, then the network, then the 4
  volumes, then the 3 images. Docker refuses the delete of a volume that
  a container uses, and of an image that a container uses. So groups B
  and C go only when group A goes too: with group A kept, the slice
  keeps the volumes and the images, and the end list says so.
- Delete each Docker item by its exact name: `docker rm`,
  `docker network rm`, `docker volume rm`, `docker rmi`. Use no prune
  command, no force flag (`-f`, `--force`), and no
  `docker compose down`.
- Delete each file and folder with `rm`, by its absolute path, from a
  working folder that is not inside it. No `mv`, and no trash tool.
- After the delete of the 3 unit files, run
  `systemctl --user daemon-reload` and
  `systemctl --user reset-failed 'magiklead*'`, so that no dead unit
  stays in the list of the service manager.
- In the config folder of the test copy, delete only the folders `seeds`
  and `captures`. Do not open, change or delete a key file (`.env*`).
- In `~/Downloads/seeds/`, delete only `magiklead-pgdump.sql.gz`.

## User stories covered

21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 38.

## Acceptance criteria

- [x] The slice reads the answer and `delete-list.md` before the first delete. With an empty answer, it stops and asks, and deletes nothing. With "no", it deletes nothing, and the criteria below ask for no work.
- [x] The slice deletes only items that `delete-list.md` holds and that the answer covers. When Part A of the state read shows an item of magiklead that the list does not hold, the slice does not delete it: it stops, and its block asks the owner about that item.
- [x] When the answer covers group A: `docker ps -a --filter name=magiklead --format '{{.Names}}'` and `docker network ls --filter name=magiklead --format '{{.Name}}'` print nothing.
- [x] When the answer covers groups A and B: `docker volume ls --filter name=magiklead --format '{{.Name}}'` prints nothing.
- [x] When the answer covers groups A and C: `docker images` has no line with `magiklead`.
- [x] When the answer covers group D: `systemctl --user list-unit-files --no-legend 'magiklead*'` and `systemctl --user list-units --all --no-legend 'magiklead*'` print no line, and `find ~/.config/systemd/user -name '*magiklead*'` prints nothing (the 3 unit files and their 2 links are gone).
- [x] For each of the groups E, F, G and I that the answer covers: `ls` of each path gives "No such file or directory": `~/.local/share/magiklead-smoke`, the folders `seeds` and `captures` of the config folder of the test copy, `~/Downloads/seeds/magiklead-pgdump.sql.gz`, and each path of group I.
- [x] Each delete is a real delete by an exact name: the commands of the slice hold no `prune`, no `compose down`, no force flag (`-f`, `--force`), no `mv` of an item, and no trash tool.
- [x] A second run is safe: for each item, the slice reads the state first, and it skips an item that is gone, with a `smoke` record of the read.
- [x] The parts that must stay did not change: Part B of the state read after the last delete gives the same lines as before the first one (the key files of the test copy, the other dumps of the downloads folder, the base images, the shared volumes, the shared proxy container and its network, and the containers of the other products). The `smoke` record gives the line counts and "the same" or "differs".
- [x] The end list has one `Changed:` item for each group that the slice deleted, with `Undo: cannot be undone`. For group D and for the dump script, the item adds that the pushed code of the repo holds a copy.

## Modules touched

- Local deletes: the Docker items; the unit files of the user service manager; the data files of the Z13.
- The state read (Part A and Part B).

## Test prior art

No test in code. The check is the state read of `../issues.md`: the PRD
names "the containers, volumes, networks and images of Docker with the
filter `magiklead`, and a list of each data path", with the result "no
line, and 'no such file' for each path".

## Out of scope

- The Cloudflare tunnel, its 2 files in `~/.cloudflared/` and the firewall rule (group H): slice 7.
- The key files of the test copy, the config folder itself, and the other dumps of the downloads folder: they stay.
- The base images (Postgres, Redis, MinIO, MailHog and the Stripe tool), the shared Go cache volumes, the shared proxy container and its network: they stay.
- The session setting that keeps the user timers alive: it stays.
- The code: the main clone, the 6 worktrees and the rescue branch stay.
- The run folder: slice 9 deletes it.

## Evidence

- 1 smoke: Chosen delete answer line + delete-list.md of the run folder, read before the first delete — answer: yes (Decision of the owner, 2026-12-04); list: 25 items of groups A to G and I, 4 items of group H for the tunnel slice
- 2 smoke: Part A of the state read before the first delete — each item of magiklead that Part A shows is on the list; the config folder of the test copy stays by the plan; no item outside the list; 25 deletes, each a line of the list
- 3 smoke: docker ps -a --filter name=magiklead; docker network ls --filter name=magiklead — 0 lines and 0 lines (9 containers and 1 network removed)
- 4 smoke: docker volume ls --filter name=magiklead — 0 lines (4 volumes removed)
- 5 smoke: docker images | grep -c magiklead — 0 (3 images removed; their 3 image IDs: docker image inspect fails)
- 6 smoke: systemctl --user list-unit-files / list-units --all 'magiklead*'; find ~/.config/systemd/user -name '*magiklead*' — 0, 0 and 0 lines; units inactive and not enabled before the delete; 2 links already gone; daemon-reload rc=0, reset-failed rc=0
- 7 smoke: ls of the 5 paths of groups E, F, G and I — No such file or directory, for each of the 5 paths
- 8 smoke: the delete commands of the slice — docker rm, docker network rm, docker volume rm, docker rmi, rm, rm -r, each by exact name or absolute path, from a working folder outside each item; no prune, no compose down, no -f or --force, no mv, no trash tool
- 9 smoke: second run: read of each of the 25 items — 25 of 25 gone, skip; 0 deletes
- 10 smoke: Part B of the state read, before the first delete and after the last — 396 lines and 396 lines: the same (the timestamp of the cloudflared version warning excluded); the key files of the test copy: 6 lines, there
- 11 smoke: stop check of the last message (end list) — end done, rules []; 8 Changed items, one each for groups A, B, C, D, E, F, G and I, each with Undo: cannot be undone; D and E name the copy in the pushed code (devpod/smoke/)

## Report

**What changed.** No code. The slice deleted 25 items of the test copy on
the Z13, each by its exact name, in the order of the issue:

| Group | Items | Size |
|---|---|---|
| A | 9 containers (all `exited`, so no `docker stop`) and 1 network | 20 MB (container layers) |
| B | 4 volumes, the test database too | 318 MB |
| C | 3 images (their 3 image IDs are gone, not only the tags) | 3.4 GB |
| D | 3 unit files; then `daemon-reload` and `reset-failed` | 658 B |
| E | the folder of the database copies, with the dump script | 710 MB |
| F | the folders `seeds` and `captures` of the config folder of the test copy | 25 MB |
| G | the old dump in the downloads folder | 12 kB |
| I | the timer stamp file | 0 B |

The answer was "yes" (the `Chosen delete answer:` line, from the Decision of
the owner of 2026-12-04), so the slice kept no group. Group H stays for the
tunnel slice.

**The state read.** Part A before the first delete showed only items of the
list, and the config folder of the test copy, which stays by the plan. The
units were not active and not enabled before the delete: the tunnel service
and the timer were `disabled`/`inactive`, the dump service `static` with its
last run `failed`. The 2 links of the units were already gone (slice 2).
Part A after the last delete shows no Docker item, no unit and no data path of
magiklead. The rest of Part A is group H (the tunnel, its 2 files) and the
rescue branch: they stay for later slices.

**Part B.** 396 lines before the first delete and 396 lines after the last:
the same, with one line left out of the compare. That line is the
`cloudflared` warning about its own version, which holds the time of the run.
It is not a part that must stay. Part B differs from the read of slice 5 by
the containers, volumes, networks and images of a dev pod of another product
that started between the two slices; this slice did not touch them.

**Second run.** A read of each of the 25 items after the deletes: 25 of 25
gone, 0 deletes.

**Checks.** No type check and no test suite, by the Decision of this run (no
code changes). Evidence records: 11 `smoke`, 0 `red`, 0 `green`, 0
`prefactor`, 0 `screenshot`.

**Review** (`code-review medium --fix` on the diff of the slice): 2 nits, no
fix applied, no file changed.
- Record 10 leaves out one line of Part B and the Report did not say so:
  done, this Report names the line (above).
- The row was `[ ]` and the Report was missing while all criteria were `[x]`:
  done, the slice flipped the row and wrote this Report as its last steps.

**Spec check:** list (a) none, list (c) none. List (b), 2 findings, both
kept:
- The answer lines of the tunnel slice in its issue file, and the Decision
  line about the merge of the address pull request in `../issues.md`: these
  edits were in the tree before this slice started (the answers of the owner,
  written by the run). The slice kept them as the base and did not change
  them.

**Marked files:** none (the slice made no file in the repo).

**Time of the checks:** 1 min 29 s (06:24:29 to 06:25:58 CET).

**Surprises:** none against the plan. The 2 unit links were already gone, as
the issue expects after slice 2. The pushed code holds the unit files and the
dump script in `devpod/smoke/` (read on the branches of GitHub, not compared
byte by byte with the deleted files).
