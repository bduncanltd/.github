# Contributing Guidelines

## Branches

- `main` - code that's been reviewed and approved. Ready for production if there is no `dev` branch.
- `dev` - integration branch. If there is no `dev` branch, `main` is the integration branch.
- `feature/<issue reference>/short-description` - feature branch.
- `bugfix/<issue reference>/short-desctiption` - bugfix branch.

## Commits

- All commits must be prepended with the issue reference. This makes it easier to find the work item for commits when looking through Git history.
- Keep messages short and in the imperative (e.g. `Add feature X`, not `Added feature X` or `Adding feature X`).

## Pull Requests

- PRs should be reviewed by at least one other person before merging.
- Link the relevant Jira ticket in the PR description.
- Delete the branch after merging.
- Don't squash (Git history is valuable).
