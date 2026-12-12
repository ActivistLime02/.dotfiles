---
name: ship
description: Commit the current changes on a properly named branch, push it and open a pull request, following the project's contributing guidelines. Use whenever the user says "ship", "ship it", "/ship", or asks to commit, push and open a PR in one go. Always shows a plan first and waits for the user to say "go".
---

# Ship

Take the working changes to an open pull request, in two phases: plan, then execute. The user saying "ship" is the request to commit, push and open a PR. It does not skip the confirmation in phase 1, because pushing and opening a PR are outward-facing and hard to undo.

## Phase 1: Plan (no writes)

1. Read the project's guidelines first (`CONTRIBUTING.md`, `AGENTS.md`/`AGENTS.md`, and the folder-level ones for the areas you changed). They decide the branch name, commit format, target branch and PR description format. Do not use defaults from memory when the project states a rule.
2. Inspect the state: `git status`, `git diff` (staged and unstaged), the current branch, and recent commit subjects for style.
3. Decide:
   - **Branch:** if the current branch is already appropriately named per the guidelines and is not the main/protected branch, keep it. Otherwise propose a new one following the project's naming rule. If the project has none, use `<type>/<short-kebab-description>` that describes the content.
   - **Commits:** one logical step each, subject per the project's convention. Only files that belong to the change. Flag stray, temporary or secret files and leave them out.
   - **PR:** target branch, title (same convention as commits) and a description following the project's template. If a `pr` skill exists, use it for the body.
   - **Ownership and the ticket:** the PR is assigned to the user — check `gh api user --jq .login` is their account, then `--assignee @me` — and linked to the issue it closes with `Closes #123` in the body, not only in a branch name or a passing mention.
   - **Stacks:** decide whether the PR is part of a stack: its base is another PR's branch, another open PR targets its branch, or the range to the target holds more than one logical step (`gh pr list --state open --json number,title,headRefName,baseRefName`; `git log --oneline origin/<target>..HEAD`). A stack carries **one ticket**, so the closing reference goes on the **last** PR of the stack only — the one that targets the protected branch. The PRs beneath it merge into each other rather than into the protected branch, where a `Closes` fires at the wrong moment or not at all; link those with a plain `#123` mention. A stack spanning two tickets is a planning problem: say so and offer the split instead of linking both.
   - **Checks the guidelines require before a PR** (formatting, tests, e2e run, etc.): say which apply and whether they have been run.
4. Show the plan, short: branch, commits (subject + files), what will be pushed, PR title, target, assignee and the ticket it closes. Then stop and ask for "go". Do not run any write command (`checkout -b`, `add`, `commit`, `push`, `gh pr create`) in this phase.

## Phase 2: Execute (only after the user says "go")

- Do exactly what the plan said. If the user adjusts the plan in their reply, apply the adjustment; if it changes something significant, restate the plan and wait again.
- Create or switch to the branch, commit with the attribution lines the session requires, push with upstream tracking, then open the PR against the planned target with `gh pr create --assignee @me` and the issue link in the body as planned. Read the assignees and `closingIssuesReferences` back, so a link GitHub silently dropped is caught now instead of at merge.
- Never push to or commit on the main/protected branch directly. Never force-push, and never skip hooks.
- If a hook, test or check fails, stop and report the failure. Do not work around it or weaken it.
- Finish with the PR URL and anything the user still has to do (for example things the guidelines say must be arranged outside the repository).

"Go" covers this one plan only. A later "ship" starts at phase 1 again.
