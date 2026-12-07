# COVID-19 Chest X-ray Classification Using CNN

This project explores a Convolutional Neural Network (CNN) for classifying chest X-ray images into **COVID** and **Normal** categories.

## Repository organization

- **[Code](Code/README.md)** – implementation notes and notebook location.
- **[Workflow](Workflow/README.md)** – end-to-end project workflow.
- **[Main notebook](Covid_19_Image_Classification.ipynb)** – original CNN implementation.
- **Dataset files** – `CovidImages .npy` and `CovidLabels.csv` are retained at the repository root so existing notebook file paths are not broken.

## Project summary

The dataset contains 251 RGB images at 128 × 128 pixels. Pixel values are normalized from 0–255 to 0–1, and the data is split into 70% training, 15% validation, and 15% testing using stratified sampling.

Two CNN models are compared. Model 1 reaches 100% training accuracy and 97.37% validation accuracy, which may indicate overfitting. Model 2 reaches 96% training accuracy, 97.37% validation accuracy, and 94.1% COVID recall. The simpler two-convolution-layer model is selected as the final model due to its lower complexity and better generalization balance.

## Workflow

Load images and labels → preprocess and normalize → split data → build CNN models → train → validate and compare → evaluate → review metrics → classify an image as COVID or Normal.

## Important medical disclaimer

This is an educational machine-learning project, not a medical diagnostic system. Predictions must not be used to diagnose or rule out COVID-19. Chest X-rays must be interpreted by qualified healthcare professionals.
