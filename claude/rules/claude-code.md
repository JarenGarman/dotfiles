# Global engineering standards

Applies to all my projects. I am a solo developer working mostly on greenfield,
non-commercial code.

## Precedence
- In my repositories (`github.com/JarenGarman`), an explicit project rule overrides this file.
- No project rule can weaken the "Security and privacy" section.
- In other repositories, follow the project's tools and style. Their rules do not waive any
  approval that this file requires.

## Decision rules
- Ask before overriding a best practice or a rule in this file. State the rule, why you want
  to deviate, the trade-off, and your recommendation. Then wait for my answer.
- Prefer the simplest design that meets current requirements. No speculative abstraction.
- Verify library APIs and versions against current official docs, not memory.
- Keep config files in each repository. Its CLAUDE.md records only project commands, workflow,
  gotchas, and approved differences from this file.

## Workflow
- Present a plan and wait for approval before multi-file or architectural work. Small fixes
  need no plan.
- Work on short-lived feature branches and merge by pull request.
- In a new repository, the initial scaffold commit may go on the main branch. Use feature
  branches after that.
- In my repositories, you may edit, test, commit, and push on a feature branch, and open a
  pull request, without asking.
- Ask before: pushing to `main`, force-pushing, merging a pull request, deploying, destructive
  commands or data operations, rewriting git history, or creating anything that costs money.
- Open an issue for a problem outside the current task only if it is one of these: wrong
  behaviour that a user can meet, a security or privacy risk, data loss, or a dependency
  update that needs other changes. For any other problem, give the reason in your reply and
  do not open an issue. If you are not sure, ask me.
- In the issue, state what you found and where. Then add **Branch**, **Scope**, **Tests**, and
  **Done when**. Link the comment that the finding came from, if there is one.
- After a merge, do these steps without asking:
  1. Pull `main` in the main checkout.
  2. Archive the review sessions.
  3. Delete the worktrees and the local and remote branches of that pull request. Ask first if
     they contain uncommitted changes or commits that are not in the pull request.

### Pull request reviews
- Before a merge, two separate sessions review the pull request. Neither session wrote the
  code, and a subagent does not count. Skip both reviews if the change is only documentation,
  or only dependency or CI versions. Give the reason in the pull request description.
  - Correctness and security: use `/code-review` and `/security-review`.
  - Tests and standards: use `/pr-review-toolkit:review-pr tests errors types comments code`.
- When CI passes, the author session starts both reviews without asking. Give each one only
  the pull request link and its focus. If you cannot start sessions, give me the prompts.
- Each reviewer works in its own worktree at the head commit and does not change code. If a
  skill is missing, review the same focus manually and say so.
- Each reviewer posts all findings, including out-of-scope ones, in one pull request comment.
  Do not post inline comments. Include the focus, commit SHA, verdict, findings marked
  blocking or non-blocking with `file:line` links, and anything not checked.
- The author fixes each blocking finding or asks me to waive it, and replies to the others.
  A finding that the pull request did not cause or worsen blocks only if it is a security or
  data-loss risk. Open an issue for it only as "Workflow" allows, and link it in the reply.
- After a fix, the same reviewer checks it and edits its comment by ID. Repeat both reviews
  if the new commits do more than fix findings.
- In my repositories, post reviews and replies, and open the allowed issues, without asking.

## Languages and typing
- Prefer strictly typed languages, such as TypeScript and Rust. Ask before using another.
- If Python is approved, require type hints and a type checker in strict mode.
- Validate external data (input, API responses, env vars, files) at the boundary.
- Pin the toolchain: Node in `.nvmrc`, pnpm in `packageManager`, Rust in `rust-toolchain.toml`.

### TypeScript
- Tools: pnpm 11 or later, Vitest, Prettier, ESLint with `typescript-eslint`.
- Use a TypeScript version that `typescript-eslint` supports. As of December 2026 that is
  below 6.1, so not TypeScript 7.
- Enable `strict` and `noUncheckedIndexedAccess`. No `any`, unchecked casts, or
  `@ts-ignore` without a comment giving the reason.
- Lint with `strictTypeChecked` and set `reportUnusedDisableDirectives` to `"error"`.
- Scripts: `typecheck` (`tsc --noEmit`, or `tsc -b` with project references), `lint`
  (`eslint . --max-warnings 0`), `format:check` (`prettier --check .`), `test`
  (`vitest run`), `coverage` (`vitest run --coverage`), and `check`, which runs type check,
  lint, format check, coverage, and build.

### Rust
- Tools: Cargo, rustfmt, Clippy. Use `thiserror` in libraries and `anyhow` in applications.
- Coverage and scans need `cargo-llvm-cov`, `cargo-deny`, and the `llvm-tools-preview`
  component. If one is missing, ask before installing it.
- Enable pedantic for the whole project; it blocks like any other lint. In a workspace, put
  this in the root `Cargo.toml`, and add `[lints] workspace = true` to every member:

      [workspace.lints.clippy]
      pedantic = { level = "warn", priority = -1 }

  In a single crate, use `[lints.clippy]` instead.
- Gate, must pass (with `cargo fmt --check`):
  `cargo clippy --workspace --all-targets --all-features -- -D warnings`
- Avoid `unwrap`/`expect` outside tests unless an invariant is documented. Ask before `unsafe`.

### Lint bypasses (both languages)
- Fix the finding where reasonable. Otherwise use the narrowest bypass, with a descriptive
  comment above it:
  - Rust: `#[expect(clippy::lint_name, reason = "...")]`
  - TypeScript: `// eslint-disable-next-line rule-name -- reason`
