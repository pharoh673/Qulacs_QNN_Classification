# Quantum Neural Networks for Binary Classification: Iris and Cancer Datasets with Qulacs

This repository implements a **Quantum Neural Network (QNN)** for **binary classification** on the **Iris** and **Cancer** datasets. Using **Qulacs**, a high-performance quantum simulator, we build and train quantum circuits for classification tasks, exploring Adam and stochastic gradient descent (SGD) for parameter updates, and finite differences and the parameter-shift rule for gradient estimation.

## 🚀 **Project Overview**

This project demonstrates the application of **Quantum Machine Learning (QML)** for solving **binary classification** problems. The datasets used in this project are:
1. **Iris Dataset** (Setosa vs. Versicolor)
2. **Cancer Dataset** (Malignant vs. Benign)

We implement a **Variational Quantum Neural Network (QNN)** with:
- **Angle encoding** to map classical data to quantum states
- **Variational layers** composed of **RX**, **RY**, **RZ** rotations and **CNOT** gates for entanglement
- **Trainable quantum parameters** optimized using **Adam** or **SGD**

## 🛠️ **Technologies & Tools**

- **Qulacs**: High-performance quantum simulator for building and running quantum circuits.
- **Scikit-learn**: For data preprocessing, splitting, and evaluation.
- **NumPy**: For numerical operations.
- **Matplotlib**: For visualizations.

## 📊 **Project Components**

1. **Data Preprocessing**:
   - We load and preprocess the Iris and Cancer datasets.
   - The features are normalized to the range [0, π] to fit the quantum circuit encoding.

2. **Quantum Neural Network Design**:
   - **Qulacs** is used to create quantum circuits.
   - The variational circuit consists of **rotation gates** (RX, RY, RZ) and **CNOT gates** for entanglement.
   - The model output is measured using **Pauli-Z** operators.

3. **Gradient Optimization**:
   - **Parameter-Shift** and **Finite-Difference** gradient methods are implemented to update quantum parameters during training.
   - Two optimizers are used:
     - **Adam optimizer**: Faster convergence using numeric gradients.
     - **SGD optimizer with parameter-shift**: The parameter-shift rule estimates gradients from shifted circuit evaluations.

4. **Training & Evaluation**:
   - Models are trained using **Iris** and **Cancer** datasets.
   - **Accuracy** and **loss curves** are tracked over multiple epochs.
   - We compare the performance of Adam and SGD with parameter-shift gradients.

## ⚡ **Results**

- **Iris Dataset**: 
   - Achieved **100% accuracy** on training data.
   - **95% validation accuracy** using **4-qubit variational quantum circuit**.

- **Cancer Dataset**:
   - Achieved **98-100% accuracy** in runs using parameter-shift gradients.

## Open the notebook

- [qulacs_models.ipynb](qulacs_models.ipynb)

To work locally with Jupyter installed, run

```bash
git clone https://github.com/pharoh673/Qulacs_QNN_Classification.git
cd Qulacs_QNN_Classification
jupyter notebook
```
