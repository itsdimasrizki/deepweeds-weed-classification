# Model Export

The trained model is exported into multiple formats.

---

## SavedModel

Purpose

TensorFlow serving and production deployment.

Output

saved_model/

---

## TensorFlow Lite

Purpose

Android, embedded systems, Raspberry Pi.

Output

tflite/model.tflite

---

## TensorFlow.js

Purpose

Browser deployment.

Output

tfjs_model/model.json

tfjs_model/group1-shard1of1.bin

---

## Inference

The exported model is tested using a sample image to verify successful prediction.