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

Screenshots use anonymous sample or dedicated editorial identities with synthetic data. When updating them, review visible account labels and image metadata before publishing. Preserve source commit IDs, dates, and third-party copyright information.


## 2026-12-09 core capability captures

At the `20261209d` image-delivery revision, the site used the six supplied PNGs below. The two modeling captures were displayed directly at 1920×1080, while the diagnostics used 2400×620 overviews linking to the 2560×1440 originals. The current diagnostic presentation and its additional crop assets are documented separately below. Small node text still requires opening the full-size image on a phone.

| Website file | Source relative to the handbook worktree or capture package | Use |
| --- | --- | --- |
| `relationship-canvas.png` | `docs/handbook/docs/low-code/development-platform-menus/.assets/business-model/relationship-canvas.png`, r9 provenance | Synthetic order/customer relationship and its selected N∶1 details |
| `visual-editor.png` | `docs/handbook/docs/low-code/development-platform-menus/.assets/business-model/visual-editor.png`, r9 provenance | Selected amount field in the visual business model editor |
| `online-debug-success-full.png` | `tmp/testing-evidence/handbook-review/supporting/live-capture-r12/online-debug-success-full.png` | Complete successful execution capture and node IO |
| `online-debug-error-full.png` | `tmp/testing-evidence/handbook-review/supporting/live-capture-r12/online-debug-error-full.png` | Complete failed execution capture and exception details |
| `online-debug-success-overview.png` | Supplied crop of the corresponding r12 full image, x=100, y=200, width=2400, height=620 | Successful execution overview on the page |
| `online-debug-error-overview.png` | Supplied crop of the corresponding r12 full image, same rectangle | Failed execution overview on the page |

The consumption manifest is `coo-core-images-20261209/inputs/image-delivery.json` relative to the controlled common Git directory. The same input directory contains `r9-provenance.json` for the fixed artifact set and modeling captures, and `r12-images-ready.json` for the fresh diagnostic runs. The website copies the six files byte for byte. SHA-256, dimensions and PNG CRC checks match the manifest, with no PNG text or EXIF chunks.

| File | SHA-256 |
| --- | --- |
| `relationship-canvas.png` | `fd28c2d4ecace115ca5286a0e69da4cb6ff9fac101cd8b421b515515bc6b9fdd` |
| `visual-editor.png` | `7adc99c840ddebdccc9674c24f8990f195634cebda9ecb65224aaba3e1ce746c` |
| `online-debug-success-full.png` | `459e8513c4514105d1bb4df2b20b8a06a8ae91f64ae7fad7fb6f66e06ad08281` |
| `online-debug-error-full.png` | `48f4afeb35b208a2fd531a609597a9e5bbfb9bd8982489ef7c8cb5bf8469f897` |
| `online-debug-success-overview.png` | `ab868ec9afb31464d12714e2bee047a461e2276cd628111f34ee46f40305f33f` |
| `online-debug-error-overview.png` | `233efc8e90d9127842baa3ed9a3898d9905e0d7f78cd1e40292dd11654787b39` |

The documentation baseline is `dev-next@dbfeff4b3a5a45520f6157e0d9bf1f30c64c661f`, and the handbook worktree baseline is `f3f3e86ba54a86688d590e01aa782f96512bea44`. Capture provenance pins the assembled backend candidate from source baseline `78bad07b3fb51131202720082bd75636f37fafd3` by its Develop JAR SHA-256 `3f31dc8b3ec53de41f6a64d0448617e0bd74d827cd765fc3fffaac922395c424` and application runtime JAR SHA-256 `d32f79c084ef29f3df2f26e2866fce3761c498ca32bd65a4bc585ba51d8fd21e`. The assembly includes controlled candidate changes recorded in the provenance. Web compiled source is `a290bce0046bed3c4da456c542477cce5984f0b9`, component source is `4b529697408f5f4619a14490ef7d5fd48e451549`, and logic flow editor source is `202a628903ce7203d52a2acde102fa7e4d6b611f`, build `4542edca520b1fce`.

The diagnostic captures show actual executions at 22:27:45 Beijing time on 2026-12-09. The successful case uses amount 100, tax 6.00 and total 106.00. The failed case uses amount -5 and selects the amount validation exception. Native editor layout and framing align the execution chain. The product's default node styling is retained. Modeling figures come from the same isolated application and fixed artifact set through the r9 capture record. The short figure captions are Relationship canvas, Visual business model editing, Successful execution path and Exception location, with corresponding Chinese captions. The selection and runtime details remain in the actual screenshots and their provenance.

The verified scope remains the isolated demonstration application and TEST_APP with synthetic data. Target production validation and complete multi-user collaboration validation remain pending. The retained legacy `business-model.png`, `logicflow-editor.png` and `app-workspace.png` keep their original source history.


## 2026-12-10 modeling presentation

Visual modeling is one feature category with Relationship canvas and Visual business model editing as separate subsections. The legacy subsection anchors remain reachable. The relationship capture now uses the accepted five-model r16 image documented below. The earlier r9 two-model source and its hash remain recorded in the 2026-12-09 delivery section. The illustrative relationship diagram in the layout reference is outside the product image set.


## 2026-12-10 diagnostic detail presentation

