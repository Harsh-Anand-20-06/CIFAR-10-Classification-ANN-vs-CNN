# CIFAR-10 Image Classification: ANN vs CNN

This project compares the performance of an **Artificial Neural Network (ANN)** and a **Convolutional Neural Network (CNN)** on the **CIFAR-10** dataset using **Keras**. The goal is to understand how ANN and CNN architectures handle image data and their relative strengths in classification tasks.

---

## Dataset

- **CIFAR-10** contains 60,000 32x32 color images divided into 10 classes:
  - `0: airplane`, `1: automobile`, `2: bird`, `3: cat`, `4: deer`
  - `5: dog`, `6: frog`, `7: horse`, `8: ship`, `9: truck`
- Training set: 50,000 images  
- Test set: 10,000 images  
- Labels are one-hot encoded using `to_categorical` for training.

---

## Model Architectures

### 1. Artificial Neural Network (ANN)

- **Structure**:
  - Flatten input images (32x32x3 → 3072)
  - Dense Layer 1: 3000 neurons, ReLU activation
  - Dense Layer 2: 1000 neurons, ReLU activation
  - Output Layer: 10 neurons, Sigmoid activation
- **Optimizer:** SGD  
- **Loss Function:** Categorical Crossentropy  
- **Training:** 5 epochs  

**Performance on Test Set:**

| Class | Precision | Recall | F1-score |
|-------|-----------|--------|----------|
| 0     | 0.55      | 0.56   | 0.55     |
| 1     | 0.58      | 0.64   | 0.61     |
| 2     | 0.35      | 0.39   | 0.37     |
| 3     | 0.43      | 0.23   | 0.29     |
| 4     | 0.45      | 0.32   | 0.38     |
| 5     | 0.48      | 0.27   | 0.34     |
| 6     | 0.44      | 0.69   | 0.54     |
| 7     | 0.40      | 0.72   | 0.52     |
| 8     | 0.66      | 0.57   | 0.61     |
| 9     | 0.63      | 0.46   | 0.53     |

- **Overall Accuracy:** 48%  
- **Observation:** ANN performs moderately but struggles to capture spatial features in images, leading to lower performance on classes like cats, dogs, and birds.

---

### 2. Convolutional Neural Network (CNN)

- **Structure**:
  - Conv2D Layer 1: 34 filters, 3x3 kernel, ReLU activation  
  - MaxPooling2D: 2x2  
  - Conv2D Layer 2: 34 filters, 3x3 kernel, ReLU activation  
  - MaxPooling2D: 2x2  
  - Flatten  
  - Dense Layer: 70 neurons, ReLU activation  
  - Output Layer: 10 neurons, Softmax activation
- **Optimizer:** SGD  
- **Loss Function:** Categorical Crossentropy  
- **Training:** 5 epochs  

**Performance on Test Set:**

| Class | Precision | Recall | F1-score |
|-------|-----------|--------|----------|
| 0     | 0.71      | 0.78   | 0.74     |
| 1     | 0.81      | 0.76   | 0.78     |
| 2     | 0.63      | 0.56   | 0.59     |
| 3     | 0.45      | 0.53   | 0.48     |
| 4     | 0.68      | 0.59   | 0.63     |
| 5     | 0.57      | 0.61   | 0.59     |
| 6     | 0.79      | 0.70   | 0.74     |
| 7     | 0.74      | 0.74   | 0.74     |
| 8     | 0.88      | 0.72   | 0.79     |
| 9     | 0.70      | 0.84   | 0.76     |

- **Overall Accuracy:** 68%  
- **Observation:** CNN effectively captures spatial hierarchies in images, achieving significantly better performance than ANN across almost all classes.

---

## Comparison and Key Observations

| Metric        | ANN   | CNN   |
|---------------|-------|-------|
| Overall Accuracy | 48%   | 68%   |
| Ability to Capture Spatial Features | Low   | High  |
| F1-score for Difficult Classes (e.g., Cat, Dog) | Low   | Higher |

- CNN outperforms ANN because convolutional layers can detect edges, textures, and patterns, which are crucial for image classification.  
- Fully connected ANN treats all pixels independently, ignoring spatial information, which limits its performance on image datasets.

---

## Conclusion

- **ANN:** Simple and easy to implement but limited for image tasks.  
- **CNN:** More complex but highly effective for image classification.  
- **Recommendation:** For CIFAR-10 and similar image datasets, CNNs or hybrid architectures should be preferred over plain ANNs.

---

## Requirements

- Python >= 3.8  
- TensorFlow 2.x  
- NumPy  
- scikit-learn  

---

## References

- [CIFAR-10 Dataset](https://www.cs.toronto.edu/~kriz/cifar.html)  
- [Keras Documentation](https://keras.io/)  

---
