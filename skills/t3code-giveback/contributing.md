# Contributing a giveback to pingdotgg/t3code

How an item moves from candidate to closed. Dashboard stages are in brackets. Upstream's `CONTRIBUTING.md` on `main` is the policy. This page is how we meet it, plus the lessons that cost us something.

## What upstream accepts

Upstream rewrote `CONTRIBUTING.md` on 2026-11-11. Review time is their bottleneck, and they say most outside PRs will be closed. Read it on `main` before you recommend a route. In short:

- **Bug fixes only.**
- **3 open PRs per person.** Jackson is not vouched, so his 4th open PR is closed when it opens.

## 1. Validate [found → validating]

- Read the code on fresh upstream `main` (`git fetch origin`) and record the SHA in `lastValidatedSha` with a one-line `validationVerdict`.
- Search issues, PRs and discussions for duplicates. Include closed PRs, since GitHub hides commits pushed after a PR closes, and search PRs by file and area too, since some fixes link no issue. Read the PR that introduced the behaviour, in case it was a deliberate choice.
- Reproduce it live on an isolated upstream dev server.  Take advantage of all connected environments as needed.
- Possible verdicts:
  - still real: go to step 2;
  - covered by someone's open PR: `held`, with a `covering` link;
  - not a bug;
  - J5-only;
  - deliberate upstream design: Ideas material at most.

  An upstream choice that harms no upstream user is not a giveback.
- **Decide: bug or feature.** Use upstream's own test: a change to how the product behaves is a feature, even when the PR calls it a fix. Record the verdict in `changeKind`: `bug`, `behaviour_change` or `feature`. A behaviour change or a feature can become an Ideas discussion or be dropped. It never becomes a PR.
- **Look and feel: obvious, not taste.** A visual item qualifies only if most people would call it broken at a glance: content hidden, a control that can't be reached or tapped, or something clearly misaligned against its neighbours. A matter of taste or design preference is not given back. Say plainly in your verdict which side the item falls on, and keep the fix to the fault, with no restyling.
- **Related open items.** When you find an open upstream issue or PR related to your item, tell Jackson in your recommendation. He decides case by case what we do there, if anything.

## 2. Recommend a route [deciding, waiting on Jackson]

Open a `route_decision` ask with your recommendation:

- **Direct PR** (`direct_pr`): a tiny fix for an obvious bug. Upstream asks for no issue here. The PR's Scope section says why it needs none.
- **Issue first** (`issue_first`): the default for anything beyond a tiny fix. File the issue and prepare the PR (step 3), but open the PR only when a maintainer asks for it, or when nobody has picked the issue up after about a week and Jackson agrees. Upstream allows a larger fix to open with its issue linked. Waiting is still cheaper for us: maintainers have often fixed our issues themselves, which spends no PR slot. Never file an issue *alongside* a PR: it reads as two confusingly related items.
- **Comment** (`comment`): someone else's thread already covers it, and we have new evidence or an offer.
- **Ideas discussion** (`discussion`): a feature or an intentional behaviour change. A PR for one is closed unless a maintainer asked for it, and then the PR links the request. File it under Ideas, not Q&A. Calling a behaviour change a bug fix does not exempt it.
- **Hold / drop** (`hold`, `drop`): the value doesn't justify the cost, or it isn't ours to raise.

**Count the slot cost.** Any route that ends in a PR takes one of our 3 open-PR slots. Run `giveback capacity`, and say in the recommendation what is open and queued now, and why this item is worth a slot ahead of what is queued. Jackson orders the queue by value.

Security-shaped items: check https://t3.codes/security-policy, and keep the item `isPublic: false` until it is filed. 

**Clear cases skip the separate route ask** (Jackson, 2026-11-30). If an item meets all four conditions below, don't open a `route_decision` ask. Go straight to step 3, and bring the route and the exact text together in one `text_approval` ask:
- it's a bug fix by upstream's test;
- it's XS–S;
- it has a check that fails on `main` and passes on the branch;
- no open upstream PR or issue overlaps it.

