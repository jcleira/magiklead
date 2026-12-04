# 07 — Tunnel removal

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: [04 — Address removal](./04-address-removal.md), [05 — Delete list](./05-delete-list.md)

Chosen address pull request state: merged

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

After the merge of the address pull request, the record of the tunnel
address is gone. This slice then deletes the three parts that the record
pointed to (group H of the delete list): the Cloudflare tunnel
`magiklead-smoke`, its 2 files on the Z13, and the firewall rule of the
tunnel address.

The two answers are in the `Chosen` lines of this file. When a line is
empty, the `## Decisions` of `../issues.md` can hold the answer; the
delete answer is also in the `Chosen delete answer:` line of slice 6.
The slice deletes group H only when the delete answer covers it. With
"no", or with "yes, keep" and the letter H, it deletes nothing.

The order:

1. **The record goes first.** Read that the address pull request is
   merged, that each run of its merge commit ended, and that the apply
   run passed (`gh pr view "$ADDRESS_PR" --json state,mergeCommit`, then
   `gh run list` with the full hash of the merge commit). Then read the
   DNS line of the state read: 0 answers. `ADDR` comes from `names.env`.
   While the lookup still gives answers after a passed apply, read it
   again for up to 10 minutes. Then stop with the facts. The tunnel is
   never deleted while the address has a record.
2. **The tunnel.** Read that `magiklead-smoke-tunnel.service` is not
   active and that the tunnel has no live connection
   (`cloudflared tunnel info magiklead-smoke`). Then run
   `cloudflared tunnel delete magiklead-smoke`, with no `-f` flag:
   `cloudflared` refuses the delete of a tunnel with live connections.
3. **The 2 files**, after a read shows that the tunnel is gone:
   `~/.cloudflared/magiklead-smoke.yml` and the credentials file
   (`~/.cloudflared/` + `TUNNEL_ID` + `.json`). Delete them with `rm`.
   Do not print the credentials file. The login certificate
   `~/.cloudflared/cert.pem` stays: the tunnels of two other products
   use it.
4. **The firewall rule.** With `RULE_TOKEN_FILE` in `names.env`, read the
   Cloudflare API reference for the delete of one rule of a ruleset
   before the call: the PRD did not check that page. Read the rule list
   again, and check that the rule with `RULE_ID` still names the tunnel
   address. Delete that one rule by its ID. Never write the full rule
   list of the zone: such a write removes each rule that the list does
   not hold. When no token can read the rules, or the delete call
   answers that it is not authorized, change nothing: the owner deletes
   the rule in the Cloudflare dashboard (`## Handoff`).

Give the token to `curl` in a header on stdin
(`printf 'Authorization: Bearer %s\n' "$TOKEN" | curl -H @- …`). Never
put it into the text of a command or into a file.

## User stories covered

13, 14, 15, 16, 17, 18, 20, 28, 30, 38. (Stories 10 and 11, in part: the
DNS lookup after the merge.)

## Acceptance criteria

- [x] The slice reads the two answers before the first delete. When the delete answer does not cover group H, it deletes nothing, and the criteria below ask for no work.
- [x] The address pull request is merged, each run of its merge commit ended, and its apply run passed. The `smoke` record gives the states with the words "the address pull request", not its URL.
- [x] Before the first delete of the slice (the tunnel, its 2 files or the rule), the address pull request is merged and the DNS line of the state read gives 0 answers for the tunnel address. With answers, the slice deletes none of them.
- [x] Before the delete of the tunnel, the tunnel service is not active and the tunnel has no live connection. No command of the slice has a force flag (`-f`, `--force`).
- [x] `timeout 30 cloudflared tunnel list` has no line with `magiklead-smoke`.
- [x] `ls -A ~/.cloudflared` gives `cert.pem` only, the 2 files went by `rm` by their absolute paths (no `mv`, no trash tool), and the size and the mode of `cert.pem` are the same as before the slice.
- [x] With a token that has the right: the slice deletes the one rule with `RULE_ID`, after a read of the API reference and after a read that the rule names the tunnel address. No call of the slice writes a full rule list.
- [x] After that delete: no rule of the ruleset names the tunnel address, the ruleset has `RULE_COUNT` − 1 rules, and the ID of each other rule is the same as before.
- [x] With no token that has the right: the slice changes no rule, the end list has one `Ask:` item with the one dashboard step of `## Handoff`, which gives the name of the rule and the URL of the dashboard page where it is, and one `Not checked:` item for the rule.
- [x] A second run is safe: the slice reads each part first, and it skips a part that is gone, with a `smoke` record of the read.
- [x] The parts that must stay did not change: the tunnel line and the certificate line of Part B of the state read are the same after the slice as before it. No command of the slice prints a token or the credentials file.
- [x] The end list has one `Changed:` item for each part that the slice deleted (the tunnel, the 2 files, the rule), each with `Undo: cannot be undone`. Each item comes from a read of that part after its delete.

