# Phase II project scope

## Confirmed objective

Develop a lightweight, explainable, privacy-focused research platform for glaucoma screening. The central research question is how pixel-level ensembling compares with individual models for segmenting the optic disc and optic cup in retinal fundus images. Compare both anatomical structures separately. No improvement is assumed.

The objective and safety constraints are confirmed. All application capabilities below are planned or optional. No implementation, performance claim or clinical validation is implied.

## Research and application boundary

| Location | Responsibility |
| --- | --- |
| Kaggle | Prepare datasets, train segmentation models, experiment with fusion methods, evaluate individual and ensemble predictions and conduct external dataset evaluation. |
| This repository | Integrate approved exports, check that application outputs match the agreed model behavior, build visualizations and reports, display verified findings, test the application and prepare deployment. |

MobileNetV2, EfficientNet-B0 and ResNet50 are proposed segmentation backbones. The plan is to combine predictions pixel by pixel. Decoder designs, output conventions, fusion rules and final model selection remain pending.

Before integration, agree on a versioned handoff covering input dimensions, color order, normalization, resizing, output shapes, disc and cup label semantics, mask alignment with the original image, fusion and postprocessing. Include model versions, approved artifact locations and a way to verify matching outputs without committing patient data. Record evaluation sources separately from application tests.

## Planned core workflow

1. **Select and preview.** Provide responsive upload and preview controls. Prefer browser-local processing wherever feasible. Assess runtime compatibility, model size, memory and latency before choosing an inference approach.
2. **Check suitability.** Integrate fundus recognition and image quality assessment. Reject invalid or unsuitable inputs, explain the issue when known and request another image. Do not generate screening findings for rejected inputs.
3. **Inspect segmentation.** Show each model's disc and cup predictions alongside the ensemble. Let users toggle structures and adjust overlay opacity against the original image.
4. **Examine measurements and reliability.** Show cup-to-disc ratio measurements using a documented method. Define and validate how model agreement and uncertainty are calculated and displayed. Agreement alone does not establish accuracy.
5. **Explain model behavior.** Include Grad-CAM or another validated visualization only when applicable to the model and output being explained. Heatmap highlights must never be presented as confirmed tissue damage.
6. **Review and export.** Present only supported findings, indicate missing information and provide professional review guidance.

### Screening assessment rules

| Condition | Intended behavior |
| --- | --- |
| Input rejected | Request another image and withhold assessment. |
| Risk method unavailable or unvalidated | Indicate that screening risk is unavailable. Do not assign a category. |
| Validated method cannot support a reliable category | Show a distinct **inconclusive** state under documented criteria. |
| Validated method supports a category | Show **low**, **moderate** or **high** screening risk according to that method. |

No thresholds or patient results are defined here. Never infer a diagnosis from a ratio, heatmap or risk category. The platform is a research screening prototype and cannot substitute for an ophthalmologist.

### Planned downloadable report

- Original fundus image, disc and cup overlays and validated explainability heatmaps when available.
- Image quality, anatomical measurements, model agreement and uncertainty, with unavailable items clearly identified.
- Screening assessment only when supported by a validated method, including inconclusive outcomes where applicable.
- Model versions, report generation metadata, limitations and guidance for professional review.

### Planned research dashboard

Present dataset descriptions, evaluation protocols and methodology alongside individual and ensemble comparisons. Report Dice and intersection over union (IoU) by structure and dataset. Distinguish external evaluation from internal results. Include parameter counts, model sizes and inference latency with units and measurement conditions. Link each result to its source and model version. Leave missing results unavailable.

## Privacy and evidence requirements

No silent transmission of images or patient information to external services. If local inference proves infeasible, pause for team review of data flows, disclosure and consent before introducing any transfer. Keep sensitive inputs and outputs out of logs, source control and review attachments. Clearly label any mock output in the interface and exports. Never fabricate predictions or research results.

## Optional enhancements

Defer navigation and FAQ chat, explanations of verified report contents, AI-assisted summaries and sector-wise anatomical analysis until core work is secure and on track. Any optional service must meet the same privacy and evidence requirements.

## Pending decisions

The team has yet to approve the frontend, backend needs and framework, inference runtime, database needs, authentication requirements, deployment provider and individual responsibilities. Track approvals in [progress](PROGRESS.md) and follow the [team workflow](TEAM_WORKFLOW.md) for interface changes.
