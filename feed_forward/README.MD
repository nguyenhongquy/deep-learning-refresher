# Feed-Forward Neural Network for Handwritten Digit Recognition

A complete implementation of a feed-forward neural network using PyTorch to classify handwritten digits from the MNIST dataset. This project demonstrates fundamental deep learning concepts in an easy-to-understand format for beginners.

## 🎯 Project Overview

This notebook implements a simple yet effective neural network that can recognize handwritten digits (0-9) with over 90% accuracy. It's designed as an educational resource for understanding the basics of deep learning.

## 📋 Features

- **Complete Pipeline**: From data loading to model evaluation
- **Beginner-Friendly**: Detailed comments explaining every step
- **Visual Examples**: Image visualization to understand the dataset
- **Performance Metrics**: Accuracy calculation and performance feedback
- **Clean Architecture**: Well-structured code following best practices

## 🏗️ Model Architecture

```
Input Layer:     784 neurons (28×28 flattened image)
Hidden Layer 1:  64 neurons  (ReLU activation)
Hidden Layer 2:  32 neurons  (ReLU activation)
Output Layer:    10 neurons  (digit classes 0-9)
```

## 📊 Dataset

- **MNIST Handwritten Digits**: 70,000 images of digits 0-9
- **Training Set**: 60,000 images
- **Test Set**: 10,000 images
- **Image Size**: 28×28 pixels, grayscale

## 🚀 Getting Started

### Prerequisites

```bash
pip install torch torchvision matplotlib numpy
```

### Running the Notebook

1. **Clone or download** the notebook file
2. **Install dependencies** listed above
3. **Open** `feed_forward_handwritten_recognition.ipynb` in Jupyter Lab/Notebook
4. **Run all cells** sequentially

### Expected Output

- **Training Progress**: Loss decreasing over 20 epochs
- **Sample Images**: Visualization of 10 training examples
- **Final Accuracy**: Typically 90-96% on test data

## 📚 Learning Objectives

This project teaches:

- **Data Preprocessing**: Image normalization and tensor conversion
- **Neural Network Architecture**: Building feed-forward networks
- **Training Loop**: Forward pass, loss calculation, backpropagation
- **Model Evaluation**: Accuracy calculation and performance assessment
- **PyTorch Fundamentals**: Tensors, datasets, data loaders, optimizers

## 🔧 Key Components

### Task Breakdown

1. **Library Imports**: Essential PyTorch and utility imports
2. **Data Preprocessing**: Image transformation pipeline
3. **Dataset Loading**: MNIST download and preparation
4. **Data Loaders**: Batch processing setup
5. **Data Visualization**: Understanding the dataset
6. **Network Architecture**: Building the neural network
7. **Loss Function**: Cross-entropy for classification
8. **Optimizer**: SGD for weight updates
9. **Training Loop**: Complete training process
10. **Evaluation**: Model performance on test data
11. **Results**: Accuracy calculation and feedback

### Hyperparameters

```python
batch_size = 64        # Images per batch
learning_rate = 0.1    # SGD learning rate
epochs = 20           # Training iterations
hidden_1 = 64         # First hidden layer size
hidden_2 = 32         # Second hidden layer size
```

## 📈 Performance

- **Expected Accuracy**: 90-96%
- **Training Time**: ~2-3 minutes on CPU
- **Model Size**: ~50KB (very lightweight)

## 🎓 Educational Value

Perfect for:
- **Deep Learning Beginners**: Clear explanations of core concepts
- **PyTorch Introduction**: Hands-on experience with the framework  
- **Computer Vision Basics**: Image classification fundamentals
- **Neural Network Theory**: Practical implementation of concepts

## 🔍 Code Highlights

- **Detailed Comments**: Every line explained for beginners
- **Visual Feedback**: Progress tracking and result visualization
- **Error Handling**: Robust implementation
- **Best Practices**: Clean, readable, and maintainable code

## 🚀 Next Steps

To extend this project:
- **Add Convolutional Layers**: Improve accuracy with CNN architecture
- **Hyperparameter Tuning**: Experiment with different learning rates
- **Data Augmentation**: Increase dataset diversity
- **Model Saving**: Persist trained models for later use
- **Web Interface**: Deploy model for real-time predictions

## 📝 License

This project is open source and available for educational use.

## 🤝 Contributing

Feel free to:
- Report issues or bugs
- Suggest improvements
- Add more detailed explanations
- Create additional examples

---

**Happy Learning!** 🧠✨