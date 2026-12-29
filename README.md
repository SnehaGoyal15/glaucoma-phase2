# glaucoma-phase2

Lightweight and explainable glaucoma screening using multi-model retinal segmentation and browser-local inference

**Lightweight Glaucoma Detection via Ensemble Learning** is a Phase II B.Tech major project by Sneha Goyal and Varima Dudeja.

**Current status** — Documentation only. There is no application to run, model integration, or published evaluation in this repository. Browser-local inference is a design goal subject to feasibility testing.

## Research focus

The primary contribution is segmentation of the optic disc and optic cup in retinal fundus images. The team plans to compare individual segmentation predictions with a pixel-level ensemble. Binary classification alone would not address the research objective.

Dataset preparation, experiments, training and evaluation take place in Kaggle. This repository will cover the application, integration of approved model exports, visualization, reporting, testing and deployment.

## Planned experience

Users would preview a fundus image, receive guidance if it is unsuitable, and inspect individual and ensemble masks through adjustable overlays. Planned outputs include anatomical measurements, uncertainty, validated explanations and a downloadable report. A separate dashboard would present verified research comparisons.

This is a research screening prototype and cannot replace an ophthalmologist. Screening risk categories require a validated method. Keep patient data, datasets, credentials and large checkpoints out of Git.

## Working together

Use a feature branch and a reviewed pull request for development. Agree on shared interfaces before changing them. The technology stack and individual responsibilities remain open.

| Guide | What to look for |
| --- | --- |
| [Project scope](docs/PROJECT_SCOPE.md) | Research boundaries, planned capabilities and validation requirements |
| [Team workflow](docs/TEAM_WORKFLOW.md) | Coordination, review and handoffs between sessions |
| [Progress](docs/PROGRESS.md) | Completed milestones, pending decisions and next steps |
| [Agent instructions](AGENTS.md) | Rules for Codex sessions working in this repository |
