# Explainable Vision Transformer for Crop Disease Detection

Comparing a ResNet CNN with a Vision Transformer for detecting crop diseases from leaf images, explaining what each model looks at, and testing whether they still work on real-world photos.

**Author:** Sasidhar Sure · MSc Cloud Computing (Distinction), University of Leicester

## Data

- **PlantVillage**: 54,306 lab-condition leaf images, 38 classes (stratified 70 / 15 / 15 split).
- **PlantDoc**: 2,598 real-world leaf images, 27 classes, used only as an out-of-distribution test.

## Method

| Level | Focus |
| --- | --- |
| 1 | Reproducible setup, direct data loading, exploratory analysis |
| 2 | Baseline: fine-tuned ResNet CNN |
| 3 | Fine-tuned Vision Transformer under a matched training budget |
| 4 | Explainability: Grad-CAM (CNN) and attention rollout (ViT) |
| 5 | Generalisation test on PlantDoc |
| 6 | Final comparison and conclusions |

## Results

Results tables and figures are added after the full training run.

## How to run

Open `Crop_Disease_ViT_vs_ResNet.ipynb` in Google Colab with a GPU runtime and run all cells.

## Tech stack

Python · PyTorch · torchvision · Hugging Face · Grad-CAM · Matplotlib · Google Colab
