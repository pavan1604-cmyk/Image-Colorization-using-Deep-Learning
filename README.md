🎨 Image Colorization using Deep Learning
📌 Overview

This project automatically converts grayscale (black-and-white) images into realistic color images using Deep Learning. The model learns the relationship between image features and corresponding colors from thousands of training images, allowing it to predict natural-looking colors for unseen grayscale images.

The project is built using Python, TensorFlow/Keras, OpenCV, and ResNet-18 as the feature extraction backbone. The network predicts the a and b color channels in the Lab color space while preserving the original image luminance, producing visually appealing colorized outputs.

🚀 Features
Automatically colorizes grayscale images.
Uses Deep Learning for accurate color prediction.
ResNet-18 based feature extraction.
Works on old photographs and grayscale images.
Supports image preprocessing and post-processing.
Real-time inference on custom images.
User-friendly prediction pipeline.
Generates high-quality colorized outputs.
🧠 Deep Learning Approach

The model follows an encoder-decoder architecture:

Input: Grayscale image (L channel)
Feature Extraction: ResNet-18
Prediction: a & b color channels
Output: Full-color RGB image

The model is trained to minimize prediction error using regression loss while learning semantic information from images.

🛠️ Tech Stack
Python
TensorFlow / Keras
OpenCV
NumPy
Matplotlib
ResNet-18
Google Colab / Jupyter Notebook
📂 Workflow
Load training images.
Convert RGB images to Lab color space.
Extract the L channel as input.
Train the neural network to predict a and b channels.
Combine predicted color channels with the original L channel.
Convert Lab back to RGB.
Display the final colorized image.
📊 Model Performance
Training Epochs: 10
Training Loss: 0.1245
Validation Loss: 0.1821
PSNR: 29.8 dB

The trained model successfully generates realistic colors while preserving image details and textures.

📸 Applications
Restoration of old photographs
Historical image enhancement
Digital archiving
Media and entertainment
Photography enhancement
AI-assisted image editing
📈 Future Improvements
Train on larger datasets for better generalization.
Improve color consistency using GAN-based architectures.
Add video colorization support.
Develop a web application for real-time colorization.
Deploy the model using Flask/FastAPI or Streamlit.
Optimize for mobile and edge devices.
🎯 Results

The model produces visually realistic colorized images by learning contextual information rather than simply applying predefined color filters. It predicts colors based on object recognition, textures, and scene understanding, making the outputs more natural and convincing.
