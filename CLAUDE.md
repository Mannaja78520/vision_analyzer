# Project rules — Vision Analyzer

## ALWAYS activate this conda env before running anything

This project requires the `intern_muroranIT_py312` conda environment for
every Python command, every smoke test, every `pip install`, every
`python -m` invocation, and every script you run on the user's behalf.

**Activate it like this:**

```bash
source /home/mannaja/miniconda3/etc/profile.d/conda.sh && \
    conda activate intern_muroranIT_py312 && \
    <your command here>
```

Or chain it inside a single Bash tool call:

```bash
source /home/mannaja/miniconda3/etc/profile.d/conda.sh 2>/dev/null && \
    conda activate intern_muroranIT_py312 && \
    python <script.py>
```

Why: this env is the only place with the right versions of OpenCV
(4.13), ultralytics, torch, pyrealsense2, Pillow, and the tk bindings
this project relies on. Running `python` from the base / system env
silently picks up the wrong OpenCV (or no `ultralytics` at all) and the
analyzer either fails to import or produces subtly wrong YOLO results.

If you forget to activate, every subsequent command stays in the wrong
env until you `conda deactivate` and re-run — there is no warning.

## Versioning

This repo keeps **only the latest version** of the analyzer at the repo
root. Older versions are in git history, not in date folders — edit the
files in place and commit; do not create new dated copies.

Version history (now in git):

| Version    | Change |
|------------|--------|
| 2026-05-19 | Examples + test suite, baseline |
| 2026-05-22 | YOLO crop two-stage feature |
| 2026-05-23 | YOLO crop zoom + per-detection band |
| 2026-05-25 | Black-thumbnail fix, per-crop zoom, 6-tile per-det rows, deferred-commit Entries, Settings shadow/Apply |
| 2026-05-26 | Scrollable + pinned-button Settings dialog (fullscreen-safe) |
| 2026-06-02 | Directional **GaussBlur (KX/KY)** — separate X/Y kernels |
| 2026-06-16 | Bug-fix release: dynamic paths, platform font, export example count (17), utf-8 encoding |

Models, videos and pictures are read from `intern_in_MuroranIT/intern_program`
(cloned next to this repo by default; override with the
`VISION_ANALYZER_DATA_DIR` environment variable).

## Entry point

```bash
source /home/mannaja/miniconda3/etc/profile.d/conda.sh && \
    conda activate intern_muroranIT_py312 && \
    \
    python vision_analyzer.py
```

Title bar should read `Vision Analyzer (16 Jun)`. Prefs file is
`~/.vision_analyzer_2026_06_16_prefs.json`.

## Smoke-test the YC views (no GUI required)

```bash
source /home/mannaja/miniconda3/etc/profile.d/conda.sh && \
    conda activate intern_muroranIT_py312 && \
    cd /home/mannaja/vision_analyzer && \
    python -c "
import sys, cv2, tkinter as tk
sys.path.insert(0, '.')
from vision_analyzer import VideoAnalyzer
root = tk.Tk(); root.withdraw()
app = VideoAnalyzer(root)
img = cv2.imread('test_yolo_image.png')
app._process(img, img)
print('OK')
"
```

## YOLO model

Loaded from `/home/mannaja/intern_in_MuroranIT/intern_program/models/drone_t_hook.pt`.
Classes: `0 = crazyfile-drone`, `1 = muroranIT_t-hook`.

## What NOT to do

- Do not run any project command without first activating the
  `intern_muroranIT_py312` conda env.
- Do not create new dated copies of the analyzer — edit in place and
  commit; git keeps the old versions.
- Do not change Tkinter widget classes (e.g. swap `tk.Spinbox` for
  `ttk.Spinbox`) without checking — the deferred-commit pattern and
  the Settings shadow/Apply workflow assume the existing widget
  surface.
