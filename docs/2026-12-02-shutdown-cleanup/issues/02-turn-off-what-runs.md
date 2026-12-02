# 02 — Turn off what runs

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: [01 — Code rescue](./01-code-rescue.md)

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

Four parts of magiklead still run. This slice turns each of them off, with
no wait for the owner, because each one can be turned on again. It deletes
nothing: the deletes are slices 6 and 7.

On the Z13 (read on 2026-12-02):

- The container `devpod-magiklead__smoke-mailhog-1` runs. The other 8
  containers of the test copy are stopped. Stop it with `docker stop`.
  Never use `docker restart` or `docker start` on a container of the test
  copy.
- The user unit `magiklead-smoke-tunnel.service` is on and active. It
  runs `cloudflared` for the tunnel `magiklead-smoke`.
- The user unit `magiklead-smoke-dump.timer` is on and active. Its
  service `magiklead-smoke-dump.service` fails each night since
  2026-10-25.
- Turn off the two units with the user service manager
  (`systemctl --user disable --now`), so that they do not start at the
  next start of the Z13. The unit files stay: slice 6 deletes them.

On GitHub:

- The workflow `e2e` of `jcleira/magiklead` is active. It runs each night
  and on pull requests, and its last runs failed. Turn it off as a GitHub
  setting: `gh workflow disable e2e -R jcleira/magiklead`. No file of the
  repo changes. The setting also stops the runs on pull requests.

## User stories covered

4, 5, 6, 7, 8, 9, 38.

## Acceptance criteria

- [x] A second run is safe: before each turn-off, the slice reads the state of that part, and it skips a turn-off that is already done, with a `smoke` record of the read.
- [x] No container of magiklead runs: `docker ps --filter name=magiklead --format '{{.Names}}'` prints nothing. The 9 containers still exist (`docker ps -a --filter name=magiklead --format '{{.Names}}'` gives 9 lines).
- [x] The tunnel service is off: `systemctl --user is-active magiklead-smoke-tunnel.service` gives `inactive`, and `systemctl --user is-enabled magiklead-smoke-tunnel.service` gives `disabled`.
- [x] The dump timer is off: `systemctl --user is-active magiklead-smoke-dump.timer` gives `inactive`, `systemctl --user is-enabled magiklead-smoke-dump.timer` gives `disabled`, and `systemctl --user list-timers --all --no-legend` has no line with `magiklead`.
- [x] No unit of magiklead is on: no line of `systemctl --user list-units --all --no-legend 'magiklead*'` has the state `active`. The 3 unit files still exist in `~/.config/systemd/user/`.
- [x] The nightly test is off: `gh workflow list -R jcleira/magiklead --all` shows `e2e` with a state that is not `active` (`disabled_manually`).
- [x] The turn-off of `e2e` is a setting only: `git status --short` shows no change under `.github/`, and the slice makes no commit and no pull request for it.
- [x] No turn-off waits for the owner: the slice makes the four turn-offs in one run, and its block is `Nothing now.`
- [x] The parts that must stay did not change: Part B of the state read after the last turn-off gives the same lines as before the first one (`Linger=yes` too). The `smoke` record gives the two line counts and "the same" or "differs", with no name of another product.
- [x] The end list has one `Changed:` item with its `Undo:` for each turn-off: `docker start devpod-magiklead__smoke-mailhog-1`, `systemctl --user enable --now magiklead-smoke-tunnel.service`, `systemctl --user enable --now magiklead-smoke-dump.timer`, and `gh workflow enable e2e -R jcleira/magiklead`.

## Modules touched

- Turn-off on the Z13 (Docker, the user service manager).
- Nightly test off (the GitHub setting of the workflow `e2e`).

## Test prior art

No test in code. The checks are the state read of `../issues.md`: the PRD
names "the containers that run, and the units and timers of the user,
each with the filter `magiklead`" and "the workflow list of the repo".

## Out of scope

- The removal of a container, and the delete of a unit file, a volume, an image or a data file: slice 6.
- The Cloudflare tunnel and its record: slices 4 and 7. The tunnel address answers with an error of Cloudflare after this slice, until the record goes.
- A change to the session setting that keeps the user timers alive (`loginctl` linger), to the shared proxy container, or to a container of another product.
- A change to a workflow file, and each other change to the code of the repo.
- The 3 secrets of the GitHub repo: they stay.

## Evidence

