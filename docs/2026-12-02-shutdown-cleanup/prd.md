# Shutdown cleanup

## Problem Statement

The owner shuts down magiklead. He wants no cost of the product, and he
chose a full cleanup.

magiklead never had a production. The lookups of 2026-12-01 found one paid
service, Unipile, and the owner says that he cancelled it. But parts of the
test copy of the product stay on the Z13 and in vendor accounts. The test
copy (the "smoke pod") is a full copy of the app that ran in Docker on the
Z13 for the LinkedIn test.

- One container, one tunnel service and one nightly timer of the test copy
  still run on the Z13. The timer fails each night since 2026-10-25.
- The nightly test of the repo fails each night on GitHub.
- A tunnel and its public address stay in Cloudflare, with a firewall rule
  in the DNS zone of another product.
- About 4.5 GB of data stay on the Z13: the test database, 29 copies of it
  and 3 images. The database and its copies hold data of real people.
- The 17 newest commits of the code are on no branch and on no remote. A
  cleanup of Git can remove them.

## Solution

One cleanup, in this order:

1. Keep the newest code: one local branch, after the "yes" of the owner.
2. Turn off what runs: the container, the two units of the Z13, and the
   nightly test on GitHub. Each of them can be turned on again, so they do
   not wait.
3. Open two pull requests. One removes the tunnel address from its DNS
   zone. One closes magiklead in the release roadmap. The owner merges
   them.
4. Show one list of each item to delete. After one "yes", delete the
   items.
5. After the merge of the address pull request, delete the tunnel, its two
   files and its firewall rule.
6. End with a report: each step, its check and its result.
7. In late December, read the card rows for the proof that the Unipile
   charge stopped.

The code of magiklead stays.

## To review

### The main path

- Story 4: As the owner, I want the mail test container of the test copy stopped, so that no container of magiklead runs on the Z13.
- Story 5: As the owner, I want the tunnel service of the Z13 turned off, so that no program of magiklead starts with the Z13.
- Story 6: As the owner, I want the nightly dump timer of the Z13 turned off, so that no job of magiklead fails each night.
- Story 8: As the owner, I want the nightly test of the magiklead repo turned off on GitHub, so that no run fails each night.
- Story 10: As the owner, I want the tunnel address of the test copy removed from its DNS zone by one pull request on the infrastructure repo, so that the address answers no more.
- Story 19: As the owner, I want one list of each item that the cleanup deletes, with the size that the run reads at that moment, before a delete runs, so that I see what goes.
- Story 21: As the owner, I want the 4 Docker volumes of the test copy deleted, with the test database, so that no data of real people stays in Docker.
- Story 22: As the owner, I want the folder of the 29 database copies deleted from the Z13 (710 MB), so that no copy of the data of real people stays.
- Story 23: As the owner, I want the seed copy of the database and the captured LinkedIn message deleted from the config folder of the test copy, so that no lead data and no message of a real person stay there.
- Story 25: As the owner, I want the 3 images of the test copy deleted (about 3.4 GB), so that the disk space comes back.
- Story 13: As the owner, I want the firewall rule of the tunnel address removed from the zone, so that the zone keeps no rule for a dead address.

### Added by argos

- Story 1: As the owner, I want a local branch `magiklead-smoke-rescue` at commit `9498b94`, made after my yes and before each other step, so that Git cannot remove the 17 newest commits.
- Story 20: As the owner, I want one "yes" of mine to cover that full list, also for the tunnel items that go after my merge, so that I answer one time. (A default of the interview.)
- Story 16: As the owner, I want the Cloudflare tunnel `magiklead-smoke` deleted from the Cloudflare account, so that no tunnel of magiklead stays there. (A default of the interview.)
- Story 17: As the owner, I want the config file and the credentials file of that tunnel deleted from the Z13, so that no file of a dead tunnel stays. (A default of the interview.)
- Story 24: As the owner, I want the old database dump of magiklead deleted from the downloads folder (12 KB, from April), so that no old copy of the data stays. (A default of the interview.)
- Story 14: As the owner, I want the run to delete that firewall rule when a Cloudflare token on the Z13 has the right, and to give me one dashboard step when no token has it, so that the rule goes with the least work for me.
- Story 34: As the owner, I want the agent to read the December rows of the card that paid Unipile, after my next import of those rows, so that I have the proof that the charge stopped. (A default of the interview.)
- Story 33: As the owner, I want one pull request on the private repo of the release roadmap that removes magiklead from the roadmap and closes it in the projects file, so that my goal score counts no delay for a closed product. (A default of the interview.)
- Out of scope: No check of a card that the budget rows do not hold: those rows show Unipile as the only charge of magiklead. (A default of the interview.)
- Out of scope: The GitHub repo stays public and not archived. (A default of the interview.)
- Out of scope: The key files of the test copy and the 3 secrets of the GitHub repo stay. (A default of the interview.)
- Out of scope: The free accounts stay: the Clerk test app, People Data Labs, Hunter, Apollo, and the Google sign-in client. (A default of the interview.)
- Out of scope: No step at Unipile: the 3 webhooks and the linked LinkedIn account there are not checked and not removed.

