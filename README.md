# Cats vs Dogs CNN Classifier

A complete AIML internship mini project that uses a Convolutional Neural Network (CNN) to classify images as **Cat** or **Dog**. The project follows the required workflow from the assignment: image preprocessing, data augmentation, CNN model building, training, validation, evaluation, prediction, model export, and learning summary.

## Project Overview

Image classification is one of the most common Computer Vision tasks. In this project, a CNN learns visual patterns such as edges, shapes, textures, and object-level features from cat and dog images. The trained model then uses those learned features to predict the correct class for unseen images.

## Objective

Build a simple but effective binary image classification model using **TensorFlow/Keras** that can classify images into:

- Cat
- Dog

## Dataset

The project includes a TensorFlow-ready cleaned dataset:

```text
dataset_clean/
  PetImages/
    Cat/
    Dog/
```

The cleaned dataset contains:

| Class | Images |
|---|---:|
| Cat | 12,499 |
| Dog | 12,499 |
| Total | 24,998 |

The notebook also supports the original dataset structure:

```text
dataset/
  PetImages/
    Cat/
    Dog/
```

During execution, the notebook creates/uses `dataset_clean` so TensorFlow receives standard RGB JPEG images and avoids decode errors from incompatible image modes.

## Technologies Used

- Python
- TensorFlow/Keras
- NumPy
- Matplotlib
- Pillow
- Jupyter Notebook

## Project Workflow

1. Import required libraries
2. Load the Cats vs Dogs image dataset
3. Clean and convert images to TensorFlow-compatible RGB JPEG format
4. Resize images to a fixed input size
5. Split data into training, validation, and testing sets
6. Apply data augmentation
7. Build a CNN using convolution, pooling, dense, dropout, and Softmax layers
8. Train the model for 15 epochs with callbacks
9. Plot training/validation accuracy and loss curves
10. Evaluate final model performance on test data
11. Predict labels for new images
12. Save the trained model
13. Summarize learning outcomes

## Model Architecture

The CNN model includes:

- Image augmentation layer
- Pixel normalization layer
- Multiple `Conv2D` layers for feature extraction
- `MaxPooling2D` layers for spatial downsampling
- `Flatten` layer
- Dense hidden layer
- Dropout layer to reduce overfitting
- Softmax output layer for class probabilities

## Main Files

| File/Folder | Purpose |
|---|---|
| `Cats_vs_Dogs_CNN_Project.ipynb` | Complete project notebook with code, headings, comments, graphs, predictions, and summary |
| `dataset_clean/` | Cleaned image dataset used by the notebook |
| `reports/learning_outcomes.md` | 5-7 line summary report |
| `requirements.txt` | Python dependencies |
| `.gitignore` | Git ignore rules |

## How to Run

Use Python **3.10, 3.11, or 3.12** for best TensorFlow compatibility.

Install dependencies:

```bash
pip install -r requirements.txt
```

Open and run:

```text
Cats_vs_Dogs_CNN_Project.ipynb
```

Run the notebook cells from top to bottom. After training, the model will be saved inside the `models/` folder.

## Expected Output

The notebook produces:

- Dataset class counts
- Sample training image visualization
- Augmented image visualization
- CNN model summary
- Training and validation accuracy/loss curves
- Final test accuracy and loss
- Prediction examples with confidence scores
- Saved `.keras` and `.h5` model files

## Requirement Coverage

| Requirement | Status |
|---|---|
| Image dataset loading | Done |
| Image resizing | Done |
| Pixel normalization | Done |
| Train/test split | Done |
| Data augmentation | Done |
| CNN architecture | Done |
| Convolution and pooling layers | Done |
| Dropout | Done |
| Softmax output | Done |
| 10-20 epoch training | Done, 15 epochs |
| Accuracy and loss graphs | Done |
| Final model evaluation | Done |
| New image prediction | Done |
| Model saving/export | Done |
| 5-7 line learning summary | Done |

## Learning Outcomes

This project demonstrates how CNNs learn useful visual features directly from image data. It covers the full image classification pipeline, from dataset preparation to model export. The project also shows how augmentation and dropout can help reduce overfitting. Training curves are used to understand model behavior across epochs. Finally, the saved model can be reused later for predictions on new cat and dog images.
