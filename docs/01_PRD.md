# Product Requirement Document

## Project Title

Image Classification using Convolutional Neural Networks

---

# Background

Image classification is one of the most fundamental tasks in computer vision. By training a Convolutional Neural Network (CNN), a computer can automatically recognize visual patterns and classify images into predefined categories.

This project is developed as the final submission for the Dicoding "Belajar Pengembangan Machine Learning" course. The implementation focuses on building a CNN model from scratch using TensorFlow/Keras and exporting the trained model into multiple deployment formats.

---

# Objectives

The project aims to:

- Develop a CNN image classification model.
- Achieve high classification performance.
- Export the trained model into multiple TensorFlow formats.
- Demonstrate image inference using the trained model.
- Produce complete project documentation.

---

# Functional Requirements

The project must:

- Load an image dataset.
- Split the dataset into training, validation, and testing sets.
- Perform preprocessing.
- Train a CNN model.
- Evaluate model performance.
- Generate accuracy and loss plots.
- Save the trained model.
- Perform inference on unseen images.

---

# Non-Functional Requirements

- Python 3.12+
- TensorFlow 2.x
- Google Colab compatible
- Reproducible notebook
- Well documented

---

# Success Criteria

- Dataset contains at least 1000 images.
- Minimum three image classes.
- Sequential CNN architecture.
- Uses Conv2D and MaxPooling2D.
- Validation accuracy above 95%.
- SavedModel generated.
- TensorFlow Lite generated.
- TensorFlow.js generated.
- Inference successfully demonstrated.