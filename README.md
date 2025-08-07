# MNIST Digit Recognition using a Simple Neural Network

This project demonstrates a basic implementation of a neural network using TensorFlow and Keras to recognize handwritten digits from the MNIST dataset.

---

## 📌 Overview

The MNIST dataset is a widely used benchmark in the field of machine learning, consisting of 28x28 grayscale images of handwritten digits (0-9). This project builds a simple feedforward neural network to classify these images.

---

## 🗂️ Project Structure

- **Data Loading**  
  The MNIST dataset is loaded using `keras.datasets.mnist.load_data()`.

- **Data Preprocessing**  
  The image data is normalized by dividing pixel values by 255 to scale them between 0 and 1.

- **Model Architecture**  
  A `Sequential` model is built with:
  - A `Flatten` layer to convert the 28x28 image into a 1D array.
  - Two `Dense` layers with ReLU activation.
  - A final `Dense` layer with Softmax activation for classification into 10 classes.

- **Model Compilation**  
  The model is compiled using:
  - Optimizer: `adam`
  - Loss function: `sparse_categorical_crossentropy`
  - Metric: `accuracy`

- **Model Training**  
  The model is trained on the training data with a validation split.

- **Model Evaluation**  
  The model's accuracy is evaluated on the test data.

- **Visualization**  
  Plots are generated to visualize training and validation loss over epochs.

---

## 📦 Dependencies

Make sure the following libraries are installed:

- `tensorflow`
- `keras`
- `matplotlib`
- `sklearn`
