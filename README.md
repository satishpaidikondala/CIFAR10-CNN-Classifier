# CIFAR-10 CNN Classifier

## Project Objective

Build and train a Convolutional Neural Network (CNN) from scratch to classify images from the CIFAR-10 dataset (10 classes: airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck). The goal is to achieve >75% test accuracy using advanced techniques like Data Augmentation and Learning Rate Scheduling.

## Final CNN Architecture

- **Input Layer:** 32x32x3 RGB images.
- **Conv Block 1:** 2x Conv2D (32 filters), BatchNormalization, MaxPooling, Dropout (0.2).
- **Conv Block 2:** 2x Conv2D (64 filters), BatchNormalization, MaxPooling, Dropout (0.3).
- **Conv Block 3:** 1x Conv2D (128 filters), BatchNormalization, MaxPooling, Dropout (0.4).
- **Dense Head:** Flatten, Dense (128 units, ReLU), BatchNormalization, Dropout (0.5).
- **Output:** Dense (10 units, Softmax).

## Data Augmentation Strategy

To prevent overfitting, the following real-time augmentations were used:

- Random rotations (15°)
- Random horizontal flips
- Width and height shifts (10%)

## Setup and Usage

1. **Clone the Repo:** `git clone <your-repo-link>`
2. **Install Dependencies:** `pip install -r requirements.txt`
3. **Run Notebook:** Open `notebooks/CIFAR10_Image_Classification.ipynb` and execute all cells.
4. **Pre-trained Model:** The best weights are saved in `models/best_model.h5`.

## 🚀 How to Run

1. **Quick Evaluation:** - Ensure `models/best_model.h5` is in the directory.
   - Run the notebook; it will automatically detect the file and skip the 50-epoch training, showing you the final 75%+ results immediately.
2. **Full Training:** - Delete the `models/best_model.h5` file.
   - Run all cells. Note: Training takes ~15 mins on GPU (Colab) or ~2 hours on a standard CPU.
