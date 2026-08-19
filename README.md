# Cats vs Dogs CNN Image Classification Project

This project is built for **Project 1 AIML: Image Classification Using Convolutional Neural Networks (CNNs)**.

## Project Objective

Build a CNN-based image classifier that can identify whether an image belongs to the **Cat** or **Dog** category using TensorFlow/Keras.

## Dataset Structure

The notebook expects the dataset in this format:

```text
dataset/
  PetImages/
    Cat/
    Dog/
```

During execution, the notebook creates a TensorFlow-safe copy here:

```text
dataset_clean/
  PetImages/
    Cat/
    Dog/
```

This avoids decode errors caused by palette-mode, CMYK, truncated, or otherwise TensorFlow-incompatible images in the original dataset.

## Main Deliverables

- `Cats_vs_Dogs_CNN_Project.ipynb` - complete Jupyter notebook with headings, comments, training, evaluation, predictions, and model export.
- `models/cats_vs_dogs_cnn.h5` - saved model generated after running the notebook.
- `reports/learning_outcomes.md` - 5-7 line summary report.
- `requirements.txt` - dependencies required to run the project.

## How to Run

Use Python 3.10, 3.11, or 3.12 for best TensorFlow compatibility.

1. Open `Cats_vs_Dogs_CNN_Project.ipynb` in Jupyter Notebook, JupyterLab, VS Code, or Google Colab.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run all notebook cells from top to bottom.
4. After training, the saved models will be available in the `models/` folder.

## Requirement Coverage

The notebook includes dataset loading, clean dataset creation, image resizing, train/validation/test split, normalization, data augmentation, CNN model creation, dropout, Softmax output, 15-epoch training, callbacks, accuracy/loss graphs, final evaluation, new image prediction, model saving, and a short learning summary.
