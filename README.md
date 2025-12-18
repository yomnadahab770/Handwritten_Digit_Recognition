# Handwritten_Digit_Recognition
Handwritten Digit Recognition with CNN & Advanced Preprocessing
This repository contains a complete pipeline for recognizing handwritten digits using the MNIST dataset. Beyond standard training, this project features an enhanced preprocessing engine designed to handle real-world, custom-uploaded images by automatically selecting the best thresholding technique.

🚀 Key Features
CNN Architecture: Built using TensorFlow/Keras with Dropout layers to prevent overfitting.

Smart Preprocessing: A custom function that applies multiple techniques (Otsu's Thresholding, Inversion, Normalization) and selects the one with the highest confidence score.

Visual Analytics: Includes Confusion Matrix and Error Analysis to understand where the model struggles.

CNN Insights: Visualizes Feature Maps to show how the filters detect edges and patterns in the digits.

Interactive Testing: Support for uploading your own images directly in Google Colab.

🛠️ Tech Stack
Language: Python

Deep Learning: TensorFlow, Keras

Data Analysis: NumPy, Scikit-learn

Visualization: Matplotlib, Seaborn, PIL

📊 Model Performance
Test Accuracy: ~99% (depending on training epochs)

Loss Function: Categorical Crossentropy

Optimizer: Adam

🔍 How it Works
Training: The model is trained on 60,000 grayscale images of digits (0-9).

Preprocessing: When you upload a custom image, the system generates 4 different processed versions and picks the one the model is most "confident" about.

Visualization: You can see the internal activations of the Convolutional layers to understand the feature extraction process.
