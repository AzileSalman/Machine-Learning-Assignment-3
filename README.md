# Neural Network Training Algorithm Comparison

Machine Learning Assignment 3 - Option 2 : Comparison of feedforward neural network training algorithms.

## Overview

This project implements and compares three optimization algorithms for training single-hidden-layer feedforward neural networks:

- **Stochastic Gradient Descent (SGD)**
- **Scaled Conjugate Gradient (SCG)**
- **LeapFrog Dynamic Method**

## Datasets

- **Classification**: Iris, Wine, MNIST (downsampled)
- **Regression**: Sine wave, Concrete strength, Airfoil self-noise

## Key Features

- One hidden layer architecture with tanh activation
- Hyperparameter optimization for each algorithm
- Statistical performance evaluation across multiple trials
- Convergence analysis and visualization
- Early stopping with validation-based weight selection

## Requirements

- Python 3.x
- NumPy
- Pandas
- Scikit-learn
- Matplotlib