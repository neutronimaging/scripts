The scripts repository is intended for python and matlab scripts.

Scripts added here should have a general purpose and a description how to use them.

## Environment and command-line tools

The Python environment is defined in `pixi.toml` (`pixi install`). The command-line tools in
`python/nitools` run as Pixi tasks from any directory; arguments after the task name go to the script,
and relative paths are resolved from the directory you run `pixi` in (use `--manifest-path` to point at
this repository's `pixi.toml` from elsewhere):

| Task | Script | Purpose |
|------|--------|---------|
| `pixi run projection-list` | `projection_list.py` | (angle, filename) list for MuhRec from FITS headers |
| `pixi run rotate-projections` | `rotate_projections.py` | rotate a numbered image sequence |
| `pixi run bm4d-denoise` | `bm3ddenoising.py` | block-wise BM4D denoising of a TIFF stack |

`pixi run <task> --help` shows the options of each tool.
