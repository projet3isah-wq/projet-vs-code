---
name: open-pr-git
description: "Use when you need to prepare a branch, push it, and open a pull request on GitHub or GitLab from the current repository."
---

# Open a Pull Request on Git

## Goal

Guide the user through the steps needed to turn a finished local change into a pull request that can be reviewed.

## When to use

Use this skill when:
- a feature, fix, or improvement is ready locally
- the branch contains commits that should be reviewed
- you want to publish the branch and create a PR

## Workflow

1. Check repository state
   - Run git status
   - Confirm you are on the correct branch
   - Make sure the intended changes are present and there are no unexpected files

2. Review the changes
   - Inspect git diff and recent commits
   - Confirm the scope matches the task
   - If the change is too large, split it into smaller commits or branches

3. Prepare the branch
   - Stage and commit the work if needed
   - If the branch is behind the target branch, update it with rebase or merge
   - Resolve any conflicts before proceeding

4. Push the branch
   - If the branch does not exist on the remote, push it with upstream tracking
   - If it already exists, push the latest commits

5. Open the pull request
   - If GitHub CLI is available, create the PR with the correct base and head branches
   - If GitLab CLI is available, create the merge request instead
   - If no CLI is available, provide the compare URL for the user to open manually

6. Fill PR details
   - Use a clear title that describes the change
   - Write a short summary of what changed and why
   - Include testing notes and any relevant issue or ticket references

7. Verify completion
   - Confirm that a PR or merge request URL was created
   - Make sure reviewers, labels, or assignees are added if needed

## Decision points

- If git status shows uncommitted work, review or commit it before continuing
- If the branch has conflicts or is behind the target branch, resolve or update it first
- If the remote is missing or the branch is not pushed, fix that before creating the PR
- If the CLI is unavailable, open the repository URL manually

## Completion checklist

- The branch is pushed to the remote
- A pull request or merge request exists
- The title and description are clear and useful
- Reviewers or related issues are linked if relevant

## Example prompts

- Open a pull request for this branch
- Create a PR for my current changes
- Help me publish this branch and start a review
