# Handbook figures

Architecture diagrams and product screenshots come from `docs/handbook/docs/` in the Ouroboros handbook worktree. Use the handbook source as the update source. The separately published `tidestack-docs` repository can lag behind it.

All nine architecture SVGs were synchronized from handbook commit `8cbb63140` on 2026-11-23. Editable sources now live in `docs/diagrams/architecture/` in that worktree; generated SVGs live in `docs/handbook/docs/.assets/diagrams/architecture/`. Verify their SHA-256 hashes against `docs/handbook/docs/.assets/diagrams/manifest.json` before copying. Keep the figures aligned with their handbook explanations.

Keep the generated `drawio ts-diagram` styles, gradients and node IDs intact. The site's root `color-scheme` follows `data-theme`, which lets the SVGs' own `prefers-color-scheme` rules follow the selected site theme even when the operating system uses the opposite theme. Copy the eight detailed diagrams unchanged and update HTML width/height from their SVG roots. Bump the image and full-size link URLs' versions in `architecture.html` when updating figures.

- `system-collaboration.svg`, `metadata-assembly.svg`: generated files with the same names.
- `application-request.svg`, `deployment-isolation.svg`: `application-request-sequence.svg` and `deployment-and-isolation.svg`.
- `frontend-architecture.svg`, `backend-architecture.svg`: `frontend-technical-architecture.svg` and `backend-technical-architecture.svg`.
- `platform-architecture.svg`: `platform-overall-architecture.svg`.
- `runtime-architecture.svg`: `runtime-base-overall-architecture.svg`.
- `foundation-architecture.svg`: `tidestack-foundation-architecture.svg`. For the website, remove the repeated brand/title nodes `foundation-1` through `foundation-5`, set width/height to `1552`/`1822`, and use `viewBox="24 240 1552 1822"` to crop the title strip and surrounding margins. Preserve all capability groups, including work management, and their boundaries. Recalculate the crop if the source dimensions change.
- `business-model.png`: `low-code/development-platform-menus/.assets/business-model/fields-and-relations.png`.
- `page-designer.png`: `low-code/development-platform-menus/.assets/ui-schema/visual-editor.png`.
- `logicflow-editor.png`: `low-code/development-platform-menus/.assets/logicflow/editor-overview.png`.
- `approval-editor.jpg`: `low-code/development-platform-menus/.assets/approval-workflow/edit-approval-workflow.jpg`.
- `app-workspace.png`: `low-code/.assets/current-system/app-dashboard.png`.

Figures retain their original Chinese labels. English pages provide translated explanations and identify the full-size references as Chinese.

Screenshots use the anonymous sample account `demo`. When updating them, review visible account labels and image metadata before publishing. Preserve source commit IDs, dates, and third-party copyright information.
