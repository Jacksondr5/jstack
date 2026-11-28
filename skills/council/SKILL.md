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

Bring in three delegates to help with the user's request, usually for review or feedback. Use one strong model from each of three different providers, at high reasoning effort. If the user's instructions name council members, use those. Otherwise pick the latest model from each provider, based on the Council Members list below.

In J5 Code, use `orchestrator_capabilities` to resolve the models, then `delegate_task` to start one delegate per model in parallel. Elsewhere, use the harness's subagent tools. If you cannot reach three providers, or a named member is unavailable, report it instead of substituting.

Give each delegate the request and relevant context. For review or feedback, keep their work read-only. Tell each delegate not to run `rm -f` or `rm -rf`, even on a temp directory it made: Codex asks the user to approve every one, even with full access, and the delegate stops until someone answers. Leave temp directories in place instead. Collect their responses and summarize the useful findings, disagreements, and recommended next steps.

Do not wait idle. When a result arrives, check its findings against the code at once and decide what to fix while the other delegates run. Do not edit files while a delegate still reviews the same checkout. If the user's instructions mark a delegate as non-blocking, do not wait for it; treat a late result as feedback and do not record its score.

If you were spawned by another agent to complete this task, pass the review findings and your decisions to it for its sign-off.  Wait until you have all the findings and decisions from the council before passing them.  That agent has more context on what the user wants and will provide judgement or ask the user for their final say.  Wait for their decision before making any changes.

For a code review, ask each delegate for a score out of 10. Count each full review pass as one round. A fresh review after fixes starts a new round.

If the work ends in a pull request, put the results in the PR description. Put this section before the model and harness line at the end:

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Opus | 7/10 | 9/10 |
| GPT Sol | 8/10 | 10/10 |
| Grok | 7/10 | 9/10 |
```

If a delegate gives no score, write `no score`. Do not invent one. If the PR is open, edit the description. Do not post a comment for this. If there is no PR, put the same results in the final reply only.

If you agree with their recommendations, make the changes and request a fresh review after. Continue this process until all delegates are satisfied with the outcome.

Do not let repeated reviews result in scope creep. It is your job to fight to keep scope limited.

## UI review

When the work changes UI, give every delegate this rule. Judge each "after" screen as a whole, against the design standards and the matching screen before the change. Checking that the change matches the code is not enough.

1. **A visual defect on a screen the change touches blocks.** That covers misalignment, clipping, overlap, awkward wrapping, inconsistent spacing or type, and low contrast in either theme. Fix it when the change caused or worsened it, or when the fix is small and in a file the change already touches. List the rest.
2. **A departure from a decision or mockup the user already made blocks.** The fix restores the decision. It never invents a new design.
3. **"It would look better if…" never blocks and is never built.** List it as a design question for the user.

Evidence pairs always show the full screen, plus a crop when the change is small.

## Council Members
Include the latest version of Claude Opus and GPT Sol in each council.  If those are not available, stop and ask for help.  If Grok models are available, include one as well.