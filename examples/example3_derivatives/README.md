# Derivative images

The planner matches four images to participant identifiers in the metadata. Check the inferred modalities carefully. A filename such as `Ahmed.nii.gz` provides little information about the scan type.

Run the preview from the repository root and inspect [the metadata](input/metadata.csv) alongside the full plan.

```bash
python -m bids_lite.cli plan --in examples/example3_derivatives/input --meta examples/example3_derivatives/input/metadata.csv --out demo-3 --dataset-type derivatives --pipeline-name lesion_analysis --json plan-3.json
```

After reviewing the plan, copy the files into a fresh output directory.

```bash
python -m bids_lite.cli apply --in examples/example3_derivatives/input --meta examples/example3_derivatives/input/metadata.csv --out demo-3 --dataset-type derivatives --pipeline-name lesion_analysis
```

Check `derivatives/lesion_analysis/` for participant folders, `participants.tsv`, and `logs/report.md`. With this metadata, the planner writes files directly under the participant’s modality folder.

[All examples](../EXAMPLES.md) · [Saved output](output/)
