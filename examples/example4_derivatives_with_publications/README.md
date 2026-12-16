# Publication files

Two lesion images belong to the analysis pipeline. A connectivity matrix and a circuit image accompany the publication.

Run the preview from the repository root and inspect [the metadata](input/metadata.csv) alongside the full plan.

```bash
python -m bids_lite.cli plan --in examples/example4_derivatives_with_publications/input --meta examples/example4_derivatives_with_publications/input/metadata.csv --out demo-4 --dataset-type derivatives --pipeline-name insomnia_lesion_tracing --json plan-4.json
```

After reviewing the plan, copy the files into a fresh output directory.

```bash
python -m bids_lite.cli apply --in examples/example4_derivatives_with_publications/input --meta examples/example4_derivatives_with_publications/input/metadata.csv --out demo-4 --dataset-type derivatives --pipeline-name insomnia_lesion_tracing --publication examples/example4_derivatives_with_publications/input/circuit_results.nii.gz --publication examples/example4_derivatives_with_publications/input/connectivity_matrix.csv
```

The images go under `derivatives/insomnia_lesion_tracing/`. The two `--publication` arguments copy supporting files to `derivatives/publications/insomnia_lesion_tracing/`.

[All examples](../EXAMPLES.md) · [Saved output](output/)
