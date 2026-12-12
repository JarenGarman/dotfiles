# dotfiles

This public repository holds my global Claude instructions. `README.md` has the file map and
the installation steps.

## Where each file loads
- `claude/CLAUDE.md`: claude.ai and Claude Code. It must make sense without the other file.
- `claude/rules/claude-code.md`: Claude Code only. Do not repeat rules from `claude/CLAUDE.md`.
- `.claude/CLAUDE.md`: this file. It applies only to work on this repository.

## Gotchas
- `~/.claude` has symlinks to the files in `claude/` in the main checkout. A saved edit or a
  branch switch there changes the instructions for every project immediately.
- Make changes in a separate git worktree. Keep the main checkout on `main`.
- Never add secrets, machine paths, or private project details. The repository is public.

## Workflow
1. Create a branch in a worktree and make the change.
2. Keep each instruction file below 200 lines.
3. Update `README.md` if a file, a path, or an installation step changes.
4. Open a pull request. The title must follow Conventional Commits.
5. After the merge, pull `main` in the main checkout.
6. If `claude/CLAUDE.md` changed, remind me to paste it into claude.ai again.

## Approved differences from the global standards
- CI does not run type checks, lint, tests, coverage, a build, or dependency scans. The
  repository has no code and no dependencies.
