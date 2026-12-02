# 07 — Tunnel removal

**Source PRD**: [../prd.md](../prd.md)
**Blocked by**: [04 — Address removal](./04-address-removal.md), [05 — Delete list](./05-delete-list.md)

Chosen address pull request state: Not yet chosen. One of: merged.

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

- [ ] The slice reads the two answers before the first delete. When the delete answer does not cover group H, it deletes nothing, and the criteria below ask for no work.
- [ ] The address pull request is merged, each run of its merge commit ended, and its apply run passed. The `smoke` record gives the states with the words "the address pull request", not its URL.
- [ ] Before the first delete of the slice (the tunnel, its 2 files or the rule), the address pull request is merged and the DNS line of the state read gives 0 answers for the tunnel address. With answers, the slice deletes none of them.
- [ ] Before the delete of the tunnel, the tunnel service is not active and the tunnel has no live connection. No command of the slice has a force flag (`-f`, `--force`).
- [ ] `timeout 30 cloudflared tunnel list` has no line with `magiklead-smoke`.
- [ ] `ls -A ~/.cloudflared` gives `cert.pem` only, the 2 files went by `rm` by their absolute paths (no `mv`, no trash tool), and the size and the mode of `cert.pem` are the same as before the slice.
- [ ] With a token that has the right: the slice deletes the one rule with `RULE_ID`, after a read of the API reference and after a read that the rule names the tunnel address. No call of the slice writes a full rule list.
- [ ] After that delete: no rule of the ruleset names the tunnel address, the ruleset has `RULE_COUNT` − 1 rules, and the ID of each other rule is the same as before.
- [ ] With no token that has the right: the slice changes no rule, the end list has one `Ask:` item with the one dashboard step of `## Handoff`, which gives the name of the rule and the URL of the dashboard page where it is, and one `Not checked:` item for the rule.
- [ ] A second run is safe: the slice reads each part first, and it skips a part that is gone, with a `smoke` record of the read.
- [ ] The parts that must stay did not change: the tunnel line and the certificate line of Part B of the state read are the same after the slice as before it. No command of the slice prints a token or the credentials file.
- [ ] The end list has one `Changed:` item for each part that the slice deleted (the tunnel, the 2 files, the rule), each with `Undo: cannot be undone`. Each item comes from a read of that part after its delete.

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
