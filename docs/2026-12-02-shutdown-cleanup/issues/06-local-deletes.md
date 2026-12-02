# 06 — Local deletes

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: [05 — Delete list](./05-delete-list.md)

Chosen delete answer: Not yet chosen. One of: yes; "yes, keep" with the letters of the groups to keep; no.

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

- [ ] The slice reads the answer and `delete-list.md` before the first delete. With an empty answer, it stops and asks, and deletes nothing. With "no", it deletes nothing, and the criteria below ask for no work.
- [ ] The slice deletes only items that `delete-list.md` holds and that the answer covers. When Part A of the state read shows an item of magiklead that the list does not hold, the slice does not delete it: it stops, and its block asks the owner about that item.
- [ ] When the answer covers group A: `docker ps -a --filter name=magiklead --format '{{.Names}}'` and `docker network ls --filter name=magiklead --format '{{.Name}}'` print nothing.
- [ ] When the answer covers groups A and B: `docker volume ls --filter name=magiklead --format '{{.Name}}'` prints nothing.
- [ ] When the answer covers groups A and C: `docker images` has no line with `magiklead`.
- [ ] When the answer covers group D: `systemctl --user list-unit-files --no-legend 'magiklead*'` and `systemctl --user list-units --all --no-legend 'magiklead*'` print no line, and `find ~/.config/systemd/user -name '*magiklead*'` prints nothing (the 3 unit files and their 2 links are gone).
- [ ] For each of the groups E, F, G and I that the answer covers: `ls` of each path gives "No such file or directory": `~/.local/share/magiklead-smoke`, the folders `seeds` and `captures` of the config folder of the test copy, `~/Downloads/seeds/magiklead-pgdump.sql.gz`, and each path of group I.
- [ ] Each delete is a real delete by an exact name: the commands of the slice hold no `prune`, no `compose down`, no force flag (`-f`, `--force`), no `mv` of an item, and no trash tool.
- [ ] A second run is safe: for each item, the slice reads the state first, and it skips an item that is gone, with a `smoke` record of the read.
- [ ] The parts that must stay did not change: Part B of the state read after the last delete gives the same lines as before the first one (the key files of the test copy, the other dumps of the downloads folder, the base images, the shared volumes, the shared proxy container and its network, and the containers of the other products). The `smoke` record gives the line counts and "the same" or "differs".
- [ ] The end list has one `Changed:` item for each group that the slice deleted, with `Undo: cannot be undone`. For group D and for the dump script, the item adds that the pushed code of the repo holds a copy.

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