The current local candidate keeps the `20261210b` roadmap and modeling revision. The feature page uses CSS query `20261210d` for this diagnostic presentation. JavaScript query is `20261210e` after the five-model caption update. Successful and failed executions each display a path crop followed by a detail crop. The complete r12 originals remain the full-size targets with query `20261209d`. The previous overview files are retained as source history.

The four supplied crops are copied byte for byte from `tide-office/records/tidestack-coo/2026-12-10/logicflow-display-proposal/`. The source `crop-provenance.json` pins capture `ab0e3de4-386e-48a6-a47c-169b7124b5e1`, successful run `291b42f4-d375-463b-9f3d-06645fef652e` and failed run `3e49e4b0-50f7-4ec7-8c66-c66209f25bbc`. Cropping preserves the original execution, selection, node styling and colors. The four captions are Successful execution path, Node inputs and outputs, Exception location and Error details, with Chinese counterparts. Separate selected-node crops are not used because the path and detail panel already identify the same selected node.

| Website file | Supplied file | Crop in the corresponding r12 full image | SHA-256 |
| --- | --- | --- | --- |
| `online-debug-success-path.png` | `normal-path.png` | x=415, y=650, 1600×150 | `37d118414cd1c6319a0d206cc803d52476a1fab6fb9ea32f00b8e4846526253f` |
| `online-debug-error-path.png` | `error-path.png` | x=415, y=650, 1600×150 | `41df4fb0bf27228e20fb44cf2ce2b45229d5848582e1be3713b2020b7cb5a78f` |
| `online-debug-success-details.png` | `normal-details.png` | x=2070, y=135, 450×540 | `9991e80d8e33c2251f5dfa869b010876a295b2d56052390205a8dffb4b4b8b10` |
| `online-debug-error-details.png` | `error-details.png` | x=2070, y=135, 450×400 | `cec860aeddab95a7dd71ed179d2a262b2e9d37d4dd78f5af83df92efdc779f55` |

Narrow screens preserve readable crop dimensions in horizontally scrollable image areas, in path-then-detail order. The full-size links continue to open the complete capture. The local TEST_APP and target-production validation boundaries remain as recorded above.


## 2026-12-10 five-model relationship capture

The current `relationship-canvas.png` uses the accepted r16 capture at 1920×1080 with SHA-256 `081666f714420f567d88e413c5130d477f7fdf4613897c80ad608d7d1763fa55`. Display and full-size links use `20261210e`. The short caption is “可视化建模 / Visual modeling”.

The input is `tide-office/records/tidestack-coo/2026-12-09/capture-reception/relationship-canvas-five-final.png`, with source and acceptance recorded in the adjacent `five-model-reception-r16.json`. The original handbook capture is `tmp/testing-evidence/handbook-review/supporting/five-model-r16/relationship-canvas-original.png`, captured on 2026-12-10 at 12:14 Beijing time. The handbook main is `tmp/testing-evidence/handbook-review/index.md`. Source-host execution was Mac Studio, while website integration was performed on MacBook. Versions remain backend `78bad07`, Web `a290bce0`, PrismUI 7.2.1 and logic flow editor `202a6289`, as pinned by the supplied same-version record.

The isolated example contains customer, order, order item, product and category models, with four relationships and the customer relationship selected in the right panel. Native dragging and 132% zoom produced the captured arrangement. The supplied bytes were copied directly. Visible-content acceptance was completed by the content owner. This website check covers the file hash, dimensions, metadata, bilingual caption and resource references.

The capture was not reloaded for acceptance. STOMP initialization and persistent layout readback remain pending. The added models are definitions only, with no runtime-table migration or CRUD acceptance. The screenshot does not change the recorded collaboration, persistence or production-validation scope.


## 2026-12-10 colored JSON node inputs and outputs

The node input/output example now uses the accepted formal JSON renderer capture from editor build `77282068b84a029f`. The full screenshot is `formal-json-normal.png`, 1720×1080, SHA-256 `eee3307dcdd0d476e8b83bf837b3d1580141fcf6e4f703fcbb545b33dbeb1cec`. The displayed `node-input-output-colored.png` is a direct crop at x=1228, y=133, width=450, height=550 with SHA-256 `dee3a32d0f1239f2eca0d3414d7696a7df949ec63dc412a46f5c99b56749f873`. Both supplied files are copied unchanged, using query `20261210f`. The feature page JavaScript query is also `20261210f`, while CSS remains `20261210d`.

Source reception is `tide-office/records/tidestack-coo/2026-12-10/json-renderer-reception/website-input.json`, with the formal implementation and acceptance recorded in the adjacent `delivery.json`. Capture `c1204f41-7aa7-46e5-94a9-a5882870f1de` and run `78a76239-c4e6-4c69-aee1-ef6795a1a8fa` correspond to the actual execution at 14:33:15 Beijing time on 2026-12-10. The short caption is “节点输入输出 / Node inputs and outputs”.

This is an independent execution example, with links to its own formal full screenshot. The retained r12 successful path and failed path/details continue to use their original full screenshots. The former plain-text successful-node crop is retained in source history and is no longer displayed on the page. The modeling image, roadmap and validation boundaries remain as recorded above.
