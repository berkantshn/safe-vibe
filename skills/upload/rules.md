# Rules for /safe-vibe:upload

<!-- Made By FALCREB -->

These rules apply while `/safe-vibe:upload` runs. They are the parts of safe-vibe-coding-kit's global rules that belong to uploading, without the kit's standing approvals: this command asks before merging or deleting remote branches and never changes the git identity.

## Secrets
- Never put API keys, passwords or tokens in code. Use `.env`.
- Never commit `.env`. Confirm it is in `.gitignore` before every commit.
- Whenever you create `.env`, also create `.env.example` with variable names only. Keep it current.
- If something looks like a secret: move it to `.env` when you are sure it is real. If unsure (test fixture, example value), do not change it; tell the user and let them decide.
- Consider known vulnerabilities when adding a dependency.

## If a secret was committed
Deleting it in a new commit is not enough; it stays in git history.
1. Tell the user to revoke or rotate it in the service's panel immediately.
2. Cleaning the history needs `git filter-repo` or BFG Repo-Cleaner and a force push: explain, and do nothing without the user's approval.
3. If the finding is a confirmed false positive, its id can go in the project's `.gitleaksignore` file, with the user's approval.

## Commits
- Messages in English, conventional commits (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`), written from the diff. Do not ask the user for the message.
- One logical change per commit.
- Keep any `Co-Authored-By: Claude ...` line.

## Branches and pull requests
- Branch prefixes: `feature/`, `fix/`, `chore/`, `docs/`.
- After the first upload, changes go to the default branch only through a pull request.
- Never split work artificially to increase the PR count.
- Never put secrets in a PR title or description.
- Ask before merging and before deleting a branch on GitHub. Never delete an unmerged branch without approval.
- After a merge, update local main only by fast-forward. If that is not possible, stop and ask.

## Before pushing
- Check that the code runs.
- Run tests if they exist. If they fail, stop and tell the user. If there are none, say so; do not confuse the two cases.
- Run lint/format tools if the project has them.
- Do not commit logs, caches or temporary files.
- Always `git fetch` first. If the remote has unexpected commits, do not rebase, merge, force or pull; explain and ask.

## Dependencies
- Choose actively maintained versions. Always commit the lock file.
- For security fixes prefer a safe version within the current major version.
- Tell the user about unused dependencies and open critical/high Dependabot alerts.

## Large files
- Warn before adding files over 50 MB; suggest `.gitignore` or Git LFS.

## Always ask first
- Merging a pull request; deleting a branch on GitHub
- Force push on any branch
- `git reset --hard`, `git clean -fd`, `git checkout .`, `git restore .`
- Changing the origin URL
- Changing repository visibility; deleting or transferring a repository
- Deleting files or folders
- Replacing a broken secret-scan hook from another tool

## Never, even with approval
- Commit `.env` or files with secrets
- Skip hooks (`--no-verify`, `-n`, `-c core.hooksPath=...`)
- Change or remove the user's git identity
