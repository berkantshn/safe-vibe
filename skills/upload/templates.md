# Templates for /safe-vibe:upload

<!-- Made By FALCREB -->

Headings stay in English so `/safe-vibe:continue` can read them reliably; write the content in the user's language.

## PROGRESS.md section

Add a new section at the top (newest first). Get the hostname from the `hostname` command; never invent it.

```
### [YYYY-MM-DD - Hostname]
- **Done & decisions:**
- **Last commit:** (hash + message of HEAD before this upload's commit; never guess the new hash. "first upload, no commit" if none)
- **Active branch:**
- **Next action:**
- **Known issues / watch out:**
```

`PROGRESS.md` is committed; it must never contain secrets.

## CHANGELOG.md (new file)

```
# Changelog

This project follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added
- <first version, 1-2 plain sentences>
```

When a version tag is created, move `[Unreleased]` under that version.

## .gitignore base list

Add only what is missing; keep and never remove existing rules without approval.

```
node_modules/
__pycache__/
.venv/
dist/
build/
*.log
.DS_Store
.env
.env.*
!.env.example
```

## "Protect default branch" ruleset

Write this to a temporary file outside the project and pass it with `--input`:

```json
{
  "name": "Protect default branch",
  "target": "branch",
  "enforcement": "active",
  "conditions": { "ref_name": { "include": ["~DEFAULT_BRANCH"], "exclude": [] } },
  "rules": [
    { "type": "deletion" },
    { "type": "non_fast_forward" },
    { "type": "pull_request", "parameters": {
        "required_approving_review_count": 0,
        "dismiss_stale_reviews_on_push": false,
        "require_code_owner_review": false,
        "require_last_push_approval": false,
        "required_review_thread_resolution": false
    } }
  ]
}
```

Zero required approvals lets the user merge their own pull requests; `/safe-vibe:upload` still asks before every merge.