Everything else still gets its own route ask first. Either way, nothing goes upstream until he approves the exact text.

**Rulings Jackson has already made.** Apply these, and name the one you applied in your recommendation:
- **Look and feel:** give back only what is obviously broken, never taste (step 1).
- **Following upstream's own convention isn't a design choice.** A fix that copies how upstream already does the same thing elsewhere (GB-83 dimmed Android's disabled switch to 64%, as upstream's web switch does) can go as a bug fix. Say in the PR where the convention comes from.
- **Behaviour changes** go to an Ideas discussion, or are dropped (GB-67, GB-75).
- **Eval-only or test-only changes** have no proof path in the landing pipeline: it stops them with `stopped-capture-blocked`, and nothing has cleared that stop (GB-79). Expect a person to decide, and say so in the route recommendation.
- **Anything that needs real Cursor turns** waits until Jackson can reproduce it on his work machine (GB-80).
- **A contributor's covering PR that the conflict bot closes:** wait 7 days for the author, then offer to give it back with their commits cherry-picked first (step 3, GB-78).
- **When upstream would treat part of a fix as a feature:** split it. Give back the bug half, and file the feature half as a J5 issue (GB-82 and Jacksondr5/j5code#1291).

## 3. Prepare [preparing]

- **Branch** from fresh `origin/main` in your J5 worktree, named `fix/<what-it-fixes>`. One underlying problem per PR.
- **Building on someone else's PR:** when the fix takes up another contributor's closed or abandoned upstream PR, cherry-pick that PR's commits onto the fresh branch first, so they stay the author. Put our changes (conflict resolution, extra paths, tests) on top as separate commits, and link the original PR in the body. If Jackson asks, give its author a chance to reopen first.
- **Shape it for the landing pipeline** (step 6). It picks up PRs that are small and mergeable; it has never taken a draft or an XL one. So: a diff of XS to M, and a reproduction the pipeline can run on the base commit by itself, without special hardware or a second account. Its two most common stops are that it could not prove the fix and that it found no bug on the base commit.
- **Push** to J5's GitHub fork, which is the fork of t3code: `git push j5 HEAD:refs/heads/<branch>`. The `j5` remote is `https://github.com/Jacksondr5/j5code.git`; add it if it is missing. A builder subagent commits locally, and the agent that owns the item pushes. expo/expo-device-hub work uses `Jacksondr5/expo-device-hub`.
- **Tests:** add a focused test that fails on `main` and passes on the branch when the fix has logic a test can pin, following upstream's AGENTS.md testing rules. A narrow fix with nothing worth a permanent test needs none: the before and after captures, or a repro's output, are its verification. Upstream's PR template has accepted that since 2026-12-05; say "Tests kept: none" in the body. Before posting, run `vp run check:changed` and `vp test run <files>`. Revert incidental lockfile churn, and keep dev homes and scratch out of the diff. Use fnm's Node, not an ad-hoc one.
- **Evidence:** UI changes need before and after captures on matched data, viewport and theme.
  - Images and videos go up as GitHub attachments, as the `pr-evidence` skill describes. `j5/evidence` is protected, so never push captures there.
  - A peer tester on a different model usually captures them.
- **Review:** before posting non-trivial work, use the `council` skill to get a good review. Run the "not checked" items you can, instead of listing them.
- **Draft the text** into a J5 artifact (`j5_write_artifact`, e.g. `giveback/GB-12-pr.md`). Point the ask's `private.draftPointer` at it. The PR body follows upstream's template: Problem, Change, Scope, Verification. Scope links the issue, or says why a small fix needs none. Verification says how the bug was found, how the fix was checked and what was seen, and names what could not be checked. Then the signature, and the harness line.

## 4. Approve [approving, waiting on Jackson]

Open a `text_approval` ask carrying the exact text. When he approves an issue's PR in advance, record that as a *closed* `text_approval` ask whose resolution states the condition, and set `waitingOn: maintainer`.

## 5. Post [offered]

- Rebase onto the latest `origin/main` and re-run the focused tests. Before any push to the branch of a PR that is already open, check its labels: see the landing pipeline in step 6.
- **Check the posting limits first** (standing rule 7): `giveback capacity` shows the posts of the last 24 hours and 7 days, and the new PRs and issues, each beside its limit. It counts from GitHub, so it includes posts no agent recorded. If `posts.source` is `events`, GitHub could not be read and the counts may be low: check his recent activity on GitHub yourself before posting. If this post would pass a limit, wait, and tell Jackson if it cannot wait.
- **Then the open PR limit.** Run `gh pr list -R pingdotgg/t3code --author Jacksondr5 --state open`. If 3 are open, don't post: put the item in `held` with `waitingOn: pr_slot`, and tell the dispatcher. This is the one use of `held` that needs no `covering` or `base` link.
- **Waiting for a slot.** The dispatcher sets the item's `queueRank` in the order Jackson gives. A slot frees when one of our PRs merges or closes. The dispatcher learns that from the watcher, which tells it whenever one of our PRs closes or merges, and from its daily check. It then tells the agent of the first item in the queue, and that agent rebases, re-runs the focused tests, and opens its PR. Never open one before the dispatcher says so.
- **A PR the limit bot closed cannot be reopened by us.** Open a replacement PR in its place:
  - from the same branch, rebased onto `main`;
  - with a body that starts with one line linking the old PR, such as "Replaces #36959, which the open PR limit closed." That line is part of the text Jackson approves;
  - with **"Allow edits by maintainers" on** (`gh pr create` sets it unless told `--no-maintainer-edit`). The landing pipeline pushes to our branch, and a PR it cannot push to gets replaced by one of its own.
  - On the dashboard, the new PR becomes the item's `primary` link and the old one stays as `related`.
  - A replacement is not a new PR under Jackson's limits. It counts as one post in the 24-hour and 7-day totals. The dashboard recognises it by the branch: the PR just before it on the same head branch was closed by the limit bot as it opened. So keep the branch name.
- Open the PR: `gh pr create -R pingdotgg/t3code --head Jacksondr5:<branch>`. An issue is filed differently: see "Filing an issue" below.
- In the same session:
  - set the item's `primary` link (`ownership: ours`) and stage `offered`;
  - add a `posted` event with the post's URL. Every upstream post gets one: a PR, an issue, a comment, a discussion post, a reply. The dashboard counts them per week.

### Filing an issue

Upstream asks for bug reports through its own triage flow: `npx t3 triage` opens an agent session that follows `.github/triage/PLAYBOOK.md` and files with the "Triage report" form (`.github/ISSUE_TEMPLATE/via-triage.yml`, label `via-triage`). We cannot run that session, and our bugs are reproduced on T3's own build, not found on a broken install. So we follow the playbook and the form ourselves.

- **Before drafting,** read the current `PLAYBOOK.md` on upstream `main` and follow the steps that apply to us:
  - check upstream for duplicates, and for a fix in a release newer than the one the bug was seen on (its step 6);
  - when an existing issue matches, comment there with fresh evidence in place of a new issue (its step 10), if Jackson agrees;
  - redact secrets and home directory paths from everything quoted (its step 9).
- **Write the issue in the form's fields:** What happened, Diagnosis, Steps to reproduce, Version, Environment, Evidence, Related issues, Fix applied or workaround, and Filed by. The title is plain and specific, with no prefix.
- **Version** is what we reproduced on: the T3 release, or the `main` SHA.
- **Filed by** names the model and the agent, and says plainly what we did. For example: "Claude Opus 5.5 (Claude Code), on Jackson's behalf. Followed T3's triage playbook and this template; the `t3 triage` command itself wasn't run. Reproduced on T3's own build at `<version or SHA>`." The usual signature line still applies.
- **Jackson submits it, not us.** Build the pre-filled URL the playbook describes for someone without triage permission: `https://github.com/pingdotgg/t3code/issues/new?template=via-triage.yml&title=...`, with one URL-encoded parameter for each field id (`what-happened`, `diagnosis`, `steps`, `version`, `environment`, `evidence`, `related`, `workaround`, `agent`). Keep the whole URL under 6,000 characters, and give him any text that had to be left out so he can paste it in. He reviews the form in his browser and clicks Submit, and the form applies `via-triage`. Never post an issue with `gh issue create`.
- **Screenshots** cannot ride in the URL. Tell Jackson which images to drag into the issue once it exists.
- After he submits, set the item's `primary` link and add the `posted` event with the issue's URL.

## 6. Babysit [offered]

- **Review bots count.** Macroscope comments on nearly every PR. Its approval is good news. "Needs Human Approval", or comments from it, mean we adjust the PR or answer its comments. CodeRabbit's actionable findings and Devin's reviews also count. For each finding: verify it against the source, prepare the fix on the branch, then bring Jackson the finding, your verdict and the change *before* you push or reply. False positives get a reasoned reply, once he approves it.
- **Failing checks** get the same treatment as bot findings.
- **A `needs-rebase` label** starts a 7-day clock, which the dashboard shows on the PR. Rebase within a day or two, unless the landing pipeline has the PR (below). A purely mechanical rebase needs no approval. Anything more goes to Jackson first.
- **A notice that the PR breaks a rule** (the `triage:closing` label) starts a 72-hour clock, which the dashboard also shows. Tell Jackson at once, with the rule it names, your reading of whether it is right, and the reply or push you propose. Either one, inside the 72 hours, sends the PR back for another look.
- **A closure** is never argued. If the reason can be fixed, bring Jackson the fix and a comment, or a focused replacement PR that links the old one.
- **A maintainer's question** goes to Jackson as a `maintainer_question` ask.
- **A maintainer's nod** on an offered fix: with text approved in advance, rebase, re-test, open the PR, then tell him. Without it, bring him the ready PR and wait. Speed matters: be ready to open a PR as soon as a maintainer agrees.
- **Someone else opens a PR** for our item: don't open ours. Compare their approach with ours, move the item to `held` with a `covering` link, and tell Jackson what you found. He decides whether we react or comment there.
- **Rebases:** never while the PR carries `takeover:in-progress` or `takeover:ready`. Otherwise force-push with lease only after re-checking the remote head, and only for a purely mechanical change. Additions go on as new commits. GitHub stacks can't cross forks, so wait for an outsider's base PR to merge rather than stacking on it.
- **Third-party noise** (cross-links, +1s from others): one line in your report, or nothing.

### Upstream's landing pipeline ("takeover")

Since about 2026-11-13 most outside PRs land through an automated pipeline that runs under a maintainer's account. This is what it did when we last looked, on 2026-11-18. Nothing in their repository defines it, so expect it to change: trust the PR's labels over this page, and tell the dispatcher when what you see differs.

- **Pickup.** It labels a PR within minutes of it opening, and rarely after about 3 hours. If a PR has no takeover label 3 hours after it opened, it is not going to be picked up; tell the dispatcher.
- `takeover:in-progress`: the pipeline merges `main` into our branch, may add commits, reviews the change and runs its own proof. This usually takes 30 minutes to 2 hours.
- Then one of three, each about a quarter to a half of the time: `takeover:ready`, usually merged within minutes; `takeover:needs-julius`, waiting on a maintainer's decision, usually with no comment; or `takeover:blocked`, with a comment that says why it stopped.
- **`ready` is not final.** About 1 in 10 `ready` PRs did not merge, mostly because the author pushed after `ready`, which sends it to `blocked`.
- **`blocked` is not final either.** A maintainer re-runs blocked PRs in batches, often with no word from the author, and some of those then merge.
- It can also close a PR itself: when the bug did not reproduce without the change, when the PR is redundant or a duplicate, when the fix is already on `main`, or when it was rebuilt as a maintainer's PR with our commits kept.
- Its comments end with a marker such as `<!-- factory:stopped-moved -->`. The watcher's message shows these as "pipeline comment", with the marker. A stop comment asks nothing of the author; it ends "It stays open for a person to finish or close."
- Credit is kept: the squash commit's author is the contributor.
- A second lane exists: another maintainer sometimes merges PRs directly, in batches, mostly from vouched authors.

What we do:

- **While a PR carries `takeover:in-progress` or `takeover:ready`, never push to its branch,** not even a mechanical rebase, and do not reply on it. A push from anyone else stops the pipeline. Check the labels before any push: `gh pr view <n> -R pingdotgg/t3code --json labels`.
- **Once any `takeover:` label has appeared, `needs-julius` and `blocked` included, a push will stop the next run.** The pipeline "does not build on commits it did not review". On 2026-11-21 an approved CodeRabbit fix was pushed to #39530 under `takeover:needs-julius`. The next day a maintainer re-ran it, and the run stopped with `factory:stopped-moved` on that commit. So push only a fix the PR needs in order to land. Bring Jackson the cost along with the fix: the next run will stop, and the PR waits for a maintainer to re-run it. A bot finding that isn't needed to land waits until a maintainer asks for it.
- **After `takeover:blocked`, wait by default.** Blocked PRs get re-run without a reply. Bring Jackson a proposed reply or fix only when we can fix what the stop names, such as a reproduction or captures for "could not prove", or steps for "no bug on base". He approves it before anything goes up.
- **After a closure by the pipeline, or a pipeline comment that asks for steps:** bring Jackson the reason and a proposed reply or fix. He approves it before anything goes up.
- **`takeover:in-progress` for more than 3 hours** is stuck: most runs finish within 2, and the ones still going after a day have never finished. Tell the dispatcher; push and post nothing.
- **A `stopped-moved` stop is not always a real outside push.** On 2026-11-15 the pipeline pushed its merge of `main` to one of our fork branches, GitHub never moved the PR's head to that commit, and the pipeline then stopped with `factory:stopped-moved`, as if someone else had pushed. Before you accept such a stop, check whether the head the comment names is the pipeline's own commit, and compare the fork branch's tip (`git ls-remote j5 refs/heads/<branch>`) with the PR's head (`gh pr view <n> -R pingdotgg/t3code --json headRefOid`). If they differ, the PR's head is stale on GitHub's side. Bring Jackson both SHAs and what you propose. Push nothing to repair it without his say. The repair that worked was to close the PR and reopen it: the head moved to the branch's tip at once and the checks ran. Pushing the same tip again did not help. Jackson approves the close and reopen, and it counts as one post. It works only on a PR we closed ourselves: one the limit bot closed cannot be reopened.
- **`takeover:needs-julius` needs nothing from us.** Most wait days or longer. The PR still holds one of our 3 slots until it merges or closes.
- **Keep the PR body's evidence complete** (step 3). The pipeline captures its own, but its most common stop is that it could not prove the fix, and our before and after captures and platform notes may be what lets it.
- The dashboard shows the label on the PR as GitHub has it.

## 7. Close out [closed]

- Set the outcome: `merged`, `fixed_by_maintainer_pr`, `taken_over`, `covered_by_contributor`, `fixed_upstream`, `closed_by_upstream`, `not_a_giveback`, `parked` or `dropped`. Stop watching a closed item.
- **J5 follow-up.** When the fix is upstream, J5 drops its own copy at its next upstream advance. That means retiring a FORK.md case, or a D-number in `docs/j5/product/upstream.md`, in the J5 Code source. Record it as `followUpState: owed` with a `followUpNote` naming what to retire. Tell the J5 advance tracker issue on `Jacksondr5/j5code`. That work happens in J5 Code, not here.
- **Settle.** Once the outcome, the follow-up and the one report to Jackson are done, the item's agent settles its own thread (`t3_thread_organize` with `action: settle`).
