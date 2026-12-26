# ✍️ Handwritten Digit Recognition Using ANN

## 📌 Project Overview

This project focuses on recognizing handwritten digits (0–9) using an Artificial Neural Network (ANN).

The model is trained on the MNIST-style handwritten digit dataset containing 42,000 grayscale images. Each image is represented by 28 × 28 pixels.

The trained model learns patterns from handwritten digits and predicts the corresponding numerical value.

## 🎯 Project Objectives

- Build an Artificial Neural Network for handwritten digit classification.
- Understand image preprocessing and normalization.
- Train a neural network to classify digits from 0 to 9.
- Evaluate model performance using accuracy and loss.
- Test the model with custom handwritten digit images.

## 📂 Dataset

**Dataset:** MNIST Digit Recognizer

**Source:** [Kaggle - Digit Recognizer](https://www.kaggle.com/competitions/digit-recognizer/data)

Dataset details:

| Property | Description |
|---|---|
| Total images | 42,000 |
| Image dimensions | 28 × 28 |
| Input features | 784 |
| Output classes | 10 |
| Classes | 0–9 |
| File used | train.csv |

## ⚙️ Technologies Used

- Python
- Google Colab
- Artificial Neural Network (ANN)
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Neural network framework used in the notebook

## 🔄 Project Workflow

1. Dataset collection
2. Data loading
3. Data preprocessing
4. Pixel normalization
5. Train-test splitting
6. ANN model development
7. Model training
8. Model evaluation
9. Custom handwritten digit prediction

## 🧠 ANN Architecture

The neural network consists of the following layers:

| Layer | Neurons | Activation |
|---|---:|---|
| Input layer | 784 | Input |
| Hidden layer 1 | 128 | ReLU |
| Hidden layer 2 | 64 | ReLU |
| Output layer | 10 | Softmax |

Dropout: 20% in hidden layers.

**Model configuration:**

- Optimizer: Adam
- Loss function: Sparse Categorical Crossentropy
- Epochs: 20
- Batch size: 32
- Train-test split: 80:20

## 📊 Model Performance

The model achieved the following results during testing:

| Metric | Result |
|---|---:|
| Test Accuracy | 97.19% |
| Test Loss | 0.1340 |
| Correct Predictions | 8,164 |
| Incorrect Predictions | 236 |
| Total Test Images | 8,400 |

## 🔍 Custom Image Prediction

The trained model can also be tested using custom handwritten digit images.

The prediction workflow includes:

- Uploading a handwritten digit image.
- Converting the image into grayscale.
- Applying the required image preprocessing.
- Resizing the digit to 28 × 28 pixels.
- Normalizing pixel values.
- Passing the processed image to the trained ANN model.
- Displaying the predicted digit.

**Note:** Custom images may require background inversion, cropping, and centering to match the MNIST training format.

## 🚀 How to Run the Project

1. Download or clone this repository.
2. Open the Google Colab notebook.
3. Download the dataset from Kaggle.
4. Upload `train.csv` to your Colab environment.
5. Run the notebook cells sequentially.
6. Train and evaluate the ANN model.
7. Test predictions using custom handwritten images.

## 📁 Project Structure

```text
Handwritten-Digit-Recognition-ANN/
│
├── Handwritten_Digit_Recognition.ipynb
│
├── dataset/
│   └── README.md
│
├── sample_images/
│   └── README.md
│
├── results/
│   └── README.md
│
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

## 📚 Key Learnings

- Understanding Artificial Neural Networks.
- Working with image datasets.
- Image preprocessing and normalization.
- Understanding activation functions.
- Model training and evaluation.
- Multiclass classification.
- Testing a trained model with custom handwritten images.

## 🔮 Future Improvements

- Develop a web interface for digit recognition.
- Improve prediction accuracy on real-world handwriting.
- Implement CNN-based digit recognition.
- Add a drawing canvas for real-time digit prediction.

## 👩‍💻 Author

**Disha Jadhav**

B.Tech – Artificial Intelligence and Data Science

GitHub: [DISHAJADHAV99](https://github.com/DISHAJADHAV99)

---

⭐ If you find this project useful, consider giving the repository a star!.
