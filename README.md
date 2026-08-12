---
title: Construction Defect Detection
emoji: 🏗️
colorFrom: blue
colorTo: gray
sdk: streamlit
sdk_version: 1.35.0
app_file: app.py
pinned: false
short_description: Detect concrete defects, grade severity, structural element
---

# Construction Defect Detection using YOLO

This project detects construction surface defects using an open-source YOLO model and a ready-made YOLO-format dataset. It is suitable for a dissertation/demo workflow where the system detects defects such as cracks, spalling, honeycombing, and exposed reinforcement, then estimates visual severity from the detected region and suggests remedial measures with indicative repair cost and time bands.

## Project Objectives

1. Detect construction defects from surface images using YOLO or Roboflow workflow inference.
2. Classify detected defects into practical categories: structural (crack, stepped masonry crack, spalling, honeycombing, exposed reinforcement) and durability/finish (water seepage, mould, efflorescence, rust staining, peeling paint). See [Supported Defect Classes](#supported-defect-classes).
3. Estimate defect severity using civil-engineering based criteria and visual measurement proxies.
4. Recommend remedial measures and estimate indicative repair cost and repair time for each detected defect.

## Recommended Approach

Use an open-source Ultralytics YOLO checkpoint as the base model:

- `yolo11n.pt` for fast training and demo
- `yolo11s.pt` for better accuracy if GPU is available
- `yolov8n.pt` if your report specifically says YOLOv8

These base models are not already trained for concrete defects. They are general pretrained models, so the project uses transfer learning on a construction-defect dataset.

## Ready-Made Dataset Options

You do not need to create the whole dataset manually. Use one of these routes:

1. Roboflow Universe: search for concrete crack detection, concrete defect detection, spalling detection, honeycombing detection, or exposed rebar detection. Export in YOLOv8 format.
2. Kaggle: search for concrete crack images or construction defect datasets. Some datasets are classification-only, so they may need annotation before YOLO training.
3. SDNET2018: useful for crack/non-crack classification reference, but it is not directly YOLO bounding-box data.

Best practical choice for this project: Roboflow Universe dataset exported as YOLOv8 format.

## Setup

```powershell
cd d:\assignment\construction-defect-detection
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Dataset Setup

After downloading/exporting a dataset, keep it like this:

```text
data/concrete-defects/
  train/images
  train/labels
  valid/images
  valid/labels
  test/images
  test/labels
```

Then update `config/dataset.yaml` if folder names or class names are different.

## Train

```powershell
python src/train.py --data config/dataset.yaml --model yolo11n.pt
```

For a YOLOv8-specific dissertation, use:

```powershell
python src/train.py --data config/dataset.yaml --model yolov8n.pt
```

After training, copy the best weights from `runs/train/construction_defect_yolo/weights/best.pt` to `models/best.pt`.

## Detect

```powershell
python src/detect.py --model models/best.pt --image path\to\test-image.jpg
```

## Roboflow Workflow Inference

This project integrates the Roboflow **"Detect and Classify"** workflow for cloud
inference without local training.

- workspace: `aakashs-workspace-zqqzu`
- workflow_id: `detect-and-classify`
- declared input: `image`
- declared outputs: `output_image`, `predictions`, `dynamic_crop`,
  `detection_predictions`, `classification_predictions`

The workflow runs an object-detection model (`training-dataset-1gvqr/2`), crops the
detections, classifies the crops, and renders bounding-box + label visualizations.

Create a `.env` file from `.env.example` and add your Roboflow API key
(find it at app.roboflow.com/settings/api):

```powershell
copy .env.example .env
```

Then run:

```powershell
python src/roboflow_workflow.py --image .\test-images\sample.jpg --out outputs\workflow
```

`run_workflow()` returns the raw response (a list, one entry per input image).
`parse_workflow_result()` gives a payload-light view: trimmed `predictions` plus any
image-shaped outputs (e.g. `output_image`) decoded to disk under `--out`. Base64 image
blobs are written to files and never logged.

### Known issue: `Service misconfiguration`

The workflow's classification block currently points to the sample model
`car-colors-1smyc/5`, which Roboflow rejects with a `500 Service misconfiguration`.
Fix it in the Roboflow workflow editor by removing the classification step or pointing
it at a real construction-defect classifier. The detection model
`training-dataset-1gvqr/2` works on its own.

Meanwhile you can call the detection model directly (bypassing the workflow):

```powershell
python src/roboflow_model.py --image .\test-images\sample.jpg
```

The direct model route uses `ROBOFLOW_MODEL_ID` from `.env`.

### Smoke test

```powershell
python tests/test_roboflow_workflow.py
```

This verifies response parsing and runs the live workflow; it reports the known
classification-block issue cleanly instead of failing hard.

## GUI Demo

```powershell
streamlit run app.py
```

## Supported Defect Classes

The defect vocabulary is defined once in `src/defect_taxonomy.py` and shared by
detection, severity grading, cost estimation, BOQ generation and the RAG remedy
lookup. Adding a class means editing that module plus `data/repair_norms.json`;
every other stage picks it up automatically.

| Class | Dataset label | Measured in | Max severity |
|---|---|---|---|
| `crack` | `crack` | running metre | Critical |
| `stairstep_crack` | `stairstep_crack` | running metre | Critical (min Moderate) |
| `spalling` | `spall` | sq m | Critical |
| `honeycombing` | *(not in datasets; vision-only)* | sq m | Critical |
| `exposed_reinforcement` | `exposed_reinforcement` | sq m | Critical (min Severe) |
| `water_seepage` | `water_seepage` | sq m | Severe |
| `mold` | `mold` | sq m | Critical |
| `efflorescence` | `white_bleeding` | sq m | Moderate |
| `peeling_paint` | `peeling_paint` | sq m | Moderate |
| `rust_staining` | `red_bleeding` | sq m | Moderate |

Two naming notes:

- The source datasets label efflorescence `white_bleeding` and corrosion staining
  `red_bleeding`. Neither matches the concrete-technology meaning of *bleeding*
  (water rising through fresh concrete), so both are renamed to the standard
  terms and the dataset names survive only as aliases.
- `rust_staining` and `exposed_reinforcement` are deliberately separate. Staining
  with no visible steel means a bar is corroding behind intact cover, which calls
  for a cover/half-cell survey, not a cover-restoration repair.

Durability and finish defects are capped below the top condition states because
they are not loss of section. Without the cap a large stain graded Critical on
surface extent alone and inflated both the critical count and the repair budget.

Where one physical defect can carry two labels (`crack` / `stairstep_crack`,
`mold` / `water_seepage`, `rust_staining` / `exposed_reinforcement`), overlapping
detections are merged into a single finding so the repair quantity is not counted
twice. The more specific diagnosis wins, because it carries the better remedy.

## Severity Classification

The demo estimates severity using the detected bounding-box area ratio. This is acceptable for a prototype and can be explained as visual severity estimation. In the report, mention that final civil-engineering severity should be validated using physical measurements.

Measurement basis:

| Defect | Practical Measurement Basis |
|---|---|
| Crack | Crack width and crack length |
| Stepped masonry crack | Crack run length, joint displacement, movement over time |
| Spalling | Damaged surface area and depth of concrete loss |
| Honeycombing | Void density, cavity depth, and affected area |
| Exposed reinforcement | Exposed bar length, exposed area, and corrosion visibility |
| Water seepage | Wetted area, flow rate, and head/pressure at the leak |
| Efflorescence | Affected area and recurrence rate after cleaning |
| Rust staining | Stained area, plus cover depth and half-cell potential survey |
| Peeling paint | Delaminated area and substrate moisture content |

Suggested references for severity discussion:

- IS 456:2000, Plain and Reinforced Concrete Code of Practice
- ACI 224R-01, Control of Cracking in Concrete Structures
- Concrete repair and visual inspection guidelines

## Remedial Measures, Repair Cost and Time

For each detection, the system now reports:

- recommended remedial measure
- indicative repair cost estimate
- indicative repair time estimate

The estimates are based on defect type and severity. Example repair actions include crack sealing or epoxy injection, spalling patch repair, honeycombing grouting/recasting, and exposed reinforcement corrosion treatment. Cost bands are shown in INR using practical units such as running metre or square metre where appropriate.

These values are suitable for project reporting and preliminary planning only. Final cost and duration should be validated through site measurement, access/scaffolding assessment, local labour and material rates, and a structural engineer's repair specification.
#   c o n s t r u c t i o n - d e f e c t - d e t e c t i o n 
 
 #   Q u a l i t y - M o n i t o r i n g  
 