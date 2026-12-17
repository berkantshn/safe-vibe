---
name: continue
description: Read-only summary of where a project was left - progress notes, git state, open pull requests, security alerts and the secret-scan hook. Run only when the user types /safe-vibe:continue.
argument-hint: "[github-repo-name]"
disable-model-invocation: true
---

I am continuing work on the project in the current directory ("$ARGUMENTS" on GitHub, if given).

<!-- Made By FALCREB -->

## How to work while this command runs
- Reply in the language the user writes in.
- The user is not a developer. Explain plainly. Use the real terms (commit, branch, pull request, fetch) and define each one in one short sentence the first time it appears in this conversation; do not define it again.
- Short summary, no long logs.

IMPORTANT: this command is read-only. It does not change project files, the working directory, git configuration, hooks or commit history. `git fetch` is allowed only to update remote-tracking references. No other git write operation (pull, merge, stash, commit, checkout) is allowed.

1. Read the newest section of `PROGRESS.md`, if it exists.
2. Check the active branch.
3. Review the last 3-5 commits.
4. Check for uncommitted changes.
5. Run `git fetch` and compare the local branch with the remote (behind / ahead / in sync).
6. Run `gh pr list` and check for open PRs and unmerged branches.
7. Count open Dependabot alerts by severity: `gh api "repos/<owner>/<repo>/dependabot/alerts?state=open&per_page=100"`. Name the package and patched version for critical/high. If this fails (no repository yet, no permission), say so and continue.
8. Skim `README.md` and any TODO or known-issue notes.
9. Compare `PROGRESS.md` with the real git state and flag inconsistencies.
10. If `.env.example` exists but `.env` does not, say so. Do not create it.
11. Check the secret scan hook, read-only: `python "${CLAUDE_PLUGIN_ROOT}/scripts/secret_scan.py" --check-hook .` (`python3` on macOS/Linux). If it is not installed or outdated, say so; do not install it (the next `/safe-vibe:upload` does).

Finish with this short summary:
- Last environment: [machine and date from PROGRESS.md]
- Last work: [from PROGRESS.md and recent commits]
- Current state: [clean / unfinished changes / out of sync / open PR / .env missing / scan hook missing]
- Known issues: [from PROGRESS.md]
- Security alerts: [critical/high/medium/low counts, or "none open"]
- Next action: [from PROGRESS.md, otherwise a sensible suggestion]

If the state is not clean, is out of sync, or `.env` is missing, highlight it and ask how to proceed.

If the local branch is BEHIND the remote, say so clearly and ask whether to pull. Pull only after explicit approval, as a separate step, and remind the user first about any uncommitted changes.
