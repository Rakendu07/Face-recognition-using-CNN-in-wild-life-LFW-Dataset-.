Face Recognition using CNN (LFW Dataset)

A Convolutional Neural Network (CNN) based face recognition project using the Labeled Faces in the Wild (LFW) dataset. This project classifies facial images of public figures using TensorFlow/Keras and achieves high classification accuracy through data augmentation, batch normalization, and dropout.

📌 Project Overview

This project implements a deep learning model for multi-class face recognition using the LFW (Labeled Faces in the Wild) dataset.

The workflow includes:

Loading and preprocessing the LFW dataset
Splitting data into training, validation, and testing sets
Building a CNN architecture
Applying data augmentation
Training with callbacks (Early Stopping & ReduceLROnPlateau)
Evaluating model performance
Visualizing predictions and learning curves
📂 Dataset

Dataset: Labeled Faces in the Wild (LFW)

Images: 1,288
Image Size: 50 × 37 (Grayscale)
Classes: 7 public figures
Dataset Source: sklearn.datasets.fetch_lfw_people()

People included depend on:

fetch_lfw_people(min_faces_per_person=70)
🛠 Technologies Used
Python
TensorFlow / Keras
NumPy
Matplotlib
Scikit-learn
SciPy
🧠 CNN Architecture

The CNN consists of:

Convolution Layers
Batch Normalization
Max Pooling
Dropout Layers
Fully Connected (Dense) Layers
Softmax Output Layer

The model is trained using:

Adam Optimizer
Sparse Categorical Crossentropy Loss
Accuracy Metric
📈 Data Augmentation

To improve generalization, the following augmentations are applied:

Random Rotation
Width Shift
Height Shift
Horizontal Flip
Zoom
🚀 Training Features
EarlyStopping
ReduceLROnPlateau
Validation Split
Learning Curve Visualization
📊 Evaluation

The notebook provides:

Test Accuracy
Test Loss
Training Accuracy Graph
Validation Accuracy Graph
Training Loss Graph
Validation Loss Graph
Sample Predictions
📁 Project Structure
LFW-Face-Recognition/
│
├── LFW.ipynb               # Main notebook
├── README.md               # Project documentation
└── requirements.txt        # Required libraries (optional)
⚙ Installation

Clone the repository:

git clone https://github.com/your-username/LFW-Face-Recognition.git
cd LFW-Face-Recognition

Install dependencies:

pip install tensorflow matplotlib numpy scipy scikit-learn
▶️ Run the Project

Launch Jupyter Notebook:

jupyter notebook

Open:

LFW.ipynb

Run all cells sequentially.

📌 Results

The model successfully learns facial features from grayscale images and performs multi-class face recognition on the LFW dataset. Training and validation curves help monitor performance and detect overfitting.

🔮 Future Improvements
Transfer Learning (ResNet50, VGG16, EfficientNet)
Hyperparameter Tuning
Face Detection before Recognition
Real-time Face Recognition using Webcam
Larger Face Datasets for Improved Accuracy
👨‍💻 Author

Rakendu K M
Reg No: 23BHI10019
