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

- [ ] A second run is safe: before each turn-off, the slice reads the state of that part, and it skips a turn-off that is already done, with a `smoke` record of the read.
- [ ] No container of magiklead runs: `docker ps --filter name=magiklead --format '{{.Names}}'` prints nothing. The 9 containers still exist (`docker ps -a --filter name=magiklead --format '{{.Names}}'` gives 9 lines).
- [ ] The tunnel service is off: `systemctl --user is-active magiklead-smoke-tunnel.service` gives `inactive`, and `systemctl --user is-enabled magiklead-smoke-tunnel.service` gives `disabled`.
- [ ] The dump timer is off: `systemctl --user is-active magiklead-smoke-dump.timer` gives `inactive`, `systemctl --user is-enabled magiklead-smoke-dump.timer` gives `disabled`, and `systemctl --user list-timers --all --no-legend` has no line with `magiklead`.
- [ ] No unit of magiklead is on: no line of `systemctl --user list-units --all --no-legend 'magiklead*'` has the state `active`. The 3 unit files still exist in `~/.config/systemd/user/`.
- [ ] The nightly test is off: `gh workflow list -R jcleira/magiklead --all` shows `e2e` with a state that is not `active` (`disabled_manually`).
- [ ] The turn-off of `e2e` is a setting only: `git status --short` shows no change under `.github/`, and the slice makes no commit and no pull request for it.
- [ ] No turn-off waits for the owner: the slice makes the four turn-offs in one run, and its block is `Nothing now.`
- [ ] The parts that must stay did not change: Part B of the state read after the last turn-off gives the same lines as before the first one (`Linger=yes` too). The `smoke` record gives the two line counts and "the same" or "differs", with no name of another product.
- [ ] The end list has one `Changed:` item with its `Undo:` for each turn-off: `docker start devpod-magiklead__smoke-mailhog-1`, `systemctl --user enable --now magiklead-smoke-tunnel.service`, `systemctl --user enable --now magiklead-smoke-dump.timer`, and `gh workflow enable e2e -R jcleira/magiklead`.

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
