<img src="assets/favicon.svg" width="64" alt="jstack logo">

# jstack

The agent skills I use with Claude Code and Codex. Some use
[J5 Code](https://github.com/Jacksondr5/j5code) tools when they are available
and fall back to the harness's own tools when they are not.

## Skills

| Skill | Say | What it does |
| --- | --- | --- |
| [`pr-evidence`](skills/pr-evidence/SKILL.md) | (loads itself when a PR needs screenshots or video) | How to capture before/after evidence, upload images and videos to GitHub, check the links, and present them in the PR. |
| [`j5code`](skills/j5code/SKILL.md) | (loads itself in a `Jacksondr5/j5code` checkout) | My maintainer rules for J5 Code: who merges what, where give-backs go, and live and mobile testing. |
| [`outer-loop`](skills/outer-loop/SKILL.md) | (agents whose instructions say to use Outer Loop) | How Directors, the CoS, the Planner and the look-back use the Outer Loop Hub through the `ol` CLI: what goes in, writing asks, deadlines, relaying Jackson's words, posting drafts, the work-side beta (`--would-be-a`). |
| [`t3code-giveback`](skills/t3code-giveback/SKILL.md) | (loads itself in a `pingdotgg/t3code` checkout) | Briefs agents giving J5 Code fixes back to T3 Code: Jackson's rules for posting upstream, the lifecycle of an item, and the giveback dashboard. |

## Personas and playbooks

For [J5 Code](https://github.com/Jacksondr5/j5code), [`personas/`](personas)
holds a chain of agents and [`playbooks/`](playbooks) the workflows they run:

```text
Director (standing, one domain)
└── Eng Lead (one epic; outlives individual PR Crews)
    └── per PR or PR stack (multiple concurrent; retire on merge)
        ├── PR Delivery Crew (captained by Eng Lead): Builder + Tester (added on demand)
        └── Council Lead ── Review Crew: four reviewer seats (three regular + one beta)
```

All four council reviewers can read tests and their results. The Builder runs the tests.

| Persona | Model | What it does |
| --- | --- | --- |
| [`director`](personas/director.yaml) | Opus 5.5, high, on Claude LC, else Claude | Owns a domain's outcomes, two levels above the work: the backlog, decisions and asks, a daily health routine. Starts one Eng Lead per epic and retires it when the epic closes. Never builds. |
| [`eng-lead`](personas/eng-lead.yaml) | Opus 5.5, high, on Claude LC, else Claude | Owns one epic. Splits it into PRs or stacks, captains concurrent PR Delivery Crews (`builder`, adding `tester` lazily when needed), starts a Peer `council-lead` per PR, settles escalated calls, makes the merge call, and retires finished teams. Never builds, watches PRs, or runs councils. |
| [`builder`](personas/builder.yaml) | Opus 5.5, high, on Claude | Builds one PR or stack inside a PR Delivery Crew: code, tests, CI, rebases, PR description, PR watching. Coordinates with a Tester seat when present, applies the Council Lead's fix briefs, and merges when the Eng Lead says to. |
| [`tester`](personas/tester.yaml) | GPT Sol (`gpt-6.1-sol`), high, on Codex, else Opus 5.5, high, on Claude | Live-tests one PR or stack in an isolated worktree (typically a warm seat in a PR Delivery Crew, one surface per seat): verifies ground truth, captures clean before/after evidence, re-verifies fixes, and releases active resources between rounds. Never edits product code. |
| [`council-lead`](personas/council-lead.yaml) | Opus 5.5, high, on Claude | Runs the self-contained [`council`](playbooks/council.yaml) playbook for one PR or stack as a Peer Agent outside the Delivery Crew: captains the Review Crew, triages each round with skeptical editorial judgment, sends the Builder one fix brief per round, keeps the PR's `## Council review` table, and evaluates the beta Astra seat against GPT 6.1 Sol. |
| [`council-reviewer-claude`](personas/council-reviewer-claude.yaml) | Opus 5.5, high, on Claude, read-only | A reviewer seat, kept for every round of one PR or stack. |
| [`council-reviewer-gpt`](personas/council-reviewer-gpt.yaml) | GPT Sol (`gpt-6.1-sol`), high, on Codex, read-only | The same, on GPT Sol. |
| [`council-reviewer-gemini`](personas/council-reviewer-gemini.yaml) | Gemini Neon, on Antigravity (high), else Cursor | The same, on Gemini. Full access, because neither harness can enforce read-only; its instructions forbid changes. |
| [`council-reviewer-astra`](personas/council-reviewer-astra.yaml) | GPT Astra (`gpt-6.3-astra`), high, on Codex, read-only | Beta reviewer seat, kept for every round while evaluating Astra 6.3 against GPT 6.1 Sol. |

| Playbook | What it does |
| --- | --- |
| [`council`](playbooks/council.yaml) | Self-contained multi-model PR/stack review run by `council-lead` with its Review Crew. |
| [`live-test`](playbooks/live-test.yaml) | Four-step live verification, evidence capture, and round-teardown workflow for `tester` seats. |
| [`j5-release`](playbooks/j5-release.yaml) | Cuts a J5 Code stable release from nightly dogfooding through promotion and version bump. |
| [`upstream-merge`](playbooks/upstream-merge.yaml) | Advances `j5/main` to the next stable upstream T3 Code release as a merge commit. |

Model IDs are exact. When a newer model ships, update the `modelRoute` entries.

### Set them up

1. In **Settings → Agent Setup**, under **Library sources**, add the
   `personas` folder of your clone. Add that folder, not the clone's root: the
   library reads every YAML file under a source, and `catalog.yaml` and the
   playbooks aren't personas.
2. In the playbook library's actions menu, add the clone's `playbooks` folder
   as a source.
3. Agents pick these personas themselves (a Director starts Eng Leads, an Eng
   Lead starts Builders), so **Settings → Agent Setup → Crews → Models for
   custom members** must check each persona's model and reasoning level.
   Otherwise every launch waits for **Allow this once**.
4. Turn on **Auto-approve new Crews** if you don't want to approve each Review
   Crew's roster yourself.
5. Start a Director from the composer's **Persona** control.

### Claude LC

Directors and Eng Leads run long and keep what they've learned, so they prefer
a second Claude instance that doesn't compact on its own. Workers are bounded
and use the default instance, which does. Without Claude LC, the leadership
personas fall back to the default instance.

1. **Settings → Providers → Add provider**, choose Claude, and name it
   `Claude LC`. Check that the instance ID is `claudeAgent_claude_lc`.
2. On Claude LC, leave **Auto-compact after** empty and set **Compact idle
   threads** to **Never**.
3. On the default Claude instance (`claudeAgent`), set **Auto-compact after**
   to `400000` and **Compact idle threads** to **Before the cache expires**.

## Install

Use the [`skills` CLI](https://github.com/vercel-labs/skills). It installs to
`~/.agents/skills/`, which Codex reads, and symlinks the skill into
`~/.claude/skills/` for Claude Code.

```bash
# From GitHub
npx skills add Jacksondr5/jstack -g -a claude-code codex -s pr-evidence

# From a local clone
npx skills add ~/repos/jacksondr5/jstack -g -a claude-code codex -s pr-evidence
```

Use `-s '*'` to install every skill. The CLI copies the skill, so edits to
this repository do not reach the installed copy. Run the same `add` command
again to pick them up. `npx skills update -g` refreshes GitHub installs, but it
skips local-path installs.

Change a skill here, never in an installed copy: a refresh overwrites the copy.

### J5 Code

This repository is a J5 Code skill catalog: [`catalog.yaml`](catalog.yaml)
sorts the skills into groups. In J5 Code, open **Settings → Skills**, set the
catalog source to `https://github.com/Jacksondr5/jstack.git` or to the absolute
path of a local clone, pick the groups you want and apply. J5 Code links the
skills into `~/.agents/skills/` and `~/.claude/skills/` rather than copying
them, so a local clone's edits reach agents right away. **Update** pulls a
GitHub source.

J5 Code won't replace a skill folder the `skills` CLI installed. Remove those
copies first, for example `npx skills remove -g -s pr-evidence`, then apply.

## Rules for every agent

[`global/AGENTS.md`](global/AGENTS.md) holds my preferences for every agent, on
every machine. This repository is public, so it holds only rules that make sense
to anyone. Rules for one project live in that project's skill, such as
[`j5code`](skills/j5code/SKILL.md), so they cost context only when the work is
there. Each machine's hosts, ports, devices and paths live in a private
companion repository, in `machines/<host>.md`.

[`global/install.sh`](global/install.sh) joins `global/AGENTS.md` and this
machine's `machines/<host>.md` into `~/.codex/AGENTS.md`. Codex reads that file, and Claude Code includes it from
`~/.claude/CLAUDE.md` with `@~/.codex/AGENTS.md`.

```bash
global/install.sh                      # private clone next to this one, machine = hostname -s
global/install.sh --private <dir> --machine <name>
```

Rerun it after changing any of those files. It keeps a hand-written
`~/.codex/AGENTS.md` as a backup before replacing it. If the generated file was
edited by hand since the last run, it stops and prints the edit: move the edit
into its source and rerun, or pass `--force` to replace it and keep the edited
copy as a backup. Without a private clone it installs the general rules alone.

## Credits

The council review workflow was originally adapted from Theo Browne's
[tstack](https://github.com/t3dotgg/tstack) (MIT licensed).

## License

[MIT](LICENSE).
