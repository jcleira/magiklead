# Issues — 2026-12-02-shutdown-cleanup

Source: [prd.md](./prd.md)

| Done | # | Title | Blocked by |
|------|---|-------|------------|
| [x]  | 1 | [Code rescue](./issues/01-code-rescue.md) | None |
| [x]  | 2 | [Turn off what runs](./issues/02-turn-off-what-runs.md) | [#1](./issues/01-code-rescue.md) |
| [x]  | 3 | [Roadmap close](./issues/03-roadmap-close.md) | [#1](./issues/01-code-rescue.md) |
| [x]  | 4 | [Address removal](./issues/04-address-removal.md) | [#1](./issues/01-code-rescue.md) |
| [x]  | 5 | [Delete list](./issues/05-delete-list.md) | [#2](./issues/02-turn-off-what-runs.md), [#4](./issues/04-address-removal.md) |
| [x]  | 6 | [Local deletes](./issues/06-local-deletes.md) | [#5](./issues/05-delete-list.md) |
| [x]  | 7 | [Tunnel removal](./issues/07-tunnel-removal.md) | [#4](./issues/04-address-removal.md), [#5](./issues/05-delete-list.md) |
| [ ]  | 8 | [End check and report](./issues/08-end-check-and-report.md) | [#3](./issues/03-roadmap-close.md), [#6](./issues/06-local-deletes.md), [#7](./issues/07-tunnel-removal.md) |
| [ ]  | 9 | [Unipile proof](./issues/09-unipile-proof.md) | [#8](./issues/08-end-check-and-report.md) |

## The words of this feature

This repo is public. No file of this folder, no Evidence record, no commit
message and no pull request of this repo holds a private name: the name of
another repo or product, the domain of another product, a home path, or an
amount, an account name or a card name of the budget. The files use these
words. The run folder holds the real names, and a chat block gives them to
the owner.

- **The owner**: the person who runs the cleanup. **The agent**: the
  session that does a slice.
- **The Z13**: the workstation where each slice runs. Each command of a
  slice is a local command.
- **The test copy**: the full copy of the app that ran in Docker on the
  Z13 (the Docker project `devpod-magiklead__smoke`).
- **The config folder of the test copy**: the folder `magiklead` of the
  dev pod tool under `~/.config`. `CFG_DIR` of the run folder.
- **The tunnel address**: the host `magiklead-smoke` on the domain of
  another product. `ADDR` of the run folder.
- **The infrastructure repo**: the private repo of the owner that holds
  the DNS zones as OpenTofu code. Its worktree is a sibling folder of this
  worktree. `INFRA_DIR` of the run folder.
- **The roadmap repo**: the private repo of the owner that holds the
  release roadmap and the budget tool. Its worktree is a sibling folder of
  this worktree. `ROADMAP_DIR` of the run folder.
- **The address pull request**: the pull request of slice 4 on the
  infrastructure repo. `ADDRESS_PR` of the run folder.
- **The roadmap pull request**: the pull request of slice 3 on the roadmap
  repo. `ROADMAP_PR` of the run folder.

## The run folder

The run folder is `~/.local/state/2026-12-02-shutdown-cleanup/`, outside
each repo, with mode `0700`. Slice 1 makes it, and slice 9 deletes it. It
holds no key, no token and no password. Its files:

- `names.env`: one `KEY=value` line for each real name. A slice reads it
  with `. ~/.local/state/2026-12-02-shutdown-cleanup/names.env`.
- `baseline.txt`: Part B of the state read, from before the first step.
- `delete-list.md`: the list that the "yes" of the owner covers (slice 5).

Slice 1 writes the first five keys. When a key is not there, the slice
that needs it finds the value with the command of this table and adds the
line.

| Key | The value | The command that finds it |
|---|---|---|
| `CFG_DIR` | The config folder of the test copy | `ls -d ~/.config/*/magiklead` |
| `ADDR` | The tunnel address | `awk '/hostname:/ {print $NF; exit}' ~/.cloudflared/magiklead-smoke.yml` |
| `TUNNEL_ID` | The ID of the tunnel | `awk '/^tunnel:/ {print $NF; exit}' ~/.cloudflared/magiklead-smoke.yml` |
| `INFRA_DIR` | The worktree of the infrastructure repo | `dirname "$(dirname "$(dirname "$(command grep -rl --include=main.tf magiklead-smoke ../*/stacks)")")"` |
| `ROADMAP_DIR` | The worktree of the roadmap repo | `dirname "$(dirname "$(ls ../*/telos/RELEASE-ROADMAP.md)")"` |
| `ROADMAP_PR` | The URL of the roadmap pull request | Slice 3 writes it. |
| `ADDRESS_PR` | The URL of the address pull request | Slice 4 writes it. |
| `ZONE_ID` | The ID of the DNS zone of the tunnel address | Slice 5: the local `zone_id` in `imports.tf` of the stack that holds the record. |
| `RULESET_ID`, `RULE_ID`, `RULE_COUNT`, `RULE_TOKEN_FILE` | The firewall rule of the tunnel address, its ruleset, the count of rules in that ruleset, and the env file of the token that can read them (the file name, never the token) | Slice 5 writes them, when a token can read the rules. |

Run the two `../*` commands from the top of this worktree. Write each
path as an absolute path.

## The state read

The state read is one fixed list of read-only commands. It is the one
seam of this work, and it is not code: a slice runs the commands as they
are. A slice runs Part A and Part B before its first step and after its
last step. It runs the lines of Part A that name an item before and after
each step on that item. A step whose result is already there is done: the
slice skips it and records the read.

Two slices have their own order. Slice 1 makes the run folder after the
answer of the owner, so its first read comes after that step and before
the branch; before the answer it runs only its Git reads. Slice 9
deletes the run folder as its last step, so its last read comes before
that delete.

Each command only reads. Load `names.env` first. `command grep` gives
exit 1 when no line matches: that is a result, not an error.

Part A, the items of magiklead:

```sh
docker ps -a --filter name=magiklead --format '{{.Names}}\t{{.State}}'
docker network ls --filter name=magiklead --format '{{.Name}}'
docker volume ls --filter name=magiklead --format '{{.Name}}'
docker images --format '{{.Repository}}:{{.Tag}}\t{{.Size}}' | command grep -i magiklead
systemctl --user list-units --all --no-legend 'magiklead*'
systemctl --user list-unit-files --no-legend 'magiklead*'
find ~ -maxdepth 6 -iname '*magiklead*' -not -path '*/Code/*' -not -path '*/.claude/*' -not -path '*/.cache/*' -not -path '*/.local/share/magiklead-smoke/*'
du -sh ~/.local/share/magiklead-smoke "$CFG_DIR/seeds" "$CFG_DIR/captures" ~/Downloads/seeds/magiklead-pgdump.sql.gz
ls -la ~/.cloudflared/
timeout 30 cloudflared tunnel list
curl -s -m 15 -H 'accept: application/dns-json' "https://cloudflare-dns.com/dns-query?name=${ADDR}&type=A" | jq -c '{Status, answers: ((.Answer // []) | length)}'
gh workflow list -R jcleira/magiklead --all
git branch --contains 9498b94
```

The `find` line is the search for an item that the plan does not list. It
does not look in the code folders, in the folders of the agent tool and
in the cache folder. These paths of its output stay by the plan: the
config folder of the test copy, with its key files.

The record of the tunnel address is proxied, so a lookup of type `A`
gives 2 answers while the record is live (read on 2026-12-02), and 0
answers after its delete. The Z13 has no `dig`.

Part B, the other products and the parts that must stay:

```sh
docker ps --format '{{.Names}}\t{{.State}}' | command grep -v magiklead | sort
docker volume ls --format '{{.Name}}' | command grep -v magiklead | sort
docker network ls --format '{{.Name}}' | command grep -v magiklead | sort
docker images --format '{{.Repository}}:{{.Tag}} {{.ID}}' | command grep -v magiklead | sort
timeout 30 cloudflared tunnel list | awk '$1 ~ /^[0-9a-f-]+$/ && length($1) == 36 {print $2, (NF > 3 ? "connected" : "no connection")}' | command grep -v magiklead
loginctl show-user "$USER" --property=Linger
ls -la ~/.cloudflared/cert.pem | awk '{print $1, $5, $9}'
ls -la "$CFG_DIR" | awk '{print $1, $5, $9}' | command grep '\.env'
ls ~/Downloads/seeds | command grep -v magiklead
```

Part B covers the dev pods of the other products, the shared proxy
container and its network, the shared Go cache volumes, the base images,
the tunnels of the other products, the session setting that keeps the
user timers alive, the login certificate of Cloudflare, the key files of
the test copy and the other dumps of the downloads folder. Its output
names other products: it goes to the run folder and to the chat, never to
a file of this repo. A file of this repo gives only counts, and the words
"the same" or "differs".

## Decisions

- No prefactor: the work builds no program, and each code change of the two pull requests is one entry of a list (the agent, 2026-12-02).
- The slices change no code of this repo. A slice runs no type check and no test suite of this repo, and it starts no dev pod and no container of magiklead: a test database of the product is a Docker item of magiklead, and the cleanup deletes such items. The checks of a slice are the live reads of its criteria. Slices 3 and 4 run the suite of the repo that they change (the agent, 2026-12-02).
- No slice has an `Outage window` line: the services that the cleanup stops belong to a product that is shut down, and they stay off (the agent, 2026-12-02).
- No slice spends money (the agent, 2026-12-02).
- The deletes of slices 6 and 7 are the work of the PRD, and one "yes" of the owner covers them (PRD stories 19 and 20). The slices run them: no hook of the Z13 refuses a Docker delete, a file delete, a `cloudflared` delete or a Cloudflare API call in a headless run (hooks read on 2026-12-02) (the agent, 2026-12-02).
- The roadmap pull request also moves each later row of the release queue one cadence (30 days) earlier: a test of that repo needs the rows about 30 days apart, and the owner can change the dates at the review (the agent, 2026-12-02; shown to jcleira on 2026-12-02, no objection).
- The timer stamp file `~/.local/share/systemd/timers/stamp-magiklead-smoke-dump.timer` (0 B, read on 2026-12-02) is an item that the PRD does not list. The delete list of slice 5 shows it on its own line, with the pick "delete" (the agent, 2026-12-02; shown to jcleira on 2026-12-02, no objection).
- The real names stay in the run folder, outside the repo, and slice 9 deletes that folder. The run folder is not an item of the delete list: the run makes it (the agent, 2026-12-02; shown to jcleira on 2026-12-02, no objection).
- The Unipile proof needs card rows that pass the next charge day by 7 days. A row dated after 2026-12-01, the day of the owner's word of the cancel, is a charge after the cancel. A run before those rows exist stops at slice 9 with nothing to do for the owner (the agent, 2026-12-02; shown to jcleira on 2026-12-02, no objection).
- This repo gets one pull request, with the docs of this folder only. Slice 9 opens it (the agent, 2026-12-02; shown to jcleira on 2026-12-02, no objection).
- The end report is the file `report.md` of this folder (the agent, 2026-12-02).
- jcleira approved the breakdown of 9 slices as printed: "yes" (jcleira, 2026-12-02).
- Delete list: "yes", each group A to I, the timer stamp file too ("yes delete everything", jcleira, 2026-12-04).
- Address removal: the address pull request is merged ("merged", jcleira, 2026-12-03).
