#  Land Classification Using Deep Learning (CNN & Vision Transformers)

This project is an AI capstone focused on **binary image classification of satellite imagery**, distinguishing **agricultural** from **non-agricultural land**. It demonstrates the full deep-learning pipeline — from data preparation to model comparison — using **Keras (TensorFlow)** and **PyTorch**, including **CNNs** and **CNN–Vision Transformer (ViT) hybrids**.


 Project Motivation
Manual land classification from satellite images is time-consuming and error-prone. This project simulates a real-world use case for a **fertilizer or agritech company**, using AI to:
- Automate land classification
- Improve scalability and consistency
- Support data-driven strategic decisions



Models & Techniques Used
- Convolutional Neural Networks (CNNs)
- Vision Transformers (ViTs)
- CNN–ViT Hybrid Models
  Data Augmentation
- Transfer Learning
- Model Evaluation & Comparison

---

Dataset Structure

images_dataSAT/
│
├── class_0_non_agri/ # Non-agricultural land images
└── class_1_agri/ # Agricultural land images

Each image is resized to 64 by 64 pixels, normalized, and optionally augmented during training.

Project Modules

Module 1: Data Preparation and Exploration

Memory-based versus generator-based image loading

Lazy loading for improved memory efficiency

Dataset balancing

Image preprocessing and augmentation

Module 2: Model Training and Evaluation

Convolutional Neural Network models implemented in Keras and PyTorch

Binary classification using cross-entropy loss

Model evaluation using accuracy, precision, recall, and F1-score

Confusion matrix analysis

Module 3: Vision Transformers

CNN-based feature extraction combined with transformer attention

CNN–Vision Transformer hybrid models in both Keras and PyTorch

Comparison of training time and performance

Evaluation Metrics

Accuracy

Precision

Recall

F1-score

Confusion matrix

Training and validation loss curves

Technologies Used

Python

TensorFlow and Keras

PyTorch

NumPy

Matplotlib

scikit-learn

torchvision

Results

CNN models achieved over 95 percent accuracy on balanced datasets

CNN–Vision Transformer hybrid models improved global feature understanding

PyTorch provided greater flexibility, while Keras enabled faster prototyping

The project demonstrated trade-offs between accuracy, training time, and model complexity

