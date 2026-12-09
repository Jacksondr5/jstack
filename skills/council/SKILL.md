---
name: council
description: Trigger this if the user says 'council'.
license: MIT. See LICENSE.txt.
metadata:
  original-author: Theo Browne
  adapted-from: https://github.com/t3dotgg/tstack/blob/11e37a74d0a6868c121cd0910ab2b3bd9873b92a/skills/council/SKILL.md
---

# Council

Before an audit, address outstanding PR comments, fix known issues, and run relevant checks. Give council the updated implementation; do not defer known fixes until reviews return. If the user wants to discard the implementation and explore new ideas, skip fixes to code being replaced.

Bring in three delegates to help with the user's request, usually for review or feedback. Use one strong model from each of three different providers, at high reasoning effort. If the user's instructions name council members, use those. Otherwise pick the model from each provider according to the Council Members list below.

This skill holds the council's rules, wherever it runs. In J5 Code, a council on an open PR or PR stack runs through a Council Runner (persona `council-runner`) when this repository's personas and `council` playbook are installed. It captains a Review Crew with one seat per member (`council-reviewer-claude`, `council-reviewer-gpt`, `council-reviewer-gemini`), and the playbook adds only the J5 steps to these rules. The seats keep their sessions for every round until the merge; never cold-start reviewers each round with `delegate_task`. For anything else, such as uncommitted changes, a plan or a design, or without those personas, use `orchestrator_capabilities` to resolve the models and keep the same reviewers across rounds as reviewer seats in a Crew you captain. Only when you can't captain a Crew, for example as a crew member or a subagent, use `delegate_task` to start one delegate per model in parallel each round. Elsewhere, use the harness's subagent tools. If you cannot reach three providers, or a named member is unavailable, report it instead of substituting. If a delegate fails partway through, retry it once. Without Claude Opus or GPT Sol the council can't finish: stop and ask for help. Without the third member, go on with two and say so under the table. A fix whose delegate can't check it goes to another delegate to check.

Give each delegate the request and relevant context, and point it at the repo's review bar: its review guide, such as `REVIEWING.md`, or the review rules in its `AGENTS.md` where there is no guide. From round 2, the brief also lists each earlier finding and what was done with it, including the filed and dropped findings and why. For review or feedback, keep their work read-only. Tell each delegate not to run `rm -f` or `rm -rf`, even on a temp directory it made: Codex asks the user to approve every one, even with full access, and the delegate stops until someone answers. Leave temp directories in place instead. Collect their responses and summarize the useful findings, disagreements, and recommended next steps.

Triage every round. Check each finding against the code and decide it by the repo's bar: mark whether it blocks, then fix it in this PR, file a follow-up, or drop it. Every blocking finding is fixed in this PR, except one that only UI rule 1 below makes blocking and says to list: file that one, and it doesn't count as open for the stop rule below. Drop what the bar leaves out, such as rare edge cases, hardening beyond its threat model, and polish it doesn't ask for, each with one line why. Make no fix until the whole round is triaged.

Do not wait idle. When a result arrives, check its findings against the code at once and decide what to fix while the other delegates run. Do not edit files while a delegate still reviews the same checkout. If the user's instructions mark a delegate as non-blocking, do not wait for it; treat a late result as feedback and do not record its score.

If the repo's review bar or your own instructions say who decides findings, follow them. A Council Runner decides them itself. Otherwise, if the bar says who decides, follow it: decide yourself only if that is you, escalating as the bar says, and otherwise pass your findings and decisions to that agent. If it doesn't say, and you were spawned by another agent to complete this task, pass the review findings and your decisions to it for its sign-off. That agent has more context on what the user wants and will provide judgement or ask the user for their final say. When you pass findings on, wait until you have all the council's findings and your decisions before passing them, and wait for the decision before making any changes.

For a code review, ask each delegate for a score out of 10. Scores are recorded; they don't decide when to stop. Count each review pass as one round, including one that checks only a fix diff. A review after fixes starts a new round.

If the work ends in a pull request, put the results in the PR description. Put this section before the model and harness line at the end:

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Opus | 7/10 | — |
| GPT Sol | 8/10 | 10/10 |
| Gemini Neon | 7/10 | 9/10 |
```

If a delegate gives no score, write `no score`. Do not invent one. Write `—` for a delegate not asked that round because it had nothing open, and say so under the table. After the table, list the filed and dropped findings, each with its reason. If the PR is open, edit the description. Do not post a comment for this. If there is no PR, put the same results in the final reply only.

Make the fixes triage kept, then request another review. A fixed blocker stays open until the delegate that raised it confirms the fix. Continue until no blocking finding is open by the repo's bar.

From round 2, a review checks only the fix diff and whether the earlier findings are resolved. Delegates don't hunt for new edge cases elsewhere in the change. Ask only the delegates with something to check: a finding of theirs the fixes addressed, or one you ruled on after a dispute. A delegate with nothing open has passed; don't wake it again. After a round whose only kept fixes were non-blocking, those fixes still get checked, by the delegates that raised them, and nothing else is re-reviewed. When the change moves for another reason, such as a conflicted rebase or a change the user asked for, all delegates review that diff.

Do not let repeated reviews result in scope creep. It is your job to fight to keep scope limited.

## UI review

When the work changes UI, give every delegate this rule and the before/after screenshots, attached to its brief so it can see them without network access. Judge each "after" screen as a whole, against the design standards and the matching screen before the change. Checking that the change matches the code is not enough.

1. **A visual defect on a screen the change touches blocks.** That covers misalignment, clipping, overlap, awkward wrapping, inconsistent spacing or type, and low contrast in either theme. Fix it when the change caused or worsened it, or when the fix is small and in a file the change already touches. List the rest.
2. **A departure from a decision or mockup the user already made blocks.** The fix restores the decision. It never invents a new design.
3. **"It would look better if…" never blocks and is never built.** List it as a design question for the user.

Evidence pairs always show the full screen, plus a crop when the change is small.

## Council Members
Include the latest version of Claude Opus and GPT 6.1 Sol (`gpt-6.1-sol`, not `gpt-6.2-sol`) in each council. If those are not available, stop and ask for help. For the third member, include the latest Gemini Neon, through Antigravity or Cursor, if it is available; otherwise a Grok model, if one is available.