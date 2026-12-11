Open or update a GitHub pull request for the current task. Never push to `main` from this command.

## Prepare the branch

1. Run `git fetch origin`, `git status --short --branch`, and `git log --oneline origin/main..HEAD`.
   Check that the branch and changes belong to this task. Leave unrelated work and secrets out of the PR.
2. On `main` or a detached HEAD, run `git switch -c <new-task-branch>` before committing.
   Otherwise reuse the current task branch. Check for its open PR with `gh pr list --head "$(git branch --show-current)"`.
   Confirm the head repository and branch match before updating an existing PR. Preserve its base and draft status.
3. If there are uncommitted changes, run `/vet` and stage only the task files. Review the staged diff.
4. Run `uv run pyright` and `uv run pytest tests/ -q` before committing or pushing. Stop and report any failure.
5. Commit any staged changes with a descriptive message. Review the commits and diff against the intended base.
   If there is nothing to submit, stop. If the branch needs conflict resolution, resolve it and rerun the checks.

## Submit for review

Push only the working branch. Run the guard and push together in one shell.

```bash
branch=$(git branch --show-current) || exit 1
test -n "$branch" && test "$branch" != main || exit 1
git push --set-upstream origin "HEAD:refs/heads/$branch"
```

If the push fails, stop and inspect the remote branch. Never force a retry or change the destination to `main`.

For a new standalone PR, run `gh pr create --draft --base main --head "$(git branch --show-current)" --title "<title>" --body-file <file>`.
Follow the Problem, Summary, and Testing format in [AGENTS.md](../../AGENTS.md). Update the existing PR's description
when needed. Verify the PR's base, head SHA, and changed files with `gh pr view <number> --json baseRefName,headRefOid,files,url`.
Report the link and stop unless the user requested further action.

## Follow through when requested

- Mark a draft ready with `gh pr ready <number>` only when authorized. Watch `gh pr checks <number> --watch` on the submitted head.
- Only if the user requested landing, use `gh pr merge <number> --squash --auto --match-head-commit <verified-sha>`.
  Keep required reviews and CI in place. Report blockers without overriding protections.
  Wait for the merge. Read `gh pr view <number> --json state,mergeCommit`, run `git fetch origin main`, and verify
  `git merge-base --is-ancestor <merge-commit> origin/main` before reporting that the PR landed.
- If the user requested a Discord announcement, use `/announce` after verifying the merge. Include the PR link and
  any related Asana task link in a short summary under 2,000 characters.
