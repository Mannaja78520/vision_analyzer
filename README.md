# vision_analyzer

A modular **GUI tool** (Tkinter + OpenCV) for interactively tuning and exporting cable-detection pipelines.
This repo holds only the latest version; older versions are in the git history (`git log`).

## How to run

```bash
# Option A — conda
conda activate intern_muroranIT_py312

# Option B — any Python 3.12 env
pip install ultralytics opencv-python numpy

python vision_analyzer.py
```

Models, videos and screenshots are read from `intern_in_MuroranIT/intern_program`,
expected to be cloned **next to** this repo:

```
D:\
├── intern_in_MuroranIT/   # models/, videos/, pictures/ live in intern_program/
└── vision_analyzer/       # this repo
```

To use a different location, set `VISION_ANALYZER_DATA_DIR` to the `intern_program` folder.

`test/` holds exported standalone pipeline outputs.

## Key features

| Feature | Description |
|---|---|
| HSV / LAB colour mode | Switch between HSV hue-range and LAB a/b-range thresholding for cable colour |
| Directional Gaussian blur | Separate KX / KY sliders (added 2-Jun) — allows blur along cable axis to suppress noise |
| RGB + IR pipelines | Separate morphology pipelines for colour and IR frames |
| User pipelines | Add custom OpenCV steps via the GUI |
| Combine operator | Merge RGB mask + IR mask with AND / OR / XOR |
| Background subtraction | Optional MOG2 background subtractor on colour and/or IR |
| YOLO mask | Optional T-hook YOLO box to restrict the detection region |
| Live preview | Side-by-side: original frame, intermediate masks, final mask overlay |
| Export | Saves `analyzer_config.json` (used by all programs) and generates a standalone `analyzer_pipeline_lib.py` |

## Architecture (mixin modules)

| Module | Responsibility |
|---|---|
| `vision_analyzer.py` | Main app class; assembles mixins |
| `config.py` | `analyzer_config.json` schema and defaults |
| `config_io_mixin.py` | Load / save config file |
| `pipeline_ui_mixin.py` | Slider + checkbox widgets for all pipeline parameters |
| `processing_mixin.py` | Applies the HSV/LAB threshold + morphology to each frame |
| `user_pipelines_mixin.py` | GUI for adding/removing custom pipeline steps |
| `export_mixin.py` | Export standalone pipeline as `.py` + `.json` |
| `flowchart_mixin.py` | Render the pipeline as a flowchart diagram |
| `build_examples.py` | Generate example configs for testing |

## Config file

The GUI reads and writes `analyzer_config.json`.
Programs that need cable detection load this file through `analyzer_pipeline_lib.py`
and call `pipe.final_mask(frame, ir, cable_mask_key)` to get the binary cable mask.