Smaller lines below: 14 with the mark `[argos]`, 5 with the mark `[path]`.

---

**The build detail starts here. It needs no review.**

## User Stories

1. As the owner, I want a local branch `magiklead-smoke-rescue` at commit `9498b94`, made after my yes and before each other step, so that Git cannot remove the 17 newest commits.
2. [argos] As the owner, I want the rescue branch to stay on the Z13 with no push, so that no code goes to the public repo without my word.
3. [argos] As the owner, I want the run to stop and tell me when commit `9498b94` is no more in the main clone, so that I know of the loss before each other step.
4. As the owner, I want the mail test container of the test copy stopped, so that no container of magiklead runs on the Z13.
5. As the owner, I want the tunnel service of the Z13 turned off, so that no program of magiklead starts with the Z13.
6. As the owner, I want the nightly dump timer of the Z13 turned off, so that no job of magiklead fails each night.
7. [path] As the owner, I want these three turn-offs to run with no wait for me, so that the cleanup starts at once.
8. As the owner, I want the nightly test of the magiklead repo turned off on GitHub, so that no run fails each night.
9. [argos] As the owner, I want the `e2e` workflow turned off by its GitHub setting, also for pull requests, so that one setting turns it on again.
10. As the owner, I want the tunnel address of the test copy removed from its DNS zone by one pull request on the infrastructure repo, so that the address answers no more.
11. [path] As the owner, I want the record to go only at my merge of that pull request, so that the zone does not change without my merge.
12. As the owner, I want that pull request to change the tests and the inventory docs that name the address, its firewall rule and the tunnel, so that the checks of that repo stay green.
13. As the owner, I want the firewall rule of the tunnel address removed from the zone, so that the zone keeps no rule for a dead address.
14. As the owner, I want the run to delete that firewall rule when a Cloudflare token on the Z13 has the right, and to give me one dashboard step when no token has it, so that the rule goes with the least work for me.
15. [argos] As the owner, I want the run to delete only that one rule by its ID, so that the other rules of the zone stay.
16. As the owner, I want the Cloudflare tunnel `magiklead-smoke` deleted from the Cloudflare account, so that no tunnel of magiklead stays there.
17. As the owner, I want the config file and the credentials file of that tunnel deleted from the Z13, so that no file of a dead tunnel stays.
18. As the owner, I want the tunnel deleted only after the record is gone, so that the address never points to a tunnel that does not exist.
19. As the owner, I want one list of each item that the cleanup deletes, with the size that the run reads at that moment, before a delete runs, so that I see what goes.
20. As the owner, I want one "yes" of mine to cover that full list, also for the tunnel items that go after my merge, so that I answer one time.
21. As the owner, I want the 4 Docker volumes of the test copy deleted, with the test database, so that no data of real people stays in Docker.
22. As the owner, I want the folder of the 29 database copies deleted from the Z13 (710 MB), so that no copy of the data of real people stays.
23. As the owner, I want the seed copy of the database and the captured LinkedIn message deleted from the config folder of the test copy, so that no lead data and no message of a real person stay there.
24. As the owner, I want the old database dump of magiklead deleted from the downloads folder (12 KB, from April), so that no old copy of the data stays.
25. As the owner, I want the 3 images of the test copy deleted (about 3.4 GB), so that the disk space comes back.
26. [argos] As the owner, I want the 9 containers of the test copy and its Docker network removed, so that the volumes can go and no container starts again.
27. [argos] As the owner, I want the 3 unit files of the tunnel service and of the dump timer deleted from the Z13, so that no dead unit of magiklead stays.
28. [path] As the owner, I want each delete to be a real delete with no copy in a trash folder, so that the data of real people is gone.
29. [argos] As the owner, I want each Docker item deleted by its exact name, with no prune command, so that the images and the caches of the other products stay.
30. [argos] As the owner, I want the run to delete only the items of the list that my "yes" covered, so that no other item goes.
31. [argos] As the owner, I want the run to stop and ask me when it finds an item of magiklead that this PRD does not list, so that no item goes or stays without my word.
32. [argos] As the owner, I want a check after the cleanup that the dev pods and the tunnels of the other products still run, so that I know that the cleanup broke nothing.
33. As the owner, I want one pull request on the private repo of the release roadmap that removes magiklead from the roadmap and closes it in the projects file, so that my goal score counts no delay for a closed product.
34. As the owner, I want the agent to read the December rows of the card that paid Unipile, after my next import of those rows, so that I have the proof that the charge stopped.
35. [argos] As the owner, I want a report of each Unipile charge after my cancel, if the rows hold one, so that I know that the cancel failed.
36. [path] As the owner, I want an end report with each step, its check and its result, so that I see the end state of each item.
37. [path] As the owner, I want the report to give each change outside the repo with how to undo it, or the words "cannot be undone", so that I know what I can put back.
38. As the owner, I want the run to read the live state before each step and to skip a step that is done, so that a second run is safe.

