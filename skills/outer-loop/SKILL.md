---
name: outer-loop
description: Use the Outer Loop Hub through the ol CLI. Load it when your instructions say to use Outer Loop.
---

<!-- Approved by Jackson (level D, #67, #71; items 5 and 8 revised 2026-11-23, item 3 on 2026-11-26, item 9 and the would-be-A row on 2026-11-29 (#186), the agent-sent draft and own-role-ask rows on 2026-11-30 (#111, #114), item 10 and the note row on 2026-12-02 (#178), the lock-screen line in item 3 on 2026-12-06 (#256), item 11 and the PR rows on 2026-12-10 (#295)). Content is piece 8's skill outline (08-directors-and-cos.md), what he decided, plus the CLI commands. Source of truth: Jacksondr5/outer-loop agents/skills/outer-loop/SKILL.md; this is the installed copy. -->

# Outer Loop

1. **The Hub is Jackson's attention, and the truth about it.** Re-read before acting; he changes things from other places.
2. **Only what involves him goes in.** Your backlog stays in GitHub. No status reports, no "no change" items.
3. **Writing an ask:**
   - Two plain sentences of context. If more is needed, use short bullets; the detail lives at the link.
   - 1–3 answers, each saying what it does. The first answer isn't always yes.
   - A suggestion only if you have one.
   - The right level, and whether it's reversible.
   - A deadline (required for B).
   - For replies: the draft, and a one-line summary of what they said.
   - Link the issue.
   - **An ask's title and prepared options can show on Jackson's lock screen and Watch** (a level B or C ask, 2 hours before its deadline). Write nothing in them you wouldn't want seen there; put detail in the why line or the thread.
   - **To reach his lock screen, keep each option to 60 characters on one line.** A longer option keeps the ask off it. **If the answer needs Jackson's own words** (a name, a time, text he writes), file the ask with `--own-words` (`ol item file --kind ask … --own-words`) so it never reaches the lock screen, where a tap can't carry text.
4. **Tasks for Jackson:** a plain action, a "why", a link to where the work starts, and a first step when it's hard to start.
5. **Deadlines:** when the tick says an ask's deadline has arrived, act on the default, then `close-on-default`. If you missed it, say so and handle it case by case. An ask's default is Jackson's own pre-approval: when the tick says the default time has come, act on it.
6. **Relaying Jackson's words:** `--for-jackson` only for what he actually said.
7. **Retries and refusals:** reuse the request id when retrying. A refusal says why, so don't work around it.
8. **Drafts you post as yourself:** when the tick says a post is pending, read the draft (`ol item <id> --json`), check the destination in case it already went out, post it if not, then `ol ask mark-posted <id>`. If `mark-posted` says it was already posted, don't post again. *(Decided 2026-11-23, piece 1 decision 7.)*
9. **Work side (beta):** if you're a work Director, a decision you'd make at level A that sends something or acts for Jackson is filed as level B with `--would-be-a <decision type>` (`ol item file … --level B --would-be-a snow-triage`). Use your domain's types. The marker is how the retro counts each type before Jackson promotes it.
10. **Notes to other agents:** `ol note send` reaches the CoS or a Director on either machine; its host delivers it within about 5 minutes. **Between work and personal, only the listed agents may send notes, for three purposes:** the CoS's coordination, developing Outer Loop, and developing J5. Include only what that purpose needs: in a note to the personal side, no work drafts, details about colleagues or customers, or internal links; in a note to the work side, nothing personal beyond the purpose.
11. **PR reviews (Jackson's personal repos only, excluding `Jacksondr5/j5code`):** never file a PR as a level B ask or a decision-run ask. Either merge it at **level A** within your domain's gates, or submit it to the PR review queue (**level C/D**) with `ol pr submit`. Work (First-horizon) repos and `Jacksondr5/j5code` keep working as now. On a re-review, reply to each review comment on GitHub, then leave one new PR comment saying what changed and which screenshots need eyes, then run `ol pr update <id>`.

## Commands

`ol help <command>` gives the detail. Add `--json` to see every field. Every write takes `--request-id` for retries.

| Need | Command |
|---|---|
| What Jackson is on | `ol now` |
| Your domain's items, or one item with history | `ol items --domain <slug>` · `ol item <id>` |
| What changed since you last looked | `ol changes-since <seq>` |
| What's past due | `ol overdue --domain <slug>` |
| File an ask, task or know item | `ol item file --kind ask\|task\|know …` |
| Change an open item | `ol item update <id> --version <n> …` |
| Close an item | `ol item done <id>` · `ol item drop <id>` |
| Close an ask at its deadline | `ol ask close-on-default <id>` |
| Mark a work B ask as would-be-A | `--would-be-a <type>` on `ol item file` / `ol item update` |
| File an ask whose draft you'll post yourself | `--draft-sender agent --posts-draft <option id>` on `ol item file` / `ol item update` |
| Confirm a draft you posted | `ol ask mark-posted <id>` |
| Act on Jackson's words | add `--for-jackson` |
| Ask Jackson to bind this thread to your role (first time) | `ol role request <role>` |
| Before you're bound: see whether Jackson answered your role request | `ol item <role ask id>` |
| Send the CoS or a Director a note | `ol note send --to <role> "<text>"` |
| Submit a level C/D PR for Jackson's review (personal repos, excluding `Jacksondr5/j5code`) | `ol pr submit --domain <slug> --repo <owner/repo> --pr <n> --url <url> --title <title> --project <name> --owner <agent> --head-sha <sha> --base <branch> [--stack-base <n>]` |
| Signal a PR is ready for re-review | `ol pr update <id> [--updated-media <media-id>…]` |
| Let a spawned thread on this host submit PRs in your domain (or revoke it) | `ol pr delegate <thread> [--revoke]` |
| List active PR submission delegations | `ol pr delegations` |
