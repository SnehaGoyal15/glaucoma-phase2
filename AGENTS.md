# Working in glaucoma-phase2

These instructions apply throughout the repository. Start each session by reading [progress](docs/PROGRESS.md), [scope](docs/PROJECT_SCOPE.md) and the [team workflow](docs/TEAM_WORKFLOW.md). Check the current branch and working tree before editing.

## Scope and coordination

- Keep optic disc and optic cup segmentation and pixel-level ensembling central to Phase II. Dataset preparation, training, experiments and research evaluation belong in Kaggle.
- Work within the requested milestone. Planned features do not authorize implementation. Leave framework, runtime, storage, authentication, hosting and ownership decisions to the team.
- Follow the feature branch and pull request workflow. Never push directly to main. Respect explicit restrictions on branch operations, commits and pushes.
- Preserve existing edits. Coordinate overlapping work with the other contributor before changing their module. Document proposed shared interface changes and obtain agreement before implementation.

## Data and evidence

- Keep retinal images and patient information local by default. Never send them silently to external services, including analytics, logging or AI tools.
- Exclude patient data, datasets, credentials, generated patient reports and large model checkpoints from Git. Inspect the actual diff and untracked files even when ignore rules exist.
- Clearly label mock data and outputs wherever shown or exported. Never present placeholders as predictions, evaluation results or clinical findings.
- Do not invent measurements, risk thresholds, diagnoses or experimental results. Keep unvalidated assessments unavailable. Preserve the distinction between an unsuitable image and an inconclusive assessment.
- Describe explainability maps as model behavior. Never identify their highlights as confirmed tissue damage. Retain research limitations and professional review guidance in user-facing results.

## Finish each milestone

Run checks relevant to the changes. Review Git status and the diff, including new files. Update [progress](docs/PROGRESS.md) with completed work, verification, limitations and open decisions. Report skipped checks and leave a clear handoff for the next session.
