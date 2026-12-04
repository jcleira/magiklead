# Report — shutdown cleanup

The end check read the live state on the Z13 on 2026-12-04 at 05:31 UTC
(Part A and Part B of the state read of `issues.md`), after the tunnel
removal. This report uses the words of `issues.md`. The run folder holds
the full output of each read.

## 1. The work units

| Work unit | The step | Its check | The result in the end check |
|---|---|---|---|
| Code rescue | A local branch `magiklead-smoke-rescue` at commit `9498b94`, after the "yes" of the owner. | The branches of the main clone that hold `9498b94`. | Pass. `git branch --contains 9498b94` gives `magiklead-smoke-rescue` only. The branch is at `9498b94e54d1…`, 0 commits are on no branch, and `git ls-remote --heads origin magiklead-smoke-rescue` gives no line: the branch is local only. |
| Turn-off on the Z13 | Stop the container that ran, and turn off the tunnel service and the dump timer. | The containers that run, and the units and timers of the user, with the filter `magiklead`. | Pass. No container of magiklead exists, and no unit of magiklead exists (the local deletes removed them after the turn-off). |
| Nightly test off | Turn off the workflow `e2e` of the repo on GitHub. | The workflow list of the repo. | Pass. `e2e` is `disabled_manually`. |
| Address removal | The address pull request removes the DNS record of the tunnel address. The owner merged it, and its apply run deleted the record. | The tests and the plan of the pull request, then a DNS lookup of the address. | Pass. The address pull request is `MERGED` (2026-12-03 13:09:47 UTC), and each of its 11 checks passes. The DNS lookup gives `{"Status":3,"answers":0}`: no record. |
| Delete list | The list of each item to delete, and the one "yes" of the owner. | The list against the live state, and the answer. | Pass. The list held 29 items in 9 groups. The owner answered "yes delete everything" on 2026-12-04. Part A now shows no item of the list. |
| Local deletes | Delete the Docker items, the unit files and the data files of the test copy. | Docker with the filter `magiklead`, and a list of each data path. | Pass. Docker gives no container, network, volume or image of magiklead. Each of the 4 data paths gives "No such file or directory". |
| Tunnel removal | Delete the Cloudflare tunnel, its 2 files and its firewall rule. | The tunnel list, a list of the tunnel folder, and the rule list of the zone. | Pass. The tunnel list has no tunnel `magiklead-smoke`. The tunnel folder holds `cert.pem` only. The zone has 4 rules (5 − 1), and no rule names the tunnel address. |
| Roadmap close | The roadmap pull request removes the queue row of magiklead and sets the status "closed". | The checks of that repo on the pull request. | Pass. The checks pass (`pytest`: pass). The roadmap pull request is `OPEN`, not merged: the merge is a step of the owner. |
| Unipile proof | Read the card rows of December. | No Unipile row after the cancel. | Not checked. See part 3. |
| End check | The state read after the last step, and this report. | The dev pods and the tunnels of the other products, and the shared proxy container. | Pass. Each dev pod container that ran before the cleanup runs now. The 2 tunnels of the other products are the same, each with a connection. The shared proxy container runs. |

### The end state of each item

| Item (the table "The items" of the PRD) | End state | The read |
|---|---|---|
| The 9 containers of the test copy | Gone | `docker ps -a --filter name=magiklead`: no line |
| The network of the test copy | Gone | `docker network ls --filter name=magiklead`: no line |
| The 4 volumes of the test copy | Gone | `docker volume ls --filter name=magiklead`: no line |
| The 3 images of the test copy | Gone | `docker images` with `grep -i magiklead`: no line |
| The 3 user units (tunnel service, dump timer, dump service) | Gone | `systemctl --user list-units --all` and `list-unit-files`: no line |
| The folder of the database copies, with the dump script | Gone | `du -sh`: "No such file or directory" |
| The folders `seeds` and `captures` of the config folder of the test copy | Gone | `du -sh`: "No such file or directory" for each |
| The old dump in the downloads folder | Gone | `du -sh`: "No such file or directory" |
| The 2 files of the tunnel in the tunnel folder | Gone | `ls -la` of the tunnel folder: `cert.pem` only |
| The Cloudflare tunnel `magiklead-smoke` | Gone | `cloudflared tunnel list`: 2 tunnels, none of magiklead |
| The record of the tunnel address | Gone | DNS over HTTPS, type `A`: `Status` 3, 0 answers |
| The firewall rule of the tunnel address | Gone | `GET` of the ruleset: 4 rules, 0 name the tunnel address |
| The workflow `e2e` of the repo | Off | `gh workflow list --all`: `disabled_manually` |
| Commit `9498b94` and the 16 commits before it | Stays, on the local branch | `git branch --contains 9498b94`: `magiklead-smoke-rescue` |
| The timer stamp file (not in the PRD, group I of the delete list) | Gone | The `find` of Part A: no line |

The `find` of Part A (the search for an item that the plan does not list)
gives one path: the config folder of the test copy, which stays by the
plan, with its key files. No other item of magiklead is there.

## 2. The changes outside the repo

