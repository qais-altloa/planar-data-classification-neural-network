# Planar Data Classification with One Hidden Layer

A neural network implemented from scratch using **NumPy** to classify a non-linearly separable planar dataset. This project demonstrates the complete implementation of a shallow neural network, including forward propagation, backpropagation, gradient descent optimization, and decision boundary visualization.

> Developed as part of **Andrew Ng's Deep Learning Specialization** to gain a practical understanding of how neural networks learn complex decision boundaries.

---

## Project Overview

Traditional logistic regression can only learn linear decision boundaries. In this project, a neural network with one hidden layer is implemented from scratch to successfully classify a nonlinear "flower-shaped" dataset.

The project covers every stage of the learning process without relying on deep learning frameworks such as TensorFlow or PyTorch.

---

## Features

- Neural network implemented entirely with NumPy
- One configurable hidden layer
- Random parameter initialization
- Forward propagation
- Cross-entropy loss computation
- Backpropagation
- Gradient descent optimization
- Binary classification using Sigmoid activation
- Hidden layer using Tanh activation
- Decision boundary visualization
- Hyperparameter comparison using different hidden layer sizes

---

## Neural Network Architecture

The implemented model consists of:

- **Input Layer:** Two input features (`x₁`, `x₂`)
- **Hidden Layer:** Configurable number of neurons using the **Tanh** activation function
- **Output Layer:** Single neuron using the **Sigmoid** activation function for binary classification

<p align="center">
<img src="images/classification_kiank.png" width="700">
</p>

---

## Learning Pipeline

The neural network is trained using the following pipeline:

1. Initialize weights and biases
2. Perform forward propagation
3. Compute the cross-entropy cost
4. Compute gradients using backpropagation
5. Update parameters with gradient descent
6. Repeat until convergence

---

## Backpropagation Summary

The gradients used to update the network parameters are computed analytically using backpropagation.

<p align="center">
<img src="images/grad_summary.png" width="750">
</p>

This process enables the network to minimize the classification error by updating the weights and biases during each training iteration.

---

## Optimization

Gradient descent iteratively adjusts the model parameters until the loss is minimized.

### Successful Optimization

<p align="center">
<img src="images/sgd.gif" width="500">
</p>

The optimizer gradually converges toward a minimum of the cost function.

---

### Poor Optimization Example

<p align="center">
<img src="images/sgd_bad.gif" width="500">
</p>

This example illustrates how an inappropriate optimization path can slow convergence or prevent the model from reaching an optimal solution.

---

## Experimental Results

The model was evaluated using different hidden layer sizes.

| Hidden Layer Size | Training Accuracy |
|------------------:|------------------:|
| 1 | 85.5% |
| 2 | 87.5% |
| 3 | 98.5% |
| 4 | 98.5% |
| 5 | **99.0%** |

Increasing the number of hidden neurons allows the network to learn increasingly complex nonlinear decision boundaries, significantly improving classification performance.

---

## Project Structure

```
.
├── images/
├── Planar_data_classification_with_one_hidden_layer.ipynb
├── planar_utils.py
├── public_tests.py
├── testCases_v2.py
├── test_utils.py
├── README.md
└── .gitignore
```

---

## Technologies

- Python
- NumPy
- Matplotlib
- Jupyter Notebook
- Git & GitHub

---

## Key Concepts Covered

- Artificial Neural Networks
- Hidden Layers
- Forward Propagation
- Backpropagation
- Gradient Descent
- Cross-Entropy Loss
- Sigmoid Activation
- Tanh Activation
- Binary Classification
- Hyperparameter Tuning
- Decision Boundary Visualization
- Vectorized NumPy Implementation

---

## Learning Outcomes

Through this project, I developed a practical understanding of:

- Building neural networks from first principles
- Matrix-based implementation of neural networks
- Weight initialization strategies
- Gradient computation using backpropagation
- Parameter optimization with gradient descent
- The impact of hidden layer size on model performance
- Nonlinear decision boundary learning

---

## Acknowledgment

This project was completed as part of the **Neural Networks and Deep Learning** course in the **Deep Learning Specialization** by **Andrew Ng**. The implementation follows the educational objectives of the course while demonstrating the complete neural network training workflow using NumPy.
