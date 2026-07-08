# CNN Model Design

## Framework

TensorFlow

Keras Sequential API

---

## Model Flow

Input

↓

Conv2D

↓

ReLU

↓

MaxPooling2D

↓

Conv2D

↓

ReLU

↓

MaxPooling2D

↓

Conv2D

↓

ReLU

↓

MaxPooling2D

↓

Flatten

↓

Dense

↓

Dropout

↓

Output Layer (Softmax)

---

## Training Configuration

Loss Function

Categorical Crossentropy

Optimizer

Adam

Metrics

Accuracy

---

## Callback

- EarlyStopping
- ModelCheckpoint
- ReduceLROnPlateau

---

## Output

Best Model

Training History

Evaluation Metrics