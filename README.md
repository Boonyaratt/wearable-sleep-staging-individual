# Wearable sleep staging

How well can features extracted from a short wearable-signal window identify its sleep stage?

Super AI Engineer · [Explore the notebook](notebooks/main.ipynb)

## What the single validation fold covers

The recorded run reports **validation F1 0.38890 on 20.5% of rows** (cell 25). Stacking and sequence smoothing are optional paths. The saved score comes from the single-fold LightGBM configuration.

## How it works

I used wearable recordings from the Individual Sleep Stage Classification challenge. The pipeline extracts features from channels including blood-volume pulse, acceleration, skin temperature and heart rate to predict the labeled stage.

Window-level statistics describe signal amplitude and variation. FFT features summarize frequency content. The speed-budget override selects LightGBM and evaluates a single fold before fitting on the available training data.

```mermaid
flowchart TD
    n0["Wearable signals"]
    n1["Time windows"]
    n2["Time and FFT features"]
    n3["LightGBM"]
    n4["Stage probabilities"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
```

## Challenge brief

The Individual challenge describes 83 training CSVs containing continuous sensor signals resampled to 16 Hz. Each 30-second training segment shares one sleep-stage label. Each test segment maps to an ID in sample_submission.csv.

One 30-second segment at 16 Hz contains 480 time points per regularly sampled channel. The required prediction belongs to the segment as a whole. The notebook summarizes the samples within each window before estimating a stage, then reports validation coverage alongside F1.

- [Kaggle challenge brief](https://www.kaggle.com/competitions/super-ai-engineer-ss-6-individual-sleep-stage-classification) · [Kaggle data files](https://www.kaggle.com/competitions/super-ai-engineer-ss-6-individual-sleep-stage-classification/data)

## Run the project

Supply the individual challenge signal files and configure the runtime paths in Colab. Run feature extraction and the speed-budget override before training to reproduce the reported evaluation scope.

[Main notebook](notebooks/main.ipynb)

Archived source: `Final_FInal_sleep_stage_ultimate_pipeline.ipynb`. Cell numbers refer to the saved notebook order.
