# Detect a path collision

The input has seven images across three participants. The metadata omits sessions, so the organizer uses `ses-01` for this raw dataset.

Run the preview from the repository root and inspect [the metadata](input/metadata.csv) alongside the full plan.

```bash
python -m bids_lite.cli plan --in examples/example1_basic_raw/input --meta examples/example1_basic_raw/input/metadata.csv --out demo-1 --json plan-1.json
```

The preview lists seven operations but only six distinct destinations. Both `patient_001/T1w_scan.nii.gz` and `patient_001/fMRI_rest.nii.gz` map to `sub-001/ses-01/anat/sub-001_ses-01_t1w.nii.gz`. The second copy could overwrite the first. Stop at the preview and resolve the modality and naming conflict before applying this dataset.

[All examples](../EXAMPLES.md) · [Saved output](output/)