## Implementation Decisions

### The work units

This work builds no program. Its units are the parts of the cleanup:

- **Code rescue**: one local branch at the newest commit.
- **Turn-off on the Z13**: the container that runs, the tunnel service and
  the dump timer.
- **Nightly test off**: the `e2e` workflow of the repo on GitHub.
- **Address removal**: one pull request on the infrastructure repo.
- **Delete list**: the list of each item to delete, and the one "yes".
- **Local deletes**: the Docker items, the unit files and the data files
  of the Z13.
- **Tunnel removal**: the Cloudflare tunnel, its two files and its
  firewall rule.
- **Roadmap close**: one pull request on the private repo of the release
  roadmap.
- **Unipile proof**: the read of the December card rows.
- **End check**: the state read after the last step, and the report.

### The language

No new program and no new script: each step and each check is a command.
The address pull request uses the languages of the infrastructure repo
(OpenTofu, and Go for its tests), because the language of a repo that
exists wins.

### The items, as read on the Z13 on 2026-12-02

The run reads the live state again before each step. This list is the
state of one day, not the list that the owner approves.

| Where | Item | State |
|---|---|---|
| Docker, project `devpod-magiklead__smoke` | 9 containers: `-api-1`, `-worker-1`, `-frontend-1`, `-postgres-1`, `-redis-1`, `-minio-1`, `-minio-setup-1`, `-stripe-listen-1`, `-mailhog-1` | Only `-mailhog-1` runs. The others are stopped since 2026-10-25 or before. |
| Docker | 1 network: `devpod-magiklead__smoke_devpod` | Exists. |
| Docker | 4 volumes: `_postgres-data` (279 MB, the test database), `_redis-data` (39 MB), `_minio-data` (19 kB), `_shared` (0 B) | Exist. Sizes of 2026-12-01. |
| Docker | 3 images: `-api` (755 MB), `-worker` (755 MB), `-frontend` (1.92 GB) | Exist. |
| systemd user units | `magiklead-smoke-tunnel.service`, `magiklead-smoke-dump.timer`, `magiklead-smoke-dump.service` | The service and the timer are on and active. The pushed code of the repo holds a copy of each unit file. |
| `~/.local/share/magiklead-smoke/` | 15 nightly database copies, 14 copies of August, and the dump script | 710 MB. The pushed code holds a copy of the script. |
| The config folder of the test copy | The folder `seeds` (the seed copy, 25.5 MB, and its manifest) and the folder `captures` (one LinkedIn message, 2.4 kB) | Exist. The key files of the same folder stay. |
| `~/Downloads/seeds/` | `magiklead-pgdump.sql.gz` (12 kB, from April) | Exists. The other dumps of that folder belong to other products and stay. |
| `~/.cloudflared/` | `magiklead-smoke.yml` and the credentials file of the tunnel (a `.json` file with the tunnel ID as its name) | Exist. The login certificate `cert.pem` of the same folder stays. |
| Cloudflare | The tunnel `magiklead-smoke` | 4 live connections. |
| Cloudflare | The record of the tunnel address (the host `magiklead-smoke` on the domain of another product) | Live. The code of the infrastructure repo holds it. The address answers 404. |
| Cloudflare | The firewall rule that lets the Unipile webhooks reach the tunnel address | Made by hand. No code holds it. Live state: not checked. |
| GitHub | The workflow `e2e` of the repo | Active. It runs each night and on pull requests. The last runs failed. |
| Main clone of the repo | Commit `9498b94` (2026-09-29) and the 16 commits before it | The commits exist. No branch, no remote and no reflog holds them. |