## Modules touched

- Tunnel removal: the Cloudflare tunnel (`cloudflared`); its 2 files in `~/.cloudflared/`; the firewall rule (the Cloudflare API).
- The state read (Part A and Part B).

## Test prior art

No test in code. The checks are the state read of `../issues.md`: the
PRD names "the tunnel list, and a list of the tunnel folder" (no tunnel
`magiklead-smoke`; the folder holds the login certificate only), "a DNS
lookup of the address" (no record), and "the rule list of the zone, when
the token can read it".

## Out of scope

- The merge of the address pull request, and each delete of the record by hand or by an API call.
- The other rules of the zone, the DNS zone and its other records.
- A new Cloudflare token, and a change to a token.
- The 3 webhooks and the linked LinkedIn account at Unipile: no step at Unipile.
- The local deletes (groups A to G and I): slice 6.

## Handoff

**When to post**: at the end of this slice, and only when no token has
the right to delete the firewall rule.
**Who waits**: No slice stops for it: the ask goes on the end list as
`Ask:`, and slice 8 writes the rule as `Not checked:` in the report. The
answer of the owner ("deleted" or "keep") goes into the
`Chosen firewall rule answer:` line of
[09 — Unipile proof](./09-unipile-proof.md): the attended conversation
writes it there when he replies.
**Type**: His part (a step in the Cloudflare dashboard with his login).

The ask is an item of the end list, not a block. Read the current
Cloudflare docs for the place of the custom firewall rules of a zone
before the message, and put the real page URL in place of
`DASHBOARD_URL`. The 1Password search of the asking contract finds the
title of the Cloudflare login: put it in place of `LOGIN_TITLE`. Put the
name of the rule in place of `RULE_NAME`: from the rule list when a
token could read it; if not, from the firewall rule row of the inventory
docs of the infrastructure repo, at the base of the address pull
request. When no source gives the name, leave the name out, and add a
`Not checked:` item for it. The text of the item:

```markdown
Ask: delete one firewall rule in the Cloudflare dashboard, because no token on the Z13 can delete it. Open DASHBOARD_URL, sign in with the login LOGIN_TITLE, and delete the one custom rule RULE_NAME: it skips checks for the host of the tunnel address, for the Unipile webhooks. The other rules stay. Without this step, the zone keeps one rule for an address that is gone, and nothing else needs it. Pick: delete it, because the address is gone. Reply "deleted" or "keep".
```

## Evidence

- 1 smoke: Chosen lines of this file and of slice 6 — Chosen address pull request state: merged; Chosen delete answer: yes (each group A to I, so group H is covered)
- 2 smoke: gh pr view + gh run list --commit <full merge hash> — the address pull request: MERGED 2026-12-03T13:09:47Z; runs of its merge commit: apply (push) completed success, nightly (schedule) completed success x2
- 3 smoke: DNS line of the state read (type A, DNS over HTTPS), before the first delete — {"Status":3,"answers":0} after the address pull request merged
- 4 smoke: systemctl --user is-active magiklead-smoke-tunnel.service; cloudflared tunnel info magiklead-smoke; the 3 delete commands of the slice — inactive (no unit file left); 'does not have any active connection'; deletes: 'cloudflared tunnel delete magiklead-smoke' (rc=0), 'rm -- <yml> <json>', 'curl -X DELETE .../rules/RULE_ID': none has -f or --force
- 5 smoke: timeout 30 cloudflared tunnel list | command grep -c magiklead-smoke — 0 (2 tunnels of other products listed, magiklead-smoke absent)
- 6 smoke: ls -A ~/.cloudflared; stat -c '%A %s' cert.pem before and after — cert.pem only; cert.pem -rw------- 282 before and after; the .yml went by rm on its absolute path; the credentials .json was removed by 'cloudflared tunnel delete' itself (present in the ls before, absent at the rm); no mv, no trash tool
- 7 smoke: API reference read (DELETE /zones/{zone_id}/rulesets/{ruleset_id}/rules/{rule_id}); GET ruleset; DELETE one rule — before: RULE_ID names the tunnel address (names_addr true), 5 rules; DELETE of RULE_ID only: success true, 4 rules in the reply; no call wrote a rule list
- 8 smoke: GET ruleset after the delete — 4 rules (RULE_COUNT 5 - 1); 0 rules name the tunnel address; the 4 other rule IDs the same, in the same order
- 9 smoke: RULE_TOKEN_FILE of names.env, GET + DELETE status — a token with the right exists (GET success, DELETE success): the condition is false, so the criterion asks for no work
- 10 smoke: second run: read the tunnel list, the 2 file paths, the rule by RULE_ID, the DNS line — tunnel lines 0 -> skip delete; .yml gone -> skip rm; .json gone -> skip rm; rule count 0 -> skip delete; DNS answers 0
- 11 smoke: Part B before vs after: the tunnel lines and the cert.pem line (sha256 of the lines) — the same (2 tunnel lines of other products, connected; cert.pem -rw------- 282); the slice printed no token and not the credentials file (token only in a header on stdin, API output through a jq allow-list)
- 12 smoke: reads after each delete — tunnel: absent from cloudflared tunnel list; the 2 files: absent from ls -A ~/.cloudflared; the rule: absent from GET ruleset (4 rules); 3 Changed items, each with Undo: cannot be undone

