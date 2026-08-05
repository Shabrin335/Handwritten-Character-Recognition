# Handwritten-Character-Recognition
# Handwritten Digit Recognition using CNN

## Project Overview

This project implements a Handwritten Digit Recognition system using a Convolutional Neural Network (CNN).

The model is trained using the MNIST handwritten digit dataset and classifies handwritten digits from 0 to 9.

## Objectives

- Recognize handwritten digits automatically.
- Preprocess handwritten images.
- Train a CNN-based classification model.
- Evaluate the model using different performance metrics.
- Predict digits from real handwritten images.

## Dataset

The project uses the MNIST dataset.

- Training images: 60,000
- Testing images: 10,000
- Image size: 28 × 28 pixels
- Number of classes: 10
- Classes: 0–9

## Technologies Used

- Python
- TensorFlow
- Keras
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Model

The project uses a Convolutional Neural Network containing convolutional, pooling, flatten, dense and dropout layers.

## Results

| Metric | Result |
|---|---:|
| Test Accuracy | 99.10% |
| Weighted Precision | 99.11% |
| Weighted Recall | 99.10% |
| Weighted F1-Score | 99.10% |

The system was also tested with a real handwritten image and successfully predicted a digit with 94.19% confidence in the demonstrated test case.

## Project Workflow

Input Image  
↓  
Image Preprocessing  
↓  
Noise Reduction  
↓  
Thresholding  
↓  
Digit Detection  
↓  
Resize to 28 × 28  
↓  
CNN Model  
↓  
Prediction  
↓  
Digit + Confidence

## Future Scope

- Multiple digit recognition
- Handwritten word recognition
- Mathematical expression recognition
- Web-based application
- Mobile application
- Recognition of additional handwritten characters

## Author

**Shaik Shabrin Taj**

AIML Student
