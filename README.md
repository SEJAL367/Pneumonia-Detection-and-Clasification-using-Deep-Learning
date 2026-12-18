# Pneumonia Detection and Classification using Deep Learning

A Flask web app that detects pneumonia from chest X-ray images. Upload an X-ray, and the trained deep learning model classifies it as **Normal** or **Pneumonia**.

## Features
- Upload a chest X-ray image through a simple web interface
- Instant prediction using a trained CNN model
- Built with Flask, TensorFlow and Keras

## Dataset
- Source: [e.g., Chest X-Ray Images (Pneumonia) dataset on Kaggle]
- Classes: Normal, Pneumonia

## Model
- Architecture: Convolutional Neural Network (CNN)
- Framework: TensorFlow / Keras
- Input: 500x500 grayscale X-ray images

:::writing{variant="standard" id="72183"}
## Screenshots

### 1. Home Page

![Home Page](./screenshots/home.png)

### 2. Image Upload

![Image Upload](./screenshots/upload.jpeg)

### 3. Prediction Result

![Prediction Result](./screenshots/result.png)
:::
## Project Structure

```
├── app.py               # Flask application
├── models/              # Trained model (pneu_cnn_model.h5)
├── templates/           # HTML pages
├── static/              # Uploaded images and static files
├── screenshots/         # README screenshots
└── requirements.txt     # Dependencies
```

## Installation

```bash
git clone https://github.com/SEJAL367/Pneumonia-Detection-and-Clasification-using-Deep-Learning.git
cd Pneumonia-Detection-and-Clasification-using-Deep-Learning
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

## Usage

```bash
python app.py
```

Open `http://127.0.0.1:5000` in your browser, choose a chest X-ray image, and click **Predict**.

## Disclaimer
This project is for educational purposes only and is not a substitute for professional medical diagnosis.

## Author
Sejal Gupta