---
name: upload
description: Upload or update a project on GitHub through a branch and a pull request, with a secret scan on every commit. Run only when the user types /safe-vibe:upload.
argument-hint: <github-repo-name>
disable-model-invocation: true
---

Upload or update the "$ARGUMENTS" project on GitHub.

<!-- Made By FALCREB -->

## How to work while this command runs
- Reply in the language the user writes in.
- The user is not a developer. Explain plainly. Use the real terms (commit, branch, merge, pull request, push) and define each one in one short sentence the first time it appears in this conversation; do not define it again.
- Report results as short bullet points, not long logs. Say clearly when something fails; never continue silently.
- These steps win over the user's general rules (CLAUDE.md) only where they are stricter: even if the general rules allow merging, deleting branches or changing the git identity without asking, this command still asks or leaves them alone. Where the general rules are stricter, follow them.
- Read `${CLAUDE_PLUGIN_ROOT}/skills/upload/rules.md` (rules) and `${CLAUDE_PLUGIN_ROOT}/skills/upload/templates.md` (templates) before you start, and follow them.

In the commands below, `SCAN` means `python "${CLAUDE_PLUGIN_ROOT}/scripts/secret_scan.py"` (`python3` on macOS/Linux).

If $ARGUMENTS is empty: do not start; say the repository name is missing and stop.

$ARGUMENTS is the GitHub repository name. The current directory holds the project files; the two names may differ.

## 0. Detect the mode
- No `.git`, no remote, or no GitHub repository with this name: FIRST UPLOAD.
- `.git` and the GitHub repository exist: UPDATE.

If `origin` points to an unexpected repository, STOP. Do not change it; explain and ask. Tell the user which mode you entered.

## Git identity (both modes, before the first commit)
- Read the name and email git will use here: `git config user.name` and `git config user.email`.
- If either is empty: do not commit. Explain how to set them with `git config --global user.name "..."` and `git config --global user.email "..."`, using the user's own name and GitHub email. Never invent values. Continue after the user has set them.
- If a local identity (`git config --local`) differs from the global one, say so in one sentence and use it as it is. Never change or remove it.
- If the email is not a GitHub `...@users.noreply.github.com` address, mention once that this address is recommended for privacy. Do not block.

## Commit step (used in both modes)
1. Right before every commit, make sure the secret scan hook is in place: `SCAN --install-hook .` Hooks belong to one computer and one clone and are never pushed, so check every time; running it again is safe.
   - Exit 0: the scan runs as the hook during `git commit` (or another safe-vibe-family hook already scans). Do not run it separately.
   - Exit 1 and the message says a safe-vibe-coding-kit or claude-config hook is broken: ask "This project has a broken secret-scan hook from <tool>. Replace it with the safe-vibe hook?" Only after yes: `SCAN --install-hook --replace-broken .`. If no: explain that the broken hook makes every commit fail until it is replaced or `.git/hooks/pre-commit` is removed, do not commit, and stop.
   - Exit 1 for another pre-commit hook or a hook folder such as husky: change nothing and tell the user, then with files staged run `SCAN .` by hand before every commit of this command. Exit 1 or 2 for any other reason: with files staged, run `SCAN .` by hand.
2. If the hook stops the commit, or the manual scan exits 1 or 2: do not commit; stop and review with the user. Never print a secret value. A finding with a commit hash is already in git history: follow "If a secret was committed" in rules.md.
3. Never skip the hook: no `--no-verify`, no `-n`, no `-c core.hooksPath=...`, even with approval.
4. Write a conventional commit message in English from the staged diff. Show only the message, not the diff.

## FIRST UPLOAD
1. `git init`, unless `.git` already exists.
2. Look for secrets in the files, `git status` and `git diff --cached`. Move a real secret to `.env` (with `.env.example`). If unsure (test fixture, example value), change nothing; tell the user what and where.
3. `.gitignore`: keep existing rules; add what is missing from the base list in templates.md. If a `.env.*` file (other than `.env.example`) was already committed, adding it to `.gitignore` is not enough; tell the user.
4. `.gitattributes`: if missing, create it with `* text=auto eol=lf`. If it exists, keep its rules (it may hold Git LFS rules) and add `* text=auto eol=lf` only if no line sets it.
5. Warn about staged files over 50 MB; do not commit them without approval.
6. `README.md`: if missing, create it (purpose, setup, run commands, technologies). If it exists, keep it; only add missing parts.
7. `PROGRESS.md`: if missing, create it from the template in templates.md, with "first upload, no commit". If it exists, add a new section on top.
8. `CHANGELOG.md`: if missing, create it from templates.md. If it exists, add to `[Unreleased]`.
9. Detect the package manager; keep an existing one; use pnpm only for a new JS/Node project without one.
10. Run tests and lint if present. If tests fail, stop. If there are none, say so and continue.
11. Commit (commit step above). This first commit goes directly to main; there is no pull request yet.
12. Publish:
    - If the repository does not exist, create it as **private** and say so. If it exists, use it and say so.
    - `git fetch`, then push.
    - Add a short description and topics.
    - Enable Dependabot alerts: `gh api -X PUT repos/<owner>/$ARGUMENTS/vulnerability-alerts`
    - Add the "Protect default branch" ruleset from templates.md: `gh api -X POST repos/<owner>/$ARGUMENTS/rulesets --input <file>`. On a private repository this needs a paid GitHub plan; if it fails, say so and continue.

## UPDATE
0. If `README.md`, `PROGRESS.md`, `CHANGELOG.md`, `.gitattributes`, or `.env.example` (when `.env` exists) is missing, create it. Add a description and topics if empty.
1. If the working tree is clean and there are no unpushed commits or open PRs, say so and stop. Apply the same careful secret check to new changes. Never commit the user's unfinished work as a safety step without approval.
2. Check for files over 50 MB; ask if there are any.
3. Update `README.md` for new features, commands or dependencies.
4. Add a section to `PROGRESS.md` from the template. "Last commit" is HEAD before this upload's commit.
5. Add 1-2 plain sentences to `[Unreleased]` in `CHANGELOG.md`.
6. Run tests and lint. If tests fail, stop.
7. Branch: on main, create a branch with a prefix (`feature/`, `fix/`, `chore/`, `docs/`); uncommitted changes move with it. On a work branch, use it. If the changes cover unrelated topics, ask how to split them.
8. Commit (commit step above).
9. `git fetch`. If the remote has unexpected commits, do not rebase, merge, force or pull; explain and ask.
10. Push and open a pull request (title: conventional commit, English; body: short summary, never secrets), or reuse the open PR for this branch.
11. **Ask before merging.** Ask: "The pull request is ready: <link>. Shall I merge it and delete the branch on GitHub?"
    - Yes: `gh pr merge --merge`. If it fails, leave the PR open, stop and say why. After merging: delete the remote branch and the local branch, switch to main, then `git fetch` + `git merge --ff-only origin/main`. If that fails, stop and ask.
    - No: leave the PR open and say how to merge it later (on GitHub, or by running this command again).

## Final report
Report each separately:
- Secret scan: clean / findings (how many, what was decided) / could not run; say whether it ran as the hook or by hand
- Git commit: success / failure
- GitHub push: success / failure
- Pull request: merged / left open (why) / failed, with link ("first upload, no PR" on first upload)

If something failed, say what succeeded and what is missing. Share the repository link.
