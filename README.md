# HANDWRITTEN WORD RECOGNITION AI

---

PROJECT OVERVIEW

This project implements a deep learning model for handwritten word recognition using a custom dataset. The system extracts word images from larger text images, preprocesses them, and trains a neural network to classify words.

The model is based on a ResNet34-like architecture implemented in TensorFlow/Keras.

---

KEY FEATURES

* Extraction of word-level images from annotated text images
* Image preprocessing (cropping, resizing, grayscale conversion)
* Data augmentation using ImageDataGenerator
* Custom ResNet34 architecture
* Automatic class balancing using augmentation
* Training, validation, and testing pipeline
* Model saving and evaluation

---

TECH STACK

* Python
* TensorFlow / Keras
* OpenCV (cv2)
* NumPy
* Matplotlib
* scikit-learn
* Pandas

---

HOW IT WORKS

1. The dataset is organized by authors (author1, author2, ..., author8)

2. Each author folder contains:

   * images
   * word_places_clean.txt (annotations)

3. The system:

   * extracts word regions from images
   * resizes them to 100x400
   * converts to grayscale
   * filters most frequent words (top 30)
   * augments underrepresented classes

4. Data is split into:

   * training (80%)
   * validation (10%)
   * testing (10%)

---

MODEL ARCHITECTURE

Custom ResNet34 implementation:

* Convolutional layers
* Identity blocks
* Convolutional blocks
* Batch normalization
* ReLU activation
* Fully connected layers
* Softmax output layer

Input shape: (100, 400, 1)

---

INSTALLATION

Clone the repository:

git clone https://github.com/dominikakie/written_words_recognition_AI.git
cd written_words_recognition_AI

Install dependencies:

pip install -r requirements.txt

---

USAGE

Run the training script:

python your_script_name.py

During execution:

* Model will be trained for 20 epochs
* You will be asked whether to save the model

To save the model:
Type: y

Saved model file:
handwritten.keras

---

DATASET

* 8 authors
* Word-level annotations
* Words filtered by frequency (top 30 most common)
* Augmentation applied for rare words

---

RESULTS

Model evaluation is performed on a test set:

Output includes:

* Test Loss
* Test Accuracy

---

FUTURE IMPROVEMENTS

* Improve model accuracy with deeper architectures
* Add support for full sentence recognition
* Use pretrained models (transfer learning)
* Deploy as a web application
* Improve dataset size and quality

---

NOTES

* Images are normalized to range [0, 1]
* Labels are converted to integer indices
* Class imbalance is handled via augmentation

