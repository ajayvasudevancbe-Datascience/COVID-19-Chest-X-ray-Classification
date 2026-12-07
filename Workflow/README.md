# Workflow

## COVID-19 Chest X-ray Classification Workflow

```text
Start
  |
  v
Load chest X-ray images and labels
  |
  v
Inspect and preprocess images
  |
  v
Normalize pixel values (0–255 to 0–1)
  |
  v
Create stratified train / validation / test splits
  |
  v
Build CNN models
  |
  v
Train models on training data
  |
  v
Validate and compare model performance
  |
  v
Evaluate the selected model on test data
  |
  v
Review accuracy, recall and possible overfitting
  |
  v
COVID / Normal model prediction
  |
  v
End
```

## Notes
- The project uses a CNN for image classification.
- The classes described in the project are COVID and Normal.
- Model predictions are experimental and must not be used as a medical diagnosis.
- A qualified healthcare professional must interpret chest X-rays.
