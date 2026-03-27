# How Much of a Neural Network is Actually Necessary? Overparameterisation and Pruning in Practice

This repository contains the code and tutorial materials for a machine learning assignment on *neural network pruning* and *overparameterisation*. The project investigates how much of a trained neural network can be removed while still maintaining strong predictive performance.

## Project Overview

Neural networks are often trained with a very large number of parameters. This project studies whether all of those parameters are truly necessary after training is complete. To explore this, a multilayer perceptron (MLP) is trained on the *Fashion-MNIST* dataset and then compressed using *one-shot magnitude-based pruning* at different sparsity levels.

The tutorial focuses on three main questions:

1. How much pruning can a trained network tolerate?
2. How does accuracy change as sparsity increases?
3. Can brief fine-tuning recover performance after severe pruning?

The results show that the dense baseline model can lose a large fraction of its weights while still achieving test accuracy close to the original model, demonstrating substantial structural redundancy.

## Files in this Repository

- notebook('jeevani_ml_code.ipynb') – full code, experiments, and plots
- LICENSE – licence for reuse
- figures/ – exported plots used in the tutorial

## Installation

Install the required packages with:

pip install torch torchvision matplotlib pandas numpy jupyter

Or, if a requirements.txt file is included:

pip install -r requirements.txt

## How to Run

1. Open the project folder in your terminal.
2. Start Jupyter Notebook:

jupyter notebook

3. Open notebook.ipynb.
4. Run all cells in order to reproduce:
   - the baseline training results
   - the one-shot pruning experiments
   - the results tables
   - the sparsity vs accuracy plot
   - the pruning recovery comparison plot

## Main Results

The notebook demonstrates that:

- the dense baseline MLP achieves strong performance on Fashion-MNIST
- moderate pruning has very little effect on final accuracy
- extreme pruning causes a large immediate drop in performance
- short fine-tuning recovers most of the lost accuracy, even at very high sparsity

These results show that trained neural networks can contain substantial redundancy, and that pruning can reveal how much of the learned structure is actually necessary.

## Accessibility

This project includes several accessibility considerations:

- figures use clear labels and readable font sizes
- plots are interpretable without relying only on colour
- descriptive captions are included in the tutorial
- the tutorial is structured with clear headings for readability

## References

The project is informed by general concepts in neural network pruning, model compression, and deep learning.

## Licence

This project is released under the MIT License.
