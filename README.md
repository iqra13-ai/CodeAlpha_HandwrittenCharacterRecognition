# CodeAlpha Handwritten Character Recognition

Machine Learning internship project at CodeAlpha.

## Objective
Recognize handwritten digits (0-9) from images using a Convolutional Neural Network.

## Dataset
MNIST handwritten digits (60,000 training and 10,000 test images, 28x28 grayscale), loaded from Keras.

## Approach
1. Explored sample images and class distribution
2. Scaled pixels to 0-1 and reshaped to (28, 28, 1)
3. Built a CNN: two Conv2D + MaxPooling blocks, Dropout, and Dense layers
4. Trained with Adam and early stopping, using a 10% validation split
5. Evaluated with test accuracy, a classification report, and a confusion matrix

## Results
- Test accuracy: 0.9903
- Test loss: 0.0278
- Macro-average Precision, Recall, and F1: 0.990
- 97 mistakes out of 10,000 test images

## Key Findings
- Digit 9 was the hardest to recognize (Recall 0.967); the most common confusion was 9 predicted as 5 (13 cases).
- Training and validation accuracy stayed close together, so there was little overfitting.
- Many misclassified images are messy or ambiguous, even to a human reader.

## How to Run
1. Open the notebook in Google Colab
2. Run all cells (the dataset downloads automatically)

## Tools
Python, TensorFlow/Keras, NumPy, scikit-learn, matplotlib, seaborn