# How the organizer works

The [Tkinter interface](ui/app.py) and [Click CLI](bids_lite/cli.py) share a [processing engine](bids_lite/engine/).

| Stage | Implementation | Responsibility |
| --- | --- | --- |
| Read and check | [Validator](bids_lite/engine/validator.py), [checklist](bids_lite/engine/checklist.py) | Read participant metadata, check required fields, and look for matching files. |
| Normalize | [Normalizer](bids_lite/engine/normalizer.py) | Prepare participant and session identifiers for paths. |
| Plan | [Planner](bids_lite/engine/planner.py) | Match scans, infer modalities, and construct output paths. |
| Write | [Writer](bids_lite/engine/writer.py) | Copy files and write dataset metadata, participant tables, and an operation report. |

## Review a plan

The CLI prints up to five operations. Use `plan --json plan.json` with the input, metadata, and output arguments to inspect every mapping. Check for duplicate destinations and incorrect scan types. The built-in checks cover a subset of BIDS requirements.

The `apply` command recomputes the plan from the inputs. Keep those files and settings consistent with the preview. A successful copy count can exceed the number of distinct files on disk if destination paths overlap.

[Example workflows](examples/EXAMPLES.md) · [Engine and CLI tests](bids_lite/tests/) · [Platform checks](scripts/test_all_platforms.py)
