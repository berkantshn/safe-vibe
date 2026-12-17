---
name: check
description: Read-only check that git, the GitHub CLI, Python and the git identity are ready for safe-vibe; installs nothing. Run only when the user types /safe-vibe:check.
disable-model-invocation: true
---

Check whether this computer is ready for safe-vibe. Change nothing.

<!-- Made By FALCREB -->

## How to work while this command runs
- Reply in the language the user writes in.
- The user is not a developer. Explain plainly and define each technical term in one short sentence the first time it appears.
- Read-only: do not install, configure, log in or change anything. Never invent names, emails or tokens.

Check each item and mark it OK or MISSING:

1. **git**: `git --version`. Missing: https://git-scm.com/downloads
2. **GitHub CLI**: `gh --version`. Missing: https://cli.github.com
3. **GitHub login**: `gh auth status`. Not logged in: tell the user to run `gh auth login` themselves.
4. **Python 3.9 or newer** (needed for the secret scan): try `python --version`, then `python3 --version`. On Windows, a "Python was not found" message from the Microsoft Store shortcut counts as missing. Missing or older: https://www.python.org/downloads/ (on Windows tick "Add python.exe to PATH").
5. **Git identity**: `git config --global user.name` and `git config --global user.email`. Missing: show how to set them with the user's own name and GitHub email (`git config --global user.name "..."`); recommend GitHub's `...@users.noreply.github.com` address for privacy (GitHub > Settings > Emails).
6. **Secret scan hook** (only if the current directory is a git repository): `python "${CLAUDE_PLUGIN_ROOT}/scripts/secret_scan.py" --check-hook .` (`python3` on macOS/Linux). Report the message as it is; `/safe-vibe:upload` installs the hook.

Finish with a short table of the items and their state, then one line on what the user should do first, if anything. If everything is OK, say they can run `/safe-vibe:upload <repo-name>`.