### The order

- The rescue branch comes first. A commit in a worktree of the repo uses
  the same Git store as the main clone.
- A turn-off comes before its delete: the container stops before its
  removal, and a unit is turned off before the delete of its file.
- The containers go before the volumes. Docker refuses the delete of a
  volume that a container uses.
- The tunnel service is off before the delete of the tunnel. `cloudflared`
  refuses the delete of a tunnel with live connections (its help text,
  read on 2026-12-02). The run uses no force flag.
- The record goes before the tunnel. The record goes at the merge of the
  address pull request, so the tunnel, its two files and its firewall rule
  wait for that merge.
- The local deletes do not wait for that merge.

### Who does what

| Step | Who | What it waits for |
|---|---|---|
| Rescue branch | The agent | The "yes" of the owner |
| Turn-offs on the Z13 and on GitHub | The agent | Nothing: each one can be turned on again |
| The two pull requests | The agent opens them. The owner merges them. | The checks of each repo |
| Delete list | The agent shows it. The owner answers. | The turn-offs |
| Local deletes | The agent | The "yes" on the list |
| Tunnel and its two files | The agent | The "yes" on the list, and the merge of the address pull request |
| Firewall rule | The agent, when a token on the Z13 has the right. If not, the owner, in the Cloudflare dashboard. | The merge of the address pull request |
| Unipile proof | The agent | The next import of the card rows by the owner |

### The rescue branch

- The branch name is `magiklead-smoke-rescue`. It points at `9498b94`.
- The branch is local. Nothing is pushed: the repo is public.
- The risk today is low but real. The automatic cleanup of Git starts at
  about 6,700 loose objects, and the main clone has 630 (read on
  2026-12-02). A cleanup by hand removes the commits at once.

### The turn-offs

- The run stops the container. It turns off the tunnel service and the
  dump timer with the user service manager, so that they do not start at
  the next start of the Z13.
- The run turns off the `e2e` workflow as a GitHub setting of the repo. No
  code changes. The setting also stops the test on pull requests.

### The address pull request

- It removes the record of the tunnel address and its import entry from
  the stack that holds the zone.
- It changes each test and each inventory doc of that repo that names the
  record, the firewall rule or the tunnel.
- That repo makes a plan on each pull request, and it applies at each
  merge to its main branch. So the record goes at the merge, with no step
  by hand.
- The plan of the pull request must show the delete of one record and no
  other change. What the plan check of that repo asks for a delete: not
  checked. The slice reads its rules first.

### The firewall rule

- The docs of the infrastructure repo say that no token of its code can
  read or write firewall rules. So the code cannot remove the rule.
- The test copy holds one Cloudflare token on the Z13. Its rights: not
  checked. The run reads the rights of the token first. It asks for no
  new token.
- When the token has the right, the run deletes that one rule by its ID.
  It never writes the full rule list of the zone, because such a write
  removes each rule that the list does not hold.
- The Cloudflare page for the delete of one rule: not checked. The slice
  reads it before the call.
- When the token does not have the right, the owner deletes the rule in
  the Cloudflare dashboard. The run gives him the name of the rule and
  where it is.

### The delete list

- The list holds each item that cannot be put back: the 9 containers, the
  network, the 4 volumes, the 3 images, the 3 unit files, the folder of
  the database copies, the folders `seeds` and `captures`, the old dump,
  the tunnel, its 2 files, and the firewall rule when the run deletes it.
- The run reads each item and its size at that moment. An item that is
  not there gets the words "not there" in the list.
- One "yes" covers the list. The run deletes only the items of that list.
- A delete is a real delete. No item goes to a trash folder.
- The run deletes each Docker item by its exact name. It uses no prune
  command.
- The run deletes the two data folders of the config folder of the test
  copy. It does not touch the key files of that folder.

### The roadmap pull request

- It removes the line of magiklead from the queue of the release roadmap.
- It closes magiklead in the projects file, with the date and one line
  that says why.
- The owner merges it.

### The Unipile proof

- The owner imports his card rows by hand, as he does each week.
- The agent then reads the rows of the card that paid Unipile. The proof
  is: no Unipile row after the cancel.
