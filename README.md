# git-workflow

A Claude Code skill for automated Git workflow management.

## Features

- **smart-commit** — Analyze staged changes and generate [Conventional Commits](https://www.conventionalcommits.org/) messages automatically. Detects project language (Chinese/English) from recent commit history.
- **changelog** — Generate a categorized Changelog from commit history since the last tag, following SemVer for version inference.
- **release** — Create releases with annotated tags, GitHub Releases (`gh`), or release branches.
- **branch** — Create feature branches with naming conventions, clean up merged branches, prune stale remotes.
- **pr** — Analyze branch diff and generate PR title + description. Optionally create PR via `gh`.
- **squash** — Safely squash multiple commits with backup tags before any destructive operation.

## Installation

```bash
claude skill add freeman983/git-workflow-skill
```

Or manually copy `SKILL.md` to `~/.claude/skills/git-workflow/SKILL.md`.

## Usage

In Claude Code, type:

```
/git-workflow
```

Then select the function you want to use.

## Safety

- Never auto-pushes — all push operations require user confirmation
- Never force-pushes to main/master
- Creates backup tags before destructive operations
- Shows commands before execution for user approval

## License

MIT
