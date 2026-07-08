# DeepWeeds Image Classification using TensorFlow

## Overview

This project implements a multiclass image classification model using TensorFlow/Keras to recognize weed species from the DeepWeeds dataset. The project was developed as a submission for the **Dicoding Machine Learning** course.

The complete pipeline includes:

* Dataset preparation
* Data preprocessing
* Model training
* Model evaluation
* Model export (SavedModel, TensorFlow Lite, TensorFlow.js)
* Image inference demonstration

---

# Dataset

**Dataset:** DeepWeeds
`https://github.com/AlexOlsen/DeepWeeds/tree/master`

The dataset contains images of nine classes:

* chinee_apple
* lantana
* negative
* parkinsonia
* parthenium
* prickly_acacia
* rubber_vine
* siam_weed
* snake_weed

Dataset split:

* Training: 70%
* Validation: 15%
* Testing: 15%

---

# Project Structure

```text
.
├── best_model.keras
├── checkpoints/
├── dataset/
├── dataset_split/
├── docs/
├── images/
├── notebook.ipynb
├── README.md
├── requirement.txt
├── saved_model/
├── tfjs_model/
└── tflite/
```

---

# Project Workflow

1. Dataset Exploration
2. Data Preprocessing
3. Dataset Splitting
4. Model Development
5. Model Training
6. Model Evaluation
7. Model Export
8. Image Inference

---

# Model Features

* TensorFlow / Keras
* Image preprocessing
* Data augmentation
* EarlyStopping callback
* ModelCheckpoint callback
* ReduceLROnPlateau callback

---

# Evaluation

The notebook includes:

* Training Accuracy
* Validation Accuracy
* Accuracy Curve
* Loss Curve
* Confusion Matrix
* Classification Report

---

# Exported Models

The trained model is exported into multiple deployment formats.

## SavedModel

```text
saved_model/
```

## TensorFlow Lite

```text
tflite/model.tflite
tflite/model_quantized.tflite
```

## TensorFlow.js

```text
tfjs_model/model.json
```

---

# Inference

The notebook demonstrates inference on unseen images by:

* Loading the exported model
* Preprocessing the input image
* Predicting the image class
* Displaying prediction confidence

---

# Requirements

Main libraries used:

* TensorFlow
* NumPy
* Matplotlib
* Pandas
* scikit-learn
* Pillow

Install dependencies:

```bash
pip install -r requirement.txt
```

---

# Running the Project

1. Clone the repository.

```bash
git clone <repository-url>
```

2. Install dependencies.

```bash
pip install -r requirement.txt
```

3. Open the notebook.

```bash
jupyter notebook notebook.ipynb
```

or

```bash
Google Colab
```

4. Run all notebook cells sequentially.

---

# Documentation

Additional documentation is available in the `docs/` directory.

* 01_PRD.md
* 02_DATASET.md
* 03_MODEL_ARCHITECTURE.md
* 04_EXPERIMENT_LOG.md
* 05_DEPLOYMENT.md
* 06_PROJECT_TIMELINE.md
* 07_SUBMISSION_CHECKLIST.md

---

# Output

After execution, the project produces:

* Trained Keras model
* SavedModel
* TensorFlow Lite model
* Quantized TensorFlow Lite model
* TensorFlow.js model
* Evaluation metrics
* Prediction results

---

# License

This project is intended for educational purposes as part of a Dicoding Machine Learning submission.