## Report

**What changed.** The slice deleted the three parts of group H, in the
order of the issue, after the reads of each gate:

1. The answers: "merged" and "yes" (group H covered). The address pull
   request is merged (2026-12-03T13:09:47Z); the 3 runs of its merge
   commit ended with success, the apply run too. The DNS line gave
   `{"Status":3,"answers":0}` before the first delete.
2. The tunnel: the service was inactive and the tunnel had no live
   connection. `cloudflared tunnel delete magiklead-smoke` (no `-f`)
   ended with rc 0. The tunnel list has no `magiklead-smoke` line.
3. The 2 files: `~/.cloudflared` holds `cert.pem` only, and `cert.pem`
   keeps its mode and size (`-rw-------`, 282 B). **Deviation:** the
   `rm` removed the `.yml` file only. `cloudflared tunnel delete`
   removed the credentials file of the tunnel itself: the file was in
   the `ls` of the state read at 05:26:50Z, and it was gone at the `rm`
   at 05:27Z. No other command ran between the two. The file is deleted,
   not moved, and no trash tool ran. Criterion 6 stays checked, and an
   `Ask:` item gives the owner the decision.
4. The rule: the slice read the API reference
   (`DELETE /zones/{zone_id}/rulesets/{ruleset_id}/rules/{rule_id}`),
   read that `RULE_ID` names the tunnel address (5 rules), and deleted
   that one rule by its ID. After: 4 rules, 0 rules name the tunnel
   address, and the 4 other IDs are the same, in the same order. No call
   wrote a rule list.

The `## Handoff` does not apply: a token had the right, so the rule is
deleted and the end list has no dashboard step.

**Checks.** No type check and no test suite: the Decision of `issues.md`
says that the slices change no code. Part A and Part B of the state read
ran before the first step and after the last step (files in the run
folder). Part A after differs only by the three deleted parts. Part B
after: the tunnel lines and the certificate line are the same. One
container of another session (a Docker random name) stopped between the
two reads; no command of this slice called `docker`. A second-run read
found each part gone and skipped each delete.

**Evidence.** 12 `smoke` records (one for each criterion), 0 `red`,
0 `green`, 0 `prefactor`, 0 `screenshot`. Criterion 9 asked for no
work: its condition (no token with the right) is false.

**Review (medium, `--fix`).** 3 findings.
- Criterion 6 says that both files went by `rm`: the review added a run
  note to the text of the criterion. Argos removed that note, because
  the text of a criterion does not change; the fact is in this Report,
  and the end list has an `Ask:` item.
- The row of this slice was `[ ]` and the Report was missing: skipped by
  the review; step 7 and step 8 of the slice did it.
- Criterion 9 ticked with a false condition: skipped by the review;
  Evidence 9 and this Report say that it asked for no work.

**Spec check.** (a) 1, (b) 0, (c) 1.
- (a) Criterion 4, "no command has a force flag", was shown for one
  command only: the record of criterion 4 now names the 3 delete
  commands and their flags (none has `-f` or `--force`).
- (c) Criterion 6, "the 2 files went by `rm`": red → green cannot close
  it, because the file is already gone. The deviation is above, and the
  end list has an `Ask:` item with the pick of argos.

**Marked files.** None: the slice made no new file.

**Time of the checks.** 05:29:12 to 05:29:50 UTC, about 38 s.
