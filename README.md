# DeepWeeds Weed Species Classification

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.19-FF6F00?logo=tensorflow&logoColor=white)
![Model](https://img.shields.io/badge/Model-EfficientNetB0-4285F4)
![Test Accuracy](https://img.shields.io/badge/Test%20Accuracy-91.97%25-success)

Multiclass image classification of weed species using **transfer learning (EfficientNetB0)** with TensorFlow/Keras, trained on the [DeepWeeds](https://github.com/AlexOlsen/DeepWeeds) dataset. The trained model is exported to **SavedModel**, **TensorFlow Lite**, and **TensorFlow.js** for server, mobile/edge, and browser deployment.

This project was developed as a submission for the Dicoding *Belajar Pengembangan Machine Learning* course.

---

## Highlights

- 9-class classification: 8 weed species + 1 `negative` (no weed) class
- 17,509 field images, stratified 70 / 15 / 15 split
- Two-stage training: frozen backbone, then partial fine-tuning
- Class weighting to handle strong class imbalance (`negative` ≈ 52% of the data)
- **91.97% test accuracy**, 0.90 macro F1, 0.92 weighted F1
- Exported to three deployment formats, plus an inference demo

---

## Dataset

**DeepWeeds** ([Olsen et al., 2019](https://github.com/AlexOlsen/DeepWeeds)) contains field images of weed species found in northern Australia, plus background images without weeds.

| Class | Images |
|---|---:|
| chinee_apple | 1,125 |
| lantana | 1,064 |
| negative | 9,106 |
| parkinsonia | 1,031 |
| parthenium | 1,022 |
| prickly_acacia | 1,062 |
| rubber_vine | 1,009 |
| siam_weed | 1,074 |
| snake_weed | 1,016 |
| **Total** | **17,509** |

| Split | Images |
|---|---:|
| Train (70%) | 12,256 |
| Validation (15%) | 2,626 |
| Test (15%) | 2,627 |

The split is stratified by class (`random_state=42`).

> The dataset is **not included** in this repository. Download it from [Kaggle](https://www.kaggle.com/datasets/imsparsh/deepweeds) (or the [official DeepWeeds repository](https://github.com/AlexOlsen/DeepWeeds)) and place the files in an `images/` folder (see [Getting Started](#getting-started)).

---

## Model

Built with the Keras `Sequential` API on top of an ImageNet-pretrained EfficientNetB0 backbone:

```text
Input (224 × 224 × 3)
 └─ EfficientNet preprocess_input
 └─ EfficientNetB0 (ImageNet weights, feature extractor)
 └─ Conv2D 128 filters, 3×3, ReLU
 └─ MaxPooling2D 2×2
 └─ GlobalAveragePooling2D
 └─ Dropout 0.2
 └─ Dense 256, ReLU, L2 (1e-4)
 └─ Dropout 0.2
 └─ Dense 9, Softmax
```

Total parameters: **5,559,596**. Mixed precision (`mixed_float16`) is enabled during training.

### Training strategy

| Stage | Setup |
|---|---|
| 1. Feature extraction | Backbone frozen, Adam (lr = 1e-3), up to 20 epochs |
| 2. Fine-tuning | Last 100 backbone layers unfrozen (BatchNorm kept frozen), Adam (lr = 2e-5), up to 40 epochs |

Shared settings:

- **Data augmentation** (train only): horizontal flip, rotation (0.15), zoom (0.15), contrast (0.15), translation (0.1)
- **Class weights**: `balanced`, computed from the training split
- **Callbacks**: `EarlyStopping` (val_loss, best weights restored), `ModelCheckpoint`, `ReduceLROnPlateau`
- **Input**: 224 × 224, batch size 64

The fine-tuned model reached a lower validation loss than the frozen-backbone model (0.3043 vs 0.3181), so it was kept as the final model.

---

## Results

Evaluated on the held-out test set (2,627 images):

| Metric | Value |
|---|---:|
| Test accuracy | **91.97%** |
| Test loss | 0.2739 |
| Macro F1 | 0.8999 |
| Weighted F1 | 0.9198 |

| Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| chinee_apple | 0.8688 | 0.8225 | 0.8450 | 169 |
| lantana | 0.8407 | 0.9563 | 0.8947 | 160 |
| negative | 0.9592 | 0.9290 | 0.9438 | 1366 |
| parkinsonia | 0.9557 | 0.9742 | 0.9649 | 155 |
| parthenium | 0.9420 | 0.8497 | 0.8935 | 153 |
| prickly_acacia | 0.8951 | 0.9062 | 0.9006 | 160 |
| rubber_vine | 0.8909 | 0.9735 | 0.9304 | 151 |
| siam_weed | 0.8061 | 0.9814 | 0.8852 | 161 |
| snake_weed | 0.8671 | 0.8158 | 0.8407 | 152 |

`parkinsonia` and `negative` are the easiest classes, while `chinee_apple` and `snake_weed` are the hardest to separate.

---

## Exported Models

| Format | Location | Size | Use case |
|---|---|---:|---|
| TensorFlow SavedModel | `saved_model/` | — | TensorFlow Serving, server deployment |
| TensorFlow Lite | `tflite/model.tflite` | ~10.8 MB | Android, embedded devices |
| TensorFlow Lite (quantized) | `tflite/model_quantized.tflite` | ~8.5 MB | Smaller, faster edge inference |
| TensorFlow.js | `tfjs_model/model.json` + `group1-shard1of1.bin` | ~16.9 MB | In-browser inference |

Class labels (in index order) are stored in `tflite/label.txt`.

---

## Repository Structure

```text
.
├── docs/                  # Project documentation (PRD, dataset, architecture, ...)
├── saved_model/           # TensorFlow SavedModel export
├── tflite/                # TFLite models + label.txt
├── tfjs_model/            # TensorFlow.js model
├── notebook.ipynb         # Full pipeline: EDA → training → evaluation → export → inference
├── requirement.txt
└── README.md
```

Running the notebook also generates `images/`, `dataset/`, `dataset_split/`, `checkpoints/`, and `best_model.keras` locally.

---

## Getting Started

**1. Clone the repository**

```bash
git clone https://github.com/itsdimasrizki/deepweeds-weed-classification.git
cd deepweeds-weed-classification
```

**2. Install dependencies**

```bash
pip install -r requirement.txt
```

**3. Download the dataset**

Download the dataset from [Kaggle: DeepWeeds](https://www.kaggle.com/datasets/imsparsh/deepweeds). The official source is the [DeepWeeds GitHub repository](https://github.com/AlexOlsen/DeepWeeds), which links to the images archive and `labels.csv`.

The notebook expects the files to be placed as:

```text
images/
├── images.zip
└── labels.csv
```

If your download contains already-extracted images, zip them into `images.zip` (or adjust `IMAGES_ZIP` / `EXTRACT_DIR` in the notebook's setup cell).

**4. Run the notebook**

```bash
jupyter notebook notebook.ipynb
```

Run all cells in order. The notebook also detects Google Colab and Kaggle environments. On Colab, mount Google Drive and adjust the paths in the setup cells.

Tested with Python 3.11 and TensorFlow 2.19 on an NVIDIA GPU (GPU recommended for training).

---

## Pipeline Overview

1. **Dataset exploration**: class distribution, missing-file check, sample images
2. **Preprocessing**: per-class folder structure, stratified split, `tf.data` pipeline
3. **Model development**: EfficientNetB0 + custom Conv2D/MaxPooling head
4. **Training**: frozen-backbone stage, then fine-tuning
5. **Evaluation**: accuracy/loss curves, classification report, confusion matrix
6. **Export**: SavedModel, TFLite (float and quantized), TensorFlow.js
7. **Inference demo**: prediction on an unseen test image with per-class confidence

---

## Documentation

More details are available in the [`docs/`](docs/) folder:

`01_PRD.md` · `02_DATASET.md` · `03_MODEL_ARCHITECTURE.md` · `04_EXPERIMENT_LOG.md` · `05_DEPLOYMENT.md` · `06_PROJECT_TIMELINE.md` · `07_SUBMISSION_CHECKLIST.md`

---

## Acknowledgements

- **DeepWeeds** dataset: A. Olsen et al., *"DeepWeeds: A Multiclass Weed Species Image Dataset for Deep Learning"*, Scientific Reports, 2019.
- [Dicoding Indonesia](https://www.dicoding.com/) for the *Belajar Pengembangan Machine Learning* course.

## License

This project is intended for educational purposes as part of a Dicoding Machine Learning submission. Please refer to the DeepWeeds repository for the dataset's own license and usage terms.

## Author

**Dimas Rizki** · [@itsdimasrizki](https://github.com/itsdimasrizki)
