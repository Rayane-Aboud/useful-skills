# Useful Skills

A collection of [Claude skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that I use and share.

A skill is a folder of instructions (a `SKILL.md` file with a name and description) that Claude loads when a task matches it. Each `.skill` file in this repo is a zip archive of one skill folder, ready to install.

## Skills

| Skill | What it does | Details |
|---|---|---|
| [`progressive-overload-teacher`](progressive-overload-teacher.skill) | Teaches any course or concept by discovery first: easy concrete cases, the learner guesses the rule before it is named, then a graded ladder of exercises. | [Explainer](docs/progressive-overload-teacher.md) |

## Installing a skill

### Claude apps (claude.ai, desktop)
1. Download the `.skill` file.
2. Open **Settings → Capabilities → Skills** and upload it.
3. Make sure the skill is switched on.

### Claude Code
Unzip the skill into your skills folder:

```bash
# Available in every project
unzip progressive-overload-teacher.skill -d ~/.claude/skills/

# Or only in one project
unzip progressive-overload-teacher.skill -d .claude/skills/
```

Restart Claude Code. The skill is used automatically when a request matches its description, and you can also call it by name (`/progressive-overload-teacher`).

## Looking inside a skill

The `.skill` files are plain zip archives:

```bash
unzip -l progressive-overload-teacher.skill                                       # list the files
unzip -p progressive-overload-teacher.skill progressive-overload-teacher/SKILL.md # print the instructions
```

## Adding a new skill

1. Write a folder `my-skill/` with a `SKILL.md` whose front matter has `name` and `description`.
2. Package it: `zip -r my-skill.skill my-skill/`
3. Add a row to the table above and an explainer in `docs/`.
