# Butterflies Identification with ResNet50

This repository contains a butterfly image classification project based on a pretrained `ResNet50` model in PyTorch. The project was developed from a course notebook assignment and focuses on classifying butterfly images into the top 9 most frequent species plus an `other` class.

## Project Overview

- Model: `torchvision.models.resnet50`
- Pretrained weights: `ResNet50_Weights.IMAGENET1K_V2`
- Task type: 10-class single-label image classification
- Framework: PyTorch
- Input size: `224 x 224`
- Optimizer: `Adam`
- Loss: `CrossEntropyLoss`
- Learning rate: `1e-4`
- Weight decay: `1e-4`
- Training batch size: `144`
- Early stopping: triggered at epoch 5 in the recorded run

## Classes

The final prediction file includes probabilities for:

- `Danaus plexippus`
- `Vanessa atalanta`
- `Dione vanillae`
- `Aglais io`
- `Pararge aegeria`
- `Vanessa virginiensis`
- `Vanessa cardui`
- `Nymphalis antiopa`
- `Danaus gilippus`
- `other`

## Repository Contents

- `project2.ipynb`: main notebook containing data preparation, dataset class, model setup, training loop, and test prediction generation
- `train-onehot.csv`: one-hot encoded training labels for the top-9 species plus `other`
- `validation-onehot.csv`: one-hot encoded validation labels
- `test-predictions.csv`: predicted class probabilities for the test set
- `requirements.txt`: Python dependencies used by the notebook

## Dataset

The original butterfly image dataset is not stored in this repository because it is very large. The notebook expects the original course dataset to exist externally, for example at:

```text
/projectnb/dl4ds/materials/datasets/butterflies
```

That external dataset provides files such as:

- `train.csv`
- `validation.csv`
- `test.csv`
- image files referenced by `image_path`

This repository only includes the derived CSV files needed for the assignment workflow and the final prediction output.

## How to Run

1. Create and activate a Python environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Make sure the original butterfly dataset is available locally and update the dataset path in `project2.ipynb` if needed.
4. Run the notebook from top to bottom.

## Results Snapshot

From the recorded notebook run:

- Training accuracy reached about `0.958`
- Validation accuracy reached about `0.885`
- Validation loss at early stopping was about `0.3949`

## Notes

- The implementation uses transfer learning by replacing the final fully connected layer of ResNet50 with a 10-output linear layer.
- Images are resized to `224 x 224` before conversion to tensors.
- The original image dataset and any trained weight checkpoints are intentionally not committed to keep the repository lightweight.

## Suggested Upload Set

For a clean GitHub submission, the recommended files to upload are:

- `README.md`
- `project2.ipynb`
- `train-onehot.csv`
- `validation-onehot.csv`
- `test-predictions.csv`
- `requirements.txt`
- `.gitignore`
