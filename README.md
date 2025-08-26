# Handwritten Character Recognition using CNN

A real-time hand gesture and handwritten character recognition system that combines computer vision techniques with deep learning to recognize Devanagari characters through hand gestures.

## 🎯 Overview

This project implements a comprehensive hand gesture recognition system that utilizes computer vision and deep learning techniques for real-time character recognition. The system captures hand gestures through a webcam and predicts corresponding Devanagari characters using a trained Convolutional Neural Network (CNN).

## ✨ Features

- **Real-time Recognition**: Live video capture and processing using OpenCV
- **Deep Learning Model**: CNN-based character recognition using Keras
- **Devanagari Script Support**: Specialized for Devanagari character recognition
- **Computer Vision**: Advanced image processing with contour analysis
- **Interactive Interface**: Real-time visual feedback and character prediction
- **Color-based Segmentation**: Robust hand detection and tracking

## 🛠️ Technologies Used

- **Python**: Core programming language
- **OpenCV**: Computer vision and image processing
- **Keras/TensorFlow**: Deep learning framework for CNN implementation
- **NumPy**: Numerical computations
- **Machine Learning**: CNN for pattern recognition

## 📋 Requirements

```
opencv-python
keras
tensorflow
numpy
matplotlib
pillow
```

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/VibhorGits/Handwritten-Character-Recognition.git
   cd Handwritten-Character-Recognition
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Download the pre-trained model**
   - Ensure `devanagari_model.h5` is present in the project directory
   - If not available, you may need to train the model first

## 💻 Usage

1. **Run the main application**
   ```bash
   python main.py
   ```

2. **Using the system**
   - Position your hand in front of the camera
   - Make clear hand gestures corresponding to Devanagari characters
   - The system will display the recognized character in real-time
   - Press 'q' to quit the application

## 🏗️ System Architecture

### Core Components

1. **CNN Model (`devanagari_model.h5`)**
   - Pre-trained convolutional neural network
   - Optimized for Devanagari character recognition
   - High accuracy in character classification

2. **Computer Vision Pipeline**
   - Real-time video capture using OpenCV
   - Color-based hand segmentation
   - Contour detection and analysis
   - Image preprocessing for model input

3. **Character Mapping**
   - Dictionary-based mapping (`letter_count`)
   - Converts numeric predictions to character labels
   - Supports comprehensive Devanagari character set

### Processing Flow

```
Video Input → Hand Detection → Image Preprocessing → CNN Prediction → Character Display
```

## 🔧 Technical Implementation

### Hand Detection
- **Color-based segmentation** for robust hand isolation
- **Contour analysis** for precise hand boundary detection
- **Circular approximations** for gesture tracking

### Deep Learning Model
- **CNN Architecture** specifically designed for character recognition
- **Keras Framework** for model implementation and inference
- **Real-time prediction** with optimized performance

### Image Processing
- **Dynamic frame processing** for continuous recognition
- **Noise reduction** and image enhancement
- **Standardized input** for consistent model performance

## 📊 Model Performance

The CNN model demonstrates:
- High accuracy in Devanagari character recognition
- Real-time inference capabilities
- Robust performance across various hand gestures and lighting conditions

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 Project Structure

```
Handwritten-Character-Recognition/
├── main.py                 # Main application file
├── devanagari_model.h5    # Pre-trained CNN model
├── requirements.txt       # Project dependencies
├── README.md             # Project documentation
└── utils/                # Utility functions (if any)
```

## 🎓 Applications

- **Educational Tools**: Interactive learning for Devanagari script
- **Accessibility**: Alternative input methods for disabled users
- **Digital Interfaces**: Gesture-based control systems
- **Cultural Preservation**: Digital recognition of traditional scripts

