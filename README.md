# Brain Tumor Detection using Deep Learning & Vision Transformer

##Description

This project focuses on detecting brain tumors from MRI images using deep learning techniques.

Two different models were implemented and compared:

* Convolutional Neural Network (CNN)
* Vision Transformer (ViT)

The goal is to classify MRI images into:

* **Tumor (Yes)**
* **No Tumor (No)**

---

##  Features

* Image preprocessing and resizing
* Data augmentation (flip, rotation, zoom)
* Implementation of Vision Transformer (ViT)
* CNN model for comparison
* Handling class imbalance using class weights
* Model evaluation using accuracy & confusion matrix
* Training visualization (loss & accuracy curves)

---

## Technologies Used

* Python
* TensorFlow / Keras
* OpenCV
* NumPy & Pandas
* Scikit-learn
* Matplotlib & Seaborn

---

##Dataset

* Brain Tumor MRI Dataset
* Images categorized into:

  * `yes` → Tumor
  * `no` → No Tumor

---

## Models

### Vision Transformer (ViT)

* Image split into patches
* Patch encoding with positional embeddings
* Multi-head self-attention layers
* Deep transformer architecture

### CNN Model

* Convolution + Pooling layers
* Fully connected layers
* Dropout & Regularization

---

## How to Run

1. Install dependencies:

```bash id="sxk7h3"
pip install tensorflow==2.8.0 tensorflow-addons opencv-python matplotlib seaborn scikit-learn
```

2. Upload dataset:

```bash id="u2wd0m"
brain_tumor.zip
```

3. Run the notebook or script

---

## Model Evaluation

* Accuracy metric used for evaluation
* Confusion Matrix visualization
* Training vs Validation performance comparison

---

## Results

* The models are trained and evaluated on test data
* Performance is visualized using:

  * Loss curves
  * Accuracy curves
  * Confusion matrix

---

## Use Cases

* Medical image classification
* AI-assisted diagnosis
* Computer vision research
* Deep learning experimentation

