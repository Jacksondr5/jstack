<img src="assets/favicon.svg" width="64" alt="jstack logo">

# jstack

The agent skills I use with Claude Code and Codex. Some use
[J5 Code](https://github.com/Jacksondr5/j5code) tools when they are available
and fall back to the harness's own tools when they are not.

## Skills

| Skill | Say | What it does |
| --- | --- | --- |
| [`council`](skills/council/SKILL.md) | "council" | Asks Claude Opus, GPT Sol, and Gemini Neon (through Antigravity or Cursor) or else Grok, when available, for a review, triages each round by the repo's review bar, and repeats until no blocking finding is open. Scores go in the PR description. In J5 Code, the [`council` playbook](#personas-and-playbooks) runs it with reviewer seats kept for every round. |
| [`pr-evidence`](skills/pr-evidence/SKILL.md) | (loads itself when a PR needs screenshots or video) | How to capture before/after evidence, upload images and videos to GitHub, check the links, and present them in the PR. |
| [`j5code`](skills/j5code/SKILL.md) | (loads itself in a `Jacksondr5/j5code` checkout) | My maintainer rules for J5 Code: who merges what, where give-backs go, and live and mobile testing. |
| [`outer-loop`](skills/outer-loop/SKILL.md) | (agents whose instructions say to use Outer Loop) | How Directors, the CoS, the Planner and the look-back use the Outer Loop Hub through the `ol` CLI: what goes in, writing asks, deadlines, relaying Jackson's words, posting drafts, the work-side beta (`--would-be-a`). |
| [`t3code-giveback`](skills/t3code-giveback/SKILL.md) | (loads itself in a `pingdotgg/t3code` checkout) | Briefs agents giving J5 Code fixes back to T3 Code: Jackson's rules for posting upstream, the lifecycle of an item, and the giveback dashboard. |

## Personas and playbooks

For [J5 Code](https://github.com/Jacksondr5/j5code), [`personas/`](personas)
holds a chain of agents and [`playbooks/`](playbooks) the council they run on
each PR:

```text
Director (standing, one domain)
└── Eng Lead (one epic; retires when it closes)
    └── per PR or PR stack (retire on merge)
        ├── Builder
        └── Council Runner ── Review Crew: three reviewer seats
```

| Persona | Model | What it does |
| --- | --- | --- |
| [`director`](personas/director.yaml) | Opus 5.5, high, on Claude LC, else Claude | Owns a domain's outcomes, two levels above the work: the backlog, decisions and asks, a daily health routine. Starts one Eng Lead per epic and retires it when the epic closes. Never builds. |
| [`eng-lead`](personas/eng-lead.yaml) | Opus 5.5, high, on Claude LC, else Claude | Owns one epic. Splits it into PRs or stacks, briefs a Builder and a Council crew for each, settles escalated calls, makes the merge call, and retires finished teams. Never watches PRs or runs councils. |
| [`builder`](personas/builder.yaml) | Opus 5.5, high, on Claude | Builds one PR or stack: code, CI, rebases, evidence, PR watching. Applies the Council Runner's fix briefs, and merges when the Eng Lead says to. |
| [`council-runner`](personas/council-runner.yaml) | Opus 5.5, high, on Claude | Runs the [`council`](skills/council/SKILL.md) skill for one PR or stack through the [`council`](playbooks/council.yaml) playbook: triages each round, sends the Builder one fix brief per round, keeps the PR's `## Council review` table. The skill holds the rules; the playbook holds only the J5 steps. |
| [`council-reviewer-claude`](personas/council-reviewer-claude.yaml) | Opus 5.5, high, on Claude, read-only | A reviewer seat, kept for every round of one PR or stack. |
| [`council-reviewer-gpt`](personas/council-reviewer-gpt.yaml) | GPT Sol (`gpt-6.1-sol`), high, on Codex, read-only | The same, on GPT Sol. |
| [`council-reviewer-gemini`](personas/council-reviewer-gemini.yaml) | Gemini Neon, high, on Antigravity, else Grok | The same, on the third provider. Full access, because neither harness can enforce read-only; its instructions forbid changes. |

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
npx skills add Jacksondr5/jstack -g -a claude-code codex -s council

# From a local clone
npx skills add ~/repos/jacksondr5/jstack -g -a claude-code codex -s council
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
copies first, for example `npx skills remove -g -s council`, then apply.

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

`council` is adapted from Theo Browne's
[tstack](https://github.com/t3dotgg/tstack). His skills are MIT licensed. Each
skill adapted from his includes his license in `LICENSE.txt`, and names the
original in the `metadata` field of its `SKILL.md`.

## License

[MIT](LICENSE). The adapted skills also carry Theo's copyright in their
`LICENSE.txt`.
