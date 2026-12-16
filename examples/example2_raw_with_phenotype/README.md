# Raw scans and phenotype tables

The metadata lists two participants and a session for each. The plan contains three scans with distinct destinations.

Run the preview from the repository root and inspect [the metadata](input/metadata.csv) alongside the full plan.

```bash
python -m bids_lite.cli plan --in examples/example2_raw_with_phenotype/input --meta examples/example2_raw_with_phenotype/input/metadata.csv --out demo-2 --json plan-2.json
```

After reviewing the plan, copy the files into a fresh output directory.

```bash
python -m bids_lite.cli apply --in examples/example2_raw_with_phenotype/input --meta examples/example2_raw_with_phenotype/input/metadata.csv --out demo-2 --phenotype examples/example2_raw_with_phenotype/input/clinical_data.csv --phenotype examples/example2_raw_with_phenotype/input/demographics.tsv
```

The two `--phenotype` arguments copy the clinical and demographic tables into `phenotype/`. Inspect `participants.tsv` and the three scan paths in `logs/report.md`.

[All examples](../EXAMPLES.md) · [Saved output](output/)