- A Unipile row after the cancel goes into a report to the owner, with
  its date and its amount.

### What must stay as it is

The run changes none of these. The other products use them.

- The login certificate of Cloudflare on the Z13: the tunnels of two
  other products use it.
- The shared proxy container of the dev pod tool, and its network.
- The shared Go cache volumes of the dev pod tool.
- The base images (Postgres, Redis, MinIO, MailHog and the Stripe tool).
- The session setting that keeps the user timers alive.
- The DNS zone and its other firewall rules.

## Testing Decisions

- A good check reads the live state from the outside: the answer of
  Docker, of the service manager, of the tunnel list, of a DNS lookup and
  of GitHub. It does not trust the exit code of a delete command.
- The seam is the state read: one fixed list of read-only commands. The
  run uses it before the first step, before and after each step, and
  after the last step. It is the one seam of this work, and it is not
  code.
- Each work unit has a check. No unit is without one.

| Work unit | Check | The result that passes |
|---|---|---|
| Code rescue | The branches of the main clone that hold `9498b94` | `magiklead-smoke-rescue` |
| Turn-off on the Z13 | The containers that run, and the units and timers of the user, each with the filter `magiklead` | No container runs. No unit is on. |
| Nightly test off | The workflow list of the repo | `e2e` is not active |
| Address removal | The tests and the plan of the pull request. After the merge: a DNS lookup of the address. | The tests pass. The plan shows the delete of one record. The lookup gives no record. |
| Local deletes | The containers, volumes, networks and images of Docker with the filter `magiklead`, and a list of each data path | No line, and "no such file" for each path |
| Tunnel removal | The tunnel list, and a list of the tunnel folder | No tunnel `magiklead-smoke`. The folder holds the login certificate only. |
| Firewall rule | The rule list of the zone, when the token can read it. If not, the word of the owner from the dashboard. | No rule for the tunnel address |
| Roadmap close | The checks of that repo on the pull request | They pass |
| Unipile proof | The December rows of the card | No Unipile row after the cancel |
| End check | The dev pods and the tunnels of the other products, and the shared proxy container | Each one runs as before the cleanup |

- The run records the state of the other products before the first step,
  so that the end check has a state to compare.
- Prior art: the infrastructure repo has Go tests that read its inventory
  docs, and OpenTofu tests for the stack. They name the record today, so
  the pull request must change them.
- A gap that this PRD names: the run cannot read the Unipile account. The
  card rows are the only proof of the cancel.
- A check that cannot run gets a `Not checked:` line in the report, with
  the reason. It is never dropped.

## Out of Scope

- The code stays: the GitHub repo, the main clone with its changes that are not committed, and the 6 worktrees.
- The GitHub repo stays public and not archived.
- The key files of the test copy and the 3 secrets of the GitHub repo stay.
- The free accounts stay: the Clerk test app, People Data Labs, Hunter, Apollo, and the Google sign-in client.
- No step at Unipile: the 3 webhooks and the linked LinkedIn account there are not checked and not removed.
- No check of a card that the budget rows do not hold: those rows show Unipile as the only charge of magiklead.
- [argos] No change to the items that the other products share: the Cloudflare login certificate, the shared proxy container and its network, the shared Go cache volumes, the base images, the session setting that keeps the user timers alive, and the other rules of the zone.
- [argos] No notice to a user: the product has no user other than the owner.
- [argos] No delete of the other dumps in the downloads folder: they belong to other products.
- No new script or tool: each check is a command of the plan.
- No change to the memory files of the agent in this work: that update is a pull request after the cleanup.

## Further Notes

- The facts come from four lookups of 2026-12-01 and from reads of
  2026-12-02: the memory of the agent, the repos, the live state, and the
  budget rows.
- magiklead never had a production: no server, no customer and no live
  Stripe. The domains `magiklead.com` and `magiklead.ai` are not
  registered. `magiklead.io`: not checked.
- The budget rows show Unipile as the only charge that belongs to
  magiklead alone. The rows of the card that paid it end on 2026-11-17, so
  they cannot show the cancel yet.
- The cancel of Unipile is the word of the owner. No repo and no row
  records it.
- No date of this PRD is a hard limit. The risk for the 17 commits has no
  date.
- The mail test container came back at a start of the Z13, but its
  restart policy is "no". The cause is not known. The removal of the
  container ends the question.
- The branch of this PRD starts at a commit of 2026-04-24. The newest
  pushed code of the repo is ahead of it.
