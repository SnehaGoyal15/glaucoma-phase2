# Team workflow

Sneha Goyal and Varima Dudeja share the [glaucoma-phase2 repository](https://github.com/SnehaGoyal15/glaucoma-phase2). Both may work remotely in separate Codex sessions. No permanent module ownership has been assigned.

## Before starting work

1. Read [progress](PROGRESS.md), [project scope](PROJECT_SCOPE.md) and [agent instructions](../AGENTS.md). Check the current branch, local changes and open pull requests.
2. Agree on the milestone, intended files, dependencies and review partner. Share this scope with both sessions so overlapping edits are visible. Local uncommitted work is invisible to the other machine.
3. Preserve unfinished changes. Start development on a feature branch from an up-to-date main once branch work is authorized. A short name such as `feature/image-preview` makes its purpose clear.
4. Coordinate before editing another contributor's module. If scopes overlap, agree on the order of changes and who will resolve conflicts.

## Shared interfaces

Document proposals in a shared issue or pull request before changing interfaces. Include the producer and consumer, field names, types, units, image coordinates, missing values, error states, version compatibility and an example using safe synthetic data where useful.

Both contributors should record agreement before implementation. Keep the agreed specification with the relevant project documentation and update affected tests together. For Kaggle exports, include the [model handoff requirements](PROJECT_SCOPE.md). Never infer missing preprocessing or label conventions.

## Review and merge

- Keep each pull request focused. Check the diff, new files and staged contents for sensitive data, credentials, model artifacts and unrelated changes.
- Run relevant checks. For documentation, verify links, scope and status labels. For future application changes, include applicable tests and evidence from safe inputs.
- Push only the feature branch. Open a pull request targeting main with the purpose, affected modules, interface changes, verification, limitations and outstanding questions.
- Ask the other contributor to review correctness, privacy, evidence and compatibility. Resolve feedback and repeat affected checks before merging through the pull request. Never push directly to main.

## Milestone handoff

Update [progress](PROGRESS.md) after every completed milestone. Record what changed, checks performed, unresolved issues, agreed decisions and the next step. Include a pull request or commit reference when available. Distinguish local work from reviewed and merged work.

For unfinished work, share the branch, files in progress and pending decisions before another session resumes. Do not assume the next session has access to prior chat history.