Each change, from the reports of the slices, with its read in the end
check:

| Change | The end check | How to undo it |
|---|---|---|
| The run folder, with `names.env`, `baseline.txt`, the delete list and the read files of each slice. | It exists, mode `0700`. | Delete the run folder. The last slice of this feature deletes it. |
| The local branch `magiklead-smoke-rescue` at `9498b94`. | It exists, on no remote. | `git branch -D magiklead-smoke-rescue`. The 17 commits are then on no branch again. |
| The stop of the container `devpod-magiklead__smoke-mailhog-1`. | The container is gone (local deletes). | Cannot be undone: the container is deleted. |
| The turn-off (`disable --now`) of the tunnel service and the dump timer. | The units are gone (local deletes). | Cannot be undone: the unit files are deleted. The pushed code of the repo holds a copy of each unit file. |
| The turn-off of the workflow `e2e`. | `disabled_manually`. | `gh workflow enable e2e -R jcleira/magiklead`. |
| The roadmap pull request and its pushed branch. | `OPEN`, checks pass. | `gh pr close --delete-branch` with the URL of the roadmap pull request (`ROADMAP_PR` of the run folder while it exists, else the chat of the run). |
| The address pull request and its pushed branch. The owner merged it, and its apply run deleted the record of the tunnel address. The same apply also added one Postgres extension to the scratch database of one other stack, from code that held it since 2026-10-13. | `MERGED`. The record is gone. | The record: a revert pull request on the infrastructure repo. Its apply makes the record again. The Postgres extension: the revert does not remove it, because the code of the other stack held it before this run. To remove it, remove it from the code of that stack, in its own pull request. |
| The `GET` calls of the delete list to Cloudflare, also with 2 other tokens of the config files. | Read calls only. | No change to undo. |
| The local deletes: 9 containers, 1 network, 4 volumes (the test database too), 3 images, 3 unit files, the folder of the database copies, the folders `seeds` and `captures`, the old dump and the timer stamp file. | Each one is gone. | Cannot be undone. The pushed code holds the unit files and the dump script. The data has no other copy. |
| The tunnel removal: the tunnel, its 2 files and its firewall rule. | Each one is gone. `cloudflared tunnel delete` removed the credentials file itself, not the `rm` of the slice (the deviation of the tunnel removal). | Cannot be undone. A new tunnel and a new rule can be made, with new IDs. |

The end check itself changed nothing outside the repo. Its changes are
this file and the criteria and Evidence of its issue file.

## 3. The checks that cannot run

- Not checked: the Unipile proof. The card rows of December do not reach
  the proof date yet (7 days after the next charge day). The Unipile
  proof slice reads the rows and replaces this line.
- Not checked: the cause of the Part B lines that differ from
  `baseline.txt`. All of them belong to other products. No test of this
  run shows a cause. The times and the states went to the owner in the
  chat. Probably the owner started and stopped dev pods of other products
  in other sessions: the new items have the times of 2026-12-02 21:15 UTC
  to 2026-12-04 05:26 UTC, and no command of the cleanup names them. The
  2 gone networks are in each read up to 2026-12-03 13:32 UTC, and in no
  read from 2026-12-04 05:22 UTC, before the first local delete; the log
  of the local deletes names neither.
- Not checked: a byte compare of the deleted unit files and the deleted
  dump script with their copies in the pushed code. The deletes came
  first, so no compare can run now.

The compare of Part B with `baseline.txt`, in counts:

| Part B line | Before | After | Result |
|---|---|---|---|
| Containers that run | 40 | 51 | Differs: 11 new; each of the 40 still runs |
| Volumes | 167 | 198 | Differs: 31 new, 0 gone |
| Networks | 30 | 30 | Differs: 2 new, 2 gone; the shared proxy network is the same |
| Images | 103 | 107 | Differs: 4 new, 0 gone; the 10 base images are the same |
| Tunnels of the other products | 2 connected | 2 connected | The same |
| `Linger=yes` | 1 | 1 | The same |
| `cert.pem` | `-rw-------`, 282 B | `-rw-------`, 282 B | The same |
| Key files of the test copy | 6 | 6 | The same |
| Other dumps of the downloads folder | 4 | 4 | The same |

## 4. The parts that stay by the plan

Each one was read in the end check, and each one is there:

- The login certificate of Cloudflare (`cert.pem`, `-rw-------`, 282 B).
- The shared proxy container (running) and its network.
- The 2 shared Go cache volumes of the dev pod tool.
- The base images: Postgres, Redis, MinIO, MailHog and the Stripe tool
  (10 lines, the same as before).
- The session setting that keeps the user timers alive (`Linger=yes`).
- The other rules of the zone: 4 rules, the same IDs as after the
  tunnel removal.
- The config folder of the test copy, with its 6 key files.
- The other dumps of the downloads folder (4).
- The main clone and its 8 worktrees (`git worktree list`: each folder
  exists, none is prunable or locked).
- The GitHub repo `jcleira/magiklead`: public, not archived, with its 3
  secrets (`gh secret list`).
- The local branch `magiklead-smoke-rescue`, on no remote.
