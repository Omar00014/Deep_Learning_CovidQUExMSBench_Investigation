# Deep_Learning_CovidQUExMSBench_Investigation
Deep learning within the healthcare sector exam protfolio - Unet experiment notebook

# Does Augmentation Robustness Transfer? A U-Net Study of COVID-19 Infection Segmentation in Chest X-rays

This repository trains and evaluates a U-Net under four augmentation policies (none, rotation, contrast and combined) on CovidQUExMSBench at 128×128 pixels.

## Research question

To what extent does training-time rotation and contrast augmentation improve the robustness of a U-Net for COVID-19 infection segmentation in chest X-rays, both to the transformations used in training and to image corruptions not seen during training?

## Contents

`CovidQUExMSBench_Unet_experiment.ipynb` covers data loading, training, evaluation, statistics and figures.

## Setup

The notebook is written for Google Colab with a GPU (tested on a T4). The first cell installs the dependencies:

```
pip install medsegbench scipy pandas matplotlib pillow
```

PyTorch and NumPy are preinstalled in Colab. The dataset is downloaded through `medsegbench` on the first run.

## Running

1. Open the notebook in Colab and select a GPU runtime.
2. Run all cells. Set `QUICK_TEST = True` first for a short 2-epoch run.

Data, checkpoints and results are stored in `MyDrive/CovidQUExMSBench_Robustness_Study/`. Completed runs are skipped on rerun. The full experiment is 20 runs of about 2.5–5 minutes each, plus evaluation.

## Experiment

| Setting | Value |
|---|---|
| Split (train / validation / test) | 1,864 / 466 / 583 |
| Seeds | 0–4 |
| Loss | BCE + soft Dice |
| Optimiser | Adam, learning rate 0.001, cosine schedule |
| Batch size | 16 |
| Epochs | Up to 50, early stopping with patience 12 |
| Rotation augmentation | ±15°, probability 0.5 |
| Contrast augmentation | Factor 0.6–1.4, probability 0.5 |

Models are tested under 22 conditions: clean images, contrast, rotation, Gaussian noise, Gaussian blur, JPEG compression, lower resolution and two combinations.

## Results

Mean test Dice over five seeds:

| Condition | None | Rotation | Contrast | Combined |
|---|---|---|---|---|
| Clean | 0.760 | 0.770 | 0.759 | 0.771 |
| Contrast ×0.6 | 0.741 | 0.755 | 0.749 | 0.766 |
| Rotation 20° | 0.662 | 0.734 | 0.667 | 0.731 |
| Blur σ = 1.5 | 0.649 | 0.688 | 0.685 | 0.690 |
| Noise σ = 0.05 | 0.586 | 0.595 | 0.584 | 0.600 |
| JPEG quality 15 | 0.697 | 0.693 | 0.689 | 0.690 |

Rotation augmentation improved robustness to rotation and, to a smaller degree, to mild blur and lower resolution. It did not give a consistent improvement under strong noise or heavy JPEG compression.

## Limitations

- The corruptions are synthetic and do not model a particular scanner or hospital.
- All images are COVID-19 positive, so the task is segmentation, not diagnosis.
- Early stopping ended every run before the 50-epoch schedule was complete.

## Data

CovidQUExMSBench is distributed through [MedSegBench](https://github.com/zekikus/MedSegBench) and is derived from COVID-QU-Ex and QaTa-COV19. The dataset is not included in this repository; check the terms of the original sources before reusing it.

<br><br><br>
# Some of the results I got when running the experiment:
<br><br>
<img width="989" height="440" alt="Performance degradation" src="https://github.com/user-attachments/assets/00c5c03f-5a25-400b-8757-fe43409b2307" />
<br><br>
<img width="1576" height="409" alt="Dice" src="https://github.com/user-attachments/assets/0d4145c7-d2d3-485a-b085-45780fbffe46" />
<br><br>
<img width="483" height="461" alt="Screenshot 2026-12-30 142011" src="https://github.com/user-attachments/assets/d13b6259-607f-4b7b-bc87-09979d857d11" />
<br><br>
<img width="473" height="413" alt="Screenshot 2026-12-30 142032" src="https://github.com/user-attachments/assets/17054591-d7b1-477e-986e-24e6fc521ac8" />
<br><br>
<img width="676" height="275" alt="Screenshot 2026-12-30 142038" src="https://github.com/user-attachments/assets/9313b093-91e7-4408-9b73-c9decbb176a0" />


