🎧 Audio CNN Visualizer (Deep Learning Audio Classification)
📌 Overview

This project focuses on audio classification using Convolutional Neural Networks (CNNs) by transforming raw audio signals into Mel Spectrogram images, which are then used as input for deep learning models.

The system is designed to classify different types of environmental sounds (such as dog barking, birds chirping, sirens, etc.) using a ResNet-inspired CNN architecture trained on spectrogram representations of audio signals.

The project also includes a visualization layer to understand what the model learns by displaying intermediate CNN feature maps and spectrogram transformations.

🧠 Key Idea (How It Works)

Instead of feeding raw audio directly into a neural network, we convert audio into images:

🎵 Step 1: Audio Input
Raw .wav audio files are collected from dataset (e.g., UrbanSound8K or custom dataset)
🎼 Step 2: Audio Preprocessing
Audio is loaded using Librosa
Converted into:
Waveform representation
Mel Spectrogram
Mel Spectrogram converts sound into a time-frequency image

👉 Why this works:
CNNs perform best on image-like data, so spectrograms allow the model to "see" sound patterns.

🧪 Step 3: Data Processing & Augmentation

To improve model accuracy and generalization:

🎛️ Mixup Augmentation → blends two audio samples
🎚️ Time Masking → hides random time sections
🎚️ Frequency Masking → hides frequency bands
🔊 Normalization → ensures consistent input scale
🧱 Step 4: CNN Model (ResNet Style)
Built using PyTorch
Uses Residual Blocks (ResNet architecture) to avoid vanishing gradients
Includes:
Batch Normalization
Dropout layers
ReLU activation
AdamW optimizer
📊 Step 5: Training Process
Loss Function: CrossEntropyLoss
Optimizer: AdamW
Scheduler: OneCycleLR
Logs tracked using TensorBoard
Model trained on spectrogram images
📈 Step 6: Prediction Output

The model outputs:

Predicted class (e.g., dog barking, siren, birds chirping)
Confidence score (% probability)
👁️ Step 7: Visualization Dashboard

A frontend dashboard (Next.js + React) displays:

🎼 Input waveform
📊 Mel spectrogram
🧠 CNN feature maps (what model “sees”)
📈 Prediction confidence
⚡ Real-time audio upload & inference
🚀 Features
🧠 CNN-based audio classification (ResNet architecture)
🎼 Mel Spectrogram feature extraction
🎛️ Advanced augmentation (Mixup, Time/Frequency masking)
📊 Visualization of CNN feature maps
🎧 Real-time audio prediction system
⚡ Fast inference API (FastAPI / backend service)
🌐 Interactive web dashboard (Next.js + React)
🎨 Modern UI using Tailwind CSS
📈 Training analysis with TensorBoard
📊 Dataset Used

The model is trained on audio datasets such as:

UrbanSound8K (recommended)
ESC-50 dataset
Or custom labeled audio dataset
📌 Data Selection Strategy:
Audio clips are selected based on:
Clear sound labels
Balanced class distribution
Minimum background noise
Each audio file is split into segments if required
Converted into Mel Spectrogram images for CNN training
🧪 Model Architecture
Input: Mel Spectrogram (2D image)
Backbone: ResNet-style CNN
Layers:
Conv2D → BatchNorm → ReLU
Residual Blocks
Fully Connected Layer
Output: Softmax classification
⚙️ Setup Instructions
📦 Clone Repository
git clone https://github.com/deepsharma28/audio-cnn-visualizer.git
cd audio-cnn-visualizer
🐍 Backend Setup (PyTorch)
pip install -r requirements.txt

Run training:

python train.py

Run inference API:

python app.py
🌐 Frontend Setup (Next.js Dashboard)
cd frontend
npm install
npm run dev
📌 Results
High accuracy achieved using spectrogram-based CNN learning
Strong generalization using augmentation techniques
Real-time prediction with visual feedback dashboard
🔗 Project Link
https://github.com/deepsharma28/audio-cnn-visualizer
