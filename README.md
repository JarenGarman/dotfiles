# dotfiles

This repository contains my personal instructions for Claude.
The instructions apply to claude.ai and to Claude Code.
The repository contains only Markdown files and Git and GitHub configuration.

## Files

| File | Purpose |
|---|---|
| `claude/CLAUDE.md` | My personal instructions for claude.ai and Claude Code |
| `claude/rules/claude-code.md` | My engineering standards for Claude Code only |
| `.claude/CLAUDE.md` | Project instructions for work on this repository |
| `README.md` | The purpose of the repository, the file map, and the installation steps |
| `LICENSE.md` | The full text of the CC0 1.0 license |
| `.github/dependabot.yml` | The weekly Dependabot version updates for GitHub Actions |
| `.github/workflows/pr-title.yml` | The check that pull request titles follow Conventional Commits |
| `.github/workflows/verify-lockfile.yml` | The check that the lockfile agrees with the workflows |
| `.github/workflows/actions.lock` | The locked commit of each GitHub Action. `gh actions-lock` generates this file. |

## Installation

Change the instructions only in this repository.

### claude.ai

1. Copy the contents of `claude/CLAUDE.md` without the top heading.
2. Open **Settings > Instructions** in claude.ai.
3. Paste the text.
4. Do these steps again after each change to `claude/CLAUDE.md`.

Do not paste `claude/rules/claude-code.md`. That file applies only to Claude Code.

### Local Claude Code

Claude Code loads `~/.claude/CLAUDE.md` and the files in `~/.claude/rules/` in every project.

1. If `~/.claude/CLAUDE.md` exists, move it to a backup location. The `ln` command fails if the file exists.
2. Replace `<repo>` with the absolute path of your clone. If the path contains spaces, put quotation marks around it.
3. Run these commands:

```bash
mkdir -p ~/.claude/rules
ln -s <repo>/claude/CLAUDE.md ~/.claude/CLAUDE.md
ln -s <repo>/claude/rules/claude-code.md ~/.claude/rules/claude-code.md
```

4. Merge these permission rules into `~/.claude/settings.json`. Keep the settings that are already there.

```json
{
  "permissions": {
    "ask": ["Bash(gh pr merge *)", "mcp__*__merge_pull_request"],
    "deny": ["Read(//**/.env)"]
  }
}
```

These rules make Claude ask before it merges a pull request. They also stop its file tools from reading `.env` files.

If the sandbox is on, the `.env` rule also applies to every sandboxed command that Claude runs. For example, Vite starts without the values from `.env` and shows no error. Commands in your own terminal are not affected.

### Cloud Claude Code

Put these lines in the **Setup script** of the cloud environment:

```bash
mkdir -p ~/.claude/rules
curl -fsSL https://raw.githubusercontent.com/JarenGarman/dotfiles/main/claude/CLAUDE.md -o ~/.claude/CLAUDE.md
curl -fsSL https://raw.githubusercontent.com/JarenGarman/dotfiles/main/claude/rules/claude-code.md -o ~/.claude/rules/claude-code.md
```

Cloud environments cache the result of the setup script for about two days. A new session can use the old instructions until the cache expires.

## License

This repository uses the [CC0 1.0 Universal](LICENSE.md) license.
You can use, change, and share the contents without conditions.
