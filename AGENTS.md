# Time to Go iOS

## Repositories and project

| Component | GitHub repository |
| --- | --- |
| iOS client | `747F00/time-to-go-ios` |
| Android client | `747F00/time-to-go-android` |
| Web client | `747F00/time-to-go-web` |
| API | `747F00/time-to-go-api` |

The four repositories share [747F00 Project 1](https://github.com/orgs/747F00/projects/1).

## Agent skills

- **Issue tracker** — For iOS issue intake, classification, and implementation Tasks, use [the issue tracker guide](docs/agents/issue-tracker.md).
- **Triage** — For triage queues and transitions, use [the Project Status role mapping](docs/agents/triage-labels.md).
- **Domain** — Before exploring terminology or proposing changes to domain behavior, use [the domain guide](docs/agents/domain.md).

## Branches and commits

Install the versioned hook in each clone with `git config --local core.hooksPath .githooks`.
Create the issue before branching. Use `<type>/<issue-number>/<kebab-case-title>`, for example `fix/21/handle-route-loading`. Use a positive issue number and lowercase ASCII letters or digits in the title, with hyphens between words.

Use the Task subtypes in the issue tracker guide for branch prefixes and commit subjects. The hook also accepts `feature/` as a branch prefix for `feat`. Commit subjects follow `type(scope): subject`, with an optional scope and optional breaking-change marker (`!`) before the colon.

The hook checks destination branch names and newly introduced non-merge commit subjects. It skips direct updates to `main` and `develop`, tags, and deletions. The hook checks updates against the destination branch tip and uses the named remote's tracking refs to exclude commits already on that remote. Fetch first to refresh those refs and retrieve the destination tip. Link the issue when opening the PR.
