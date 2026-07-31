---
name: "yeet"
description: "Publish local changes to GitHub by confirming scope, committing intentionally, pushing the branch, and opening a pull request through the GitHub app, with `gh` used where connector coverage is insufficient. When explicitly requested, continue through required checks, merge, deployment monitoring, and live production verification."
---

# GitHub Publish Changes

## Overview

Use this skill only when the user explicitly wants a publish flow from a local checkout: branch setup if needed, staging, commit, push, and opening a pull request. Continue through merge or production deployment only when the user explicitly requests those actions.

This workflow is hybrid:

- Use local `git` for branch creation, staging, commit, and push.
- Prefer the GitHub app from this plugin for pull request creation after the branch is on the remote.
- Use `gh` for authentication checks, current-branch PR discovery, cross-repository PR creation, check monitoring, merge operations, and workflow monitoring when connector coverage is insufficient.

## Prerequisites

- Require GitHub CLI `gh`. Check `gh --version`. If missing, ask the user to install `gh` and stop.
- Require an authenticated `gh` session.
  - Run `gh auth status`.
  - On macOS, a sandboxed process may be unable to read Keychain-backed credentials and can incorrectly report an invalid token. If the first check ran in a sandbox, retry it once with approved unsandboxed or elevated access before asking the user to re-authenticate.
  - If the unsandboxed check also fails, ask the user to run `gh auth login` and then rerun `gh auth status`.
  - Do not run an interactive login automatically or expose credential values.
- Require a local git repository with a clean understanding of which changes belong in the pull request.

## Naming Conventions

- Branch: `codex/{description}` when starting from main, master, or another default branch.
- Commit: `{description}` (terse).
- Pull request title: `[codex] {description}` summarizing the full diff.

## Workflow

1. Confirm intended scope.
   - Run `git status -sb` and inspect the diff before staging.
   - If the working tree contains unrelated changes, do not default to `git add -A`. Ask the user which files belong in the pull request.
2. Determine the branch strategy.
   - If on main, master, or another default branch, create `codex/{description}`.
   - Otherwise stay on the current branch.
3. Stage only the intended changes.
   - Prefer explicit file paths when the worktree is mixed.
   - Use `git add -A` only when the user has confirmed the whole worktree belongs in scope.
4. Commit tersely with the confirmed description.
5. Run the most relevant checks available if they have not already been run.
   - If checks fail due to missing dependencies or tools, install what is needed and rerun once.
6. Push with tracking: `git push -u origin $(git branch --show-current)`.
   - If Git reports that the repository moved, resolve the canonical repository URL before creating the pull request. Update the local remote only when the canonical destination is unambiguous and doing so remains within the user's requested repository scope.
7. Discover or open the pull request.
   - Check whether the head branch already has an open pull request before creating another.
   - Prefer the GitHub app from this plugin for pull request creation after the push succeeds.
   - Derive `repository_full_name` from the canonical remote or `gh repo view --json nameWithOwner`.
   - Derive `head_branch` from `git branch --show-current`.
   - Derive `base_branch` from the user request when specified; otherwise use the remote default branch.
   - If the branch is pushed from a fork or the pull request target differs from the pushed remote, prefer `gh pr create`.
   - Write the pull request body to a temporary file with real newlines when using the CLI.
   - Open a draft pull request by default. Open a ready pull request when the user explicitly asks to merge, deploy, or make it ready for review.
8. Merge only when explicitly requested.
   - Inspect mergeability, required reviews, and status checks.
   - Wait for required checks to complete. Do not bypass failed checks or branch protection.
   - Use the merge method requested by the user or the repository's established convention.
   - Verify the pull request reached the merged state and record the merge commit SHA.
9. Deploy only when explicitly requested.
   - Inspect repository deployment configuration to determine whether merging triggers deployment automatically or a separate command is required.
   - If an automatic deployment starts for the merge commit, monitor that exact run instead of launching a duplicate deployment.
   - If a manual deployment is required, run only the repository's documented production command and honor any credential or approval boundary.
   - Wait for the deployment to reach a terminal state. Treat a successful build without a successful deploy step as incomplete.
   - Verify the live production URL after deployment. Check page identity, the requested user-visible behavior, and relevant runtime errors rather than relying only on the workflow badge.
10. Summarize the result.
   - Report the branch, commit, pull request target and URL, validation, merge commit when applicable, deployment run, production URL, and anything still requiring user action.

## Write Safety

- Never stage unrelated user changes silently.
- Never push without confirming scope when the worktree is mixed.
- Default to a draft pull request unless the user explicitly asks for a ready pull request, merge, or deployment.
- Never infer authorization to merge or deploy from a request that only says publish, push, or open a pull request.
- Never bypass failed checks, required reviews, or branch protection.
- If the repository does not appear connected to an accessible GitHub remote, stop and explain the blocker before making assumptions.

## Pull Request Body Expectations

The pull request description should use real Markdown prose and cover:

- what changed
- why it changed
- the user or developer impact
- the root cause when the pull request is a fix
- the checks used to validate it
