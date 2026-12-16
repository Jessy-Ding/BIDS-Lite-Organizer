# BIDS Lite Organizer

A Python desktop app and command-line tool for organizing neuroimaging files into a Brain Imaging Data Structure (BIDS) layout. It matches scans to participant metadata, previews destination paths, and writes a report for each run.

## Quick start

Use Python 3.9 or later with Tkinter for the desktop app. From the repository root, run the following commands in a virtual environment.

```bash
python -m pip install -r requirements.txt
python run_gui.py
```

For a command-line preview, try the bundled [two-participant example](examples/example2_raw_with_phenotype/).

```bash
python -m bids_lite.cli plan --in examples/example2_raw_with_phenotype/input --meta examples/example2_raw_with_phenotype/input/metadata.csv --out demo-output --json plan.json
```

Open `plan.json` to see all three source and destination pairs. Check the participant, modality, and destination for each scan. Two inputs can map to the same path, as [Example 1](examples/example1_basic_raw/) demonstrates.

## Workflow

1. **Validate** a metadata table containing `participant_id` against the input folder.
2. **Plan** the raw or derivative layout. Review filenames before writing files.
3. **Apply** the reviewed settings to a fresh output folder. The default action copies files. Check `participants.tsv`, `dataset_description.json`, and `logs/report.md` in the resulting dataset.

Run `python -m pytest -q bids_lite/tests` to check the CLI and processing engine.

[Four worked examples](examples/EXAMPLES.md) · [Implementation guide](PROJECT_STRUCTURE.md) · [MIT license](LICENSE)

## Origins

Dr. Michael Fox proposed the project, and Dr. Michael Ferguson supervised it at Brigham and Women’s Hospital. It was developed in Northeastern University’s CS5001 course with Prof. Almudena Konrad.
