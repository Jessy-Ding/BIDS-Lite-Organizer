# BIDS Lite Organizer

Organize neuroimaging files into a BIDS directory structure using a metadata CSV with a `participant_id` column. Use Python 3.9 or later.

```bash
python -m pip install -r requirements.txt
python run_gui.py
```

Preview changes with `python -m bids_lite.cli plan --in ./input_data --meta ./metadata.csv --out ./bids_out`.

[Examples](examples/) · [MIT license](LICENSE)

Project idea by Dr. Michael Fox, supervised by Dr. Michael Ferguson at Brigham and Women’s Hospital. Developed in CS5001 at Northeastern University with Prof. Almudena Konrad.

[Detailed guide](https://github.com/Jessy-Ding/BIDS-Lite-Organizer/blob/a2cc76b32280e895d5ef0251b2336c508f600a9d/README.md)
