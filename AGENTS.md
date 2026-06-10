# AGENTS.md

Guidance for cloud agents working in this repository.

## What this repo is

**obsidian-skills** is a documentation and plugin distribution pack — not a runnable application. It ships Agent Skills (Markdown + YAML frontmatter) and Claude plugin manifests for AI agents that create and edit Obsidian vault content.

There is no `package.json`, build step, test suite, or server to start.

## Cursor Cloud specific instructions

### No startup services

Nothing needs to run in the background. Skills are consumed by agent hosts (Cursor, Claude Code, Codex CLI, OpenCode) at prompt time.

### Optional external tools

| Tool | Required? | How to use |
|------|-----------|------------|
| Node.js + npm | Optional | For `npx skills` and `npx defuddle` (no global install needed) |
| Obsidian desktop | Optional | Visual verification of `.md`, `.base`, `.canvas` rendering |
| Obsidian CLI (`obsidian`) | Optional | Only for the `obsidian-cli` skill; requires a running Obsidian instance |
| Defuddle CLI | Optional | `npx defuddle parse <url> --md` — see `skills/defuddle/SKILL.md` |

### Validation (lint equivalent)

Run these checks after editing skills or manifests:

```bash
# 1. Validate plugin manifests parse as JSON
python3 -c "import json; json.load(open('.claude-plugin/plugin.json')); json.load(open('.claude-plugin/marketplace.json')); print('manifests OK')"

# 2. Validate all SKILL.md files have name + description frontmatter
python3 -c "
import re
from pathlib import Path
for p in sorted(Path('skills').glob('*/SKILL.md')):
    c = p.read_text()
    assert c.startswith('---'), f'{p}: no frontmatter'
    m = re.match(r'^---\n(.*?)\n---', c, re.DOTALL)
    assert m and 'name:' in m.group(1) and 'description:' in m.group(1), f'{p}: bad frontmatter'
    print(f'OK {p}')
"

# 3. Optional: validate demo vault artifacts (create under /tmp/obsidian-test-vault)
```

### Hello-world demo

To prove skills work end-to-end without Obsidian desktop:

1. Create a temp vault with sample `.md`, `.base`, and `.canvas` files following the skill specs in `skills/`.
2. Validate YAML (`.base`) and JSON (`.canvas`) parse correctly.
3. Run `npx defuddle parse https://jsoncanvas.org/spec/1.0/ --md` to demo the defuddle skill.

### Installing skills locally (for manual testing)

```bash
npx skills add https://github.com/kepano/obsidian-skills
```

Or clone into an agent skills directory per `README.md`.

### Key paths

| Path | Purpose |
|------|---------|
| `skills/*/SKILL.md` | Skill entry points |
| `skills/*/references/` | Reference documentation |
| `.claude-plugin/plugin.json` | Plugin manifest |
| `.claude-plugin/marketplace.json` | Marketplace listing |
