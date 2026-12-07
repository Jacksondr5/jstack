# jstack

Agent skills for Claude Code and Codex. Each skill is a folder under `skills/`
with a `SKILL.md`.

## Keep `catalog.yaml` in step with `skills/`

J5 Code installs these skills from [`catalog.yaml`](catalog.yaml). Whenever
you add, rename or remove a skill, update the catalog in the same change.

- Every folder under `skills/` is listed in exactly one group, or named on the
  `# Not installed from the catalog:` line at the top of `catalog.yaml` (comma
  separated). The check below flags a skill missing from both, and J5 Code
  rejects a skill listed in two groups.
- A name in `skills:` is the skill's folder name, and that folder must contain
  `SKILL.md`. One missing `SKILL.md` makes every Apply that selects its group
  fail.
- Group and skill names are lowercase letters, digits and hyphens, starting
  with a letter or digit.
- Each group needs a `description` and at least one skill. `depends:` lists
  other groups that are installed along with it. The only top-level key is
  `groups`, and unknown keys are rejected.
- Renaming a group drops it from the selection of everyone who picked it, and
  the next Apply unlinks its skills. Prefer adding a group to renaming one.
- When you change the skills, update the table in `README.md` too.

Check that every skill folder is accounted for exactly once:

```bash
diff <(ls skills | sort) <({ grep -oE 'skills: \[[^]]*\]' catalog.yaml | sed -E 's/skills: \[|\]//g'; sed -nE 's/^# Not installed from the catalog: //p' catalog.yaml; } | tr ',' '\n' | tr -d ' ' | sort)
```

No output means they match.

## Personas and playbooks

`personas/` and `playbooks/` are J5 Code library folders, not skills, so they
stay out of `catalog.yaml`: J5 Code's catalog takes only skill groups and
rejects other keys. Each environment reads these folders through **Settings →
Agent Setup** library sources, as the README says. Keep the README's persona table in step with
`personas/`.

- One persona per file, named `<id>.yaml`. One playbook per file in
  `playbooks/`, named `<name>.yaml` (`.yml` isn't read there).
- J5 Code parses them as YAML 1.2 with duplicate keys, aliases and custom tags
  rejected. Quote or rephrase a plain value that contains `: `, or it fails
  to parse.
- `modelRoute` entries use exact provider instance IDs, model IDs and option
  values that J5 Code advertises.
