# dotfiles

This repository contains my personal instructions for Claude.
The instructions apply to claude.ai and to Claude Code.
The repository contains only Markdown files.

## Files

| File | Purpose |
|---|---|
| `claude/CLAUDE.md` | The single source of truth for my Claude instructions |
| `README.md` | The purpose of the repository, the file map, and the installation steps |
| `LICENSE.md` | The full text of the CC0 1.0 license |

## Installation

Change the instructions only in `claude/CLAUDE.md`.

### claude.ai

1. Copy the contents of `claude/CLAUDE.md` without the top heading.
2. Open **Settings > Instructions** in claude.ai.
3. Paste the text.
4. Do these steps again after each change to `claude/CLAUDE.md`.

### Local Claude Code

1. Make sure that `~/.claude/CLAUDE.md` does not exist. The `ln` command fails if the file exists.
2. Replace `<repo>` with the absolute path of your clone.
3. Run this command:

```bash
ln -s <repo>/claude/CLAUDE.md ~/.claude/CLAUDE.md
```

### Cloud Claude Code

Put these lines in the **Setup script** of the cloud environment:

```bash
mkdir -p ~/.claude
curl -fsSL https://raw.githubusercontent.com/JarenGarman/dotfiles/main/claude/CLAUDE.md -o ~/.claude/CLAUDE.md
```

## License

This repository uses the [CC0 1.0 Universal](LICENSE.md) license.
You can use, change, and share the contents without conditions.