- 1 smoke: state read before each turn-off, first run and a second run of the same code (outputs kept in the run folder as slice02-step1..3.txt and slice02-second-run.txt) — first run: mailhog running, tunnel active enabled, timer active enabled, e2e active -> 4 turn-offs. Second run: skip: already exited; skip: already off (x2); skip: already disabled_manually -> 0 turn-offs
- 2 smoke: docker ps --filter name=magiklead / docker ps -a --filter name=magiklead — running: 0 lines; all: 9 lines; devpod-magiklead__smoke-mailhog-1 exited
- 3 smoke: systemctl --user is-active / is-enabled magiklead-smoke-tunnel.service — inactive disabled
- 4 smoke: systemctl --user is-active / is-enabled magiklead-smoke-dump.timer; list-timers --all — inactive disabled; list-timers lines with magiklead: 0
- 5 smoke: systemctl --user list-units --all --no-legend 'magiklead*'; unit files — lines with state active: 0 (one line: magiklead-smoke-dump.service loaded failed failed); unit files: 3 (dump.service, dump.timer, tunnel.service)
- 6 smoke: gh workflow list -R jcleira/magiklead --all — e2e disabled_manually 293721774
- 7 smoke: git status --short -- .github/, read after the gh workflow disable and before the first edit of this issue file — 0 lines under .github/; 0 lines in the repo at that read; no commit and no pull request
- 8 smoke: the four turn-offs of this run — docker stop, 2x systemctl --user disable --now, gh workflow disable: all in one run, no stop for the owner
- 9 smoke: Part B of the state read: a read of this slice before the first turn-off and one after the last (both kept in the run folder as slice02-partB-*.txt), compared with cmp — 354 lines before, 354 lines after: the same (cmp: no difference; the read before is also the same as baseline.txt; Linger=yes in both)
- 10 smoke: stop-check.py on the last message, --row done — rules: []; end list: 4 Changed items, Undo: docker start devpod-magiklead__smoke-mailhog-1; systemctl --user enable --now magiklead-smoke-tunnel.service; systemctl --user enable --now magiklead-smoke-dump.timer; gh workflow enable e2e -R jcleira/magiklead

## Report

**What changed.** The four parts of magiklead that ran are off. Each
turn-off came after a read of its state, and nothing was deleted:

- `docker stop devpod-magiklead__smoke-mailhog-1`: 0 containers of
  magiklead run, and the 9 containers still exist.
- `systemctl --user disable --now` on `magiklead-smoke-tunnel.service`
  and on `magiklead-smoke-dump.timer`: both are `inactive` and
  `disabled`. The 3 unit files stay. The service
  `magiklead-smoke-dump.service` keeps its `failed` state from before
  the slice. It is not `active`, so criterion 5 passes.
- `gh workflow disable e2e -R jcleira/magiklead`: the state is
  `disabled_manually`. No file of the repo changed.

A second run of the same code read each part again and skipped all
four turn-offs. Part B of the state read is the same before the first
turn-off and after the last (354 lines, `cmp` finds no difference). It
is also the same as `baseline.txt` of slice 1. The Part A and Part B
reads and the output of each step are in the run folder as
`slice02-*.txt`.

**Repo files.** Only this issue file (criteria, Evidence, this report)
and row 2 of `../issues.md`. No new file, so `git add -N` marked
nothing.

**Suite.** The rules of this run forbid a type check and a test suite
of this repo, so §5 steps 1 and 5 ran none. The live reads of the
criteria are the checks.

**Evidence records.** 10 `smoke` (one for each criterion), 0 `red`,
0 `green`, 0 `prefactor`, 0 `screenshot`.

**Review** (`code-review medium --fix` on the diff of the slice). It
found 5 findings, and it fixed none:

1. Record 1 claims a second run, and the run folder kept no output of
   it. Fixed by argos: the outputs of both runs are now in the run
   folder, and the record names them.
2. Record 9 gives only line counts, and the run folder kept no Part B
   read from after. Fixed by argos: both reads are in the run folder,
   and the record names the `cmp` compare and its source.
3. The `Undo:` of the container (`docker start`) conflicts with the
   rule of `## What to build` ("Never use `docker restart` or
   `docker start`"). This text is older than the slice. Skipped: the
   rule binds the agent, and the `Undo:` is for the owner. An `Ask:`
   item gives it to the owner.
4. Record 7 says 0 lines for the full `git status`, which was true
   only before the first edit of this file. Fixed by argos: the record
   says when the read came.
5. Row 2 of `../issues.md` was still `[ ]`. Fixed by §5 step 7.

**Spec check.** No findings: (a) 0, (b) 0, (c) 0.

**Time of the checks.** 17:29:38 to 17:30:49 (about 1 minute 11 s).

**Note.** The Cloudflare tunnel `magiklead-smoke` has no connection
now, so the tunnel address gives a Cloudflare error until slice 7
removes the record. The issue gives this as out of scope.