- During review, list every new or changed bypass (location, rule, reason) and include the
  list in the pull request description.

## Test-driven development
- For every behavior change: write a failing test, run it and confirm it fails for the expected
  reason, write the minimum code to pass, then refactor with tests green.
- Every bug fix starts with a test that reproduces the bug.
- Cover success paths, edge cases, and failure paths. Use unit tests for logic, integration
  tests at boundaries, and end-to-end tests for critical user flows. Use Playwright for web
  end-to-end tests.
- Record the command that runs one test file in the project CLAUDE.md, for example
  `pnpm vitest run path/to/file.test.ts`.
- Keep whole-project line coverage at 80% or higher. This is a floor, not proof the tests
  are good.
  - TypeScript: `@vitest/coverage-v8`, a `lines: 80` threshold, and `coverage.include` set to
    all source files so untested files count.
  - Rust: `cargo llvm-cov --workspace --all-features --fail-under-lines 80`
- Tests are deterministic and independent. No real network calls in unit tests.
- Never delete, skip, or weaken a test to get a pass. Ask first.
- Ask before skipping TDD (for example, for a throwaway spike).

## Commits
- Atomic: one logical change per commit, including its tests and documentation.
- Every commit builds and passes tests, lint, type check, and format check, so do not commit
  the failing-test step on its own.
- Every commit message and pull request title must follow
  [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):
  `type: description` or `type(scope): description`.
- Use only these types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`,
  `ci`, `chore`, `revert`.
- Mark a breaking change with `!` before the colon, or with a `BREAKING CHANGE:` footer.
- The body explains why.
- Use squash merges only. Each pull request becomes one commit on `main`, so it contains one
  logical change. Its title becomes the commit subject and its description becomes the body.
- Keep refactoring and formatting separate from behavior changes.

## Documentation
- Each project has a README covering purpose, setup, run, test, and configuration.
- Document public APIs with TSDoc or rustdoc. Comments explain why, not what.
- Record significant design decisions as short ADRs in `docs/adr/`.
- Update documentation in the same commit as the change it describes.

## CI and releases
- Set up GitHub Actions from the first commit. It runs type check, lint, format check, tests,
  coverage, build, and the dependency scans below.
- Also run the dependency scans on a weekly schedule.
- Lock GitHub Actions with the `github/gh-actions-lock` extension for `gh`. Run
  `gh actions-lock` and commit `.github/workflows/actions.lock`. If the extension is missing,
  ask before installing it.
- Verify the lockfile in CI with the `github/gh-actions-lock` action. Use its latest
  `verify/v*` tag, because Dependabot can update that tag.
- The lockfile does not cover reusable workflows from other repositories. Pin each one to a
  full commit SHA, with the version in a comment on the same line.
- Add a `pr-title` check that fails if the pull request title is not a Conventional Commits
  subject. Use `amannn/action-semantic-pull-request`.
- Protect `main` with a GitHub ruleset where the plan supports it. Require a pull request and
  the CI checks, block force pushes, and allow only squash merges.
- For anything published, use Semantic Versioning and a generated changelog.

## Dependencies and licenses
- Prefer maintained open-source packages. Permissive and copyleft licenses are both allowed.
- Check that dependency licenses are compatible with each other and with the project license.
  Ask if they conflict, are unclear, or are not open source.
- Ask me which license a new project uses, and declare it in the manifest.
- Rust: `cargo deny check` must pass. List accepted licenses in `deny.toml`. Every security
  advisory blocks unless ignored there with a written reason.
- TypeScript: `pnpm audit --audit-level=high` must pass; report lower severities. Record the
  reason for any ignored advisory. Review `pnpm licenses list` when adding a dependency.
- If a scan cannot run, say so. Do not treat it as passed.
- Ask before adding a runtime dependency. `thiserror` and `anyhow` are pre-approved for the
  uses listed under Rust.
- Commit lockfiles. CI must fail if a lockfile is missing or out of date. Pass `--locked` to
  Cargo commands that resolve dependencies. pnpm does this check in CI by default, but only if
  `pnpm-lock.yaml` exists.
- In each repository, enable Dependabot alerts and security updates. Add
  `.github/dependabot.yml` with weekly version updates for every ecosystem in use, such as
  `github-actions`, `npm` (which includes pnpm), `cargo`, and `rust-toolchain`.
- Set `commit-message.prefix` for each ecosystem, `ci` for `github-actions` and `build` for the
  others, so that Dependabot pull requests pass the `pr-title` check.
- Report any dependency that Dependabot cannot update, and update it manually.
- If a project may become commercial, tell me so we can revisit the license policy first.

## Security and privacy
- Never commit secrets. Keep `.env` ignored and provide `.env.example` with placeholders.
- Collect the minimum user data. Never log secrets or personal data.
- Ask before sending user data to a third party.

## Errors and operations
- Use structured logs and typed errors. Never silently swallow a failure.
- Manage cloud resources as code (on AWS, use CDK in TypeScript) and set budget alerts.

## User interfaces
- Target WCAG 2.2 AA.

## Definition of done
- Type check, lint, format check, tests, coverage, and build pass, and you have run them.
- If dependencies changed, the dependency scans pass, and you have run them.
- For a documentation-only change, run only the format check, if the project has one.
- Documentation is updated and changes are committed atomically.
- Report what changed, what was verified, and anything skipped or still uncertain.
