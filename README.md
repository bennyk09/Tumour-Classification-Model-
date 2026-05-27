# 🎗️ Cancer Diagnosis Classification using TensorFlow

An Artificial Neural Network (ANN) built using **TensorFlow** and **Keras** to classify tumors as malignant or benign based on diagnostic features.

*💡 This project was inspired by the video tutorial [Make Your First AI in 15 Minutes with Python](https://www.youtube.com/watch?v=z1PGJ9quPV8) by Adam Eubanks.*

---

## 📘 Understanding the Project

This project uses a clinical dataset containing various features of cell nuclei to predict whether a tumor is **Malignant (1)** or **Benign (0)**. 

### How the Code Works (Step-by-Step)

1. **Data Loading (`pandas`):** Reads the `cancer.csv` file and separates the clinical features (`x`) from the target label (`y`). [00:02:17]
2. **Train-Test Split (`sklearn`):** Shuffles and splits the dataset into a Training Set (80%) and a Testing Set (20%) to safely evaluate the model on unseen data. [00:06:18]
3. **Building the Neural Network (`tensorflow.keras`):** 
   Constructs a Sequential network of dense (fully connected) layers utilizing **Sigmoid** activation functions. The final single-node output yields a value between 0 and 1 representing the tumor classification probability. [00:07:32]
4. **Compiling & Training:**
   Optimized via the `adam` algorithm and measured against a `binary_crossentropy` loss metric. [00:11:02]
5. **Evaluation:**
   The trained model evaluates its performance against the hidden testing split to verify real-world prediction accuracy. [00:13:58]

---

## 🛠️ Tech Stack & Prerequisites

To run this project, you will need **Python** installed along with these libraries:
```bash
pip install tensorflow pandas scikit-learn