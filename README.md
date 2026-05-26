# Batch Normalization for Grocery Image Classification

This project investigates the effect of Batch Normalization (BN) on CNN training using a custom grocery image dataset containing apple, banana, potato, and watermelon images.

Two CNN models were implemented in TensorFlow:
- CNN without Batch Normalization
- CNN with Batch Normalization

The project compares both models using different batch sizes (32, 16, and 8) to observe differences in:
- training stability,
- convergence speed,
- validation accuracy,
- and overall classification performance.

The dataset is divided into train, validation, and test folders, and all images are resized to 128 × 128 pixels before training.

This project was developed for the UFCEKP-30-3 Advanced Machine Learning module.

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn

- ## Dataset Classes
- Apple
- Banana
- Potato
- Watermelon
