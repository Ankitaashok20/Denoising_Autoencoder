# RGB Dimensionality Reduction Using Denoising Autoencoder

## 📌 Problem Statement
Digital images in the RGB color space consist of three highly correlated channels (**Red, Green, Blue**), which leads to **high dimensionality and redundancy**. This increases storage requirements and computational cost.  
Additionally, images are often affected by **noise**, which degrades visual quality and performance in computer vision tasks.

This project focuses on **reducing RGB image dimensionality while simultaneously removing noise** using a **Denoising Autoencoder**.

---

## 🎯 Objectives
- Reduce RGB image dimensionality using an autoencoder bottleneck
- Remove noise during image reconstruction
- Preserve important visual features
- Provide a **web-based interface** for image upload and reconstruction

---

## 🧠 Methodology
- A **Convolutional Denoising Autoencoder (CNN-based)** is used
- Noise is intentionally added to input images during training
- The **encoder** compresses RGB images into a low-dimensional latent space
- The **decoder** reconstructs clean images from this representation
- The trained model is deployed using **Flask**

---

## 🛠️ Tech Stack
- **Python**
- **TensorFlow / Keras**
- **OpenCV**
- **Flask**
- **SQLite**
- **HTML, CSS**

---

## 📁 Folder Structure
Main Folder
│
├── Denoising_app
│   ├── Database
│   │   └── users.db
│   │
│   ├── Model
│   │   └── Denoising_autoencoder_cnn.keras
│   │
│   ├── Static
│   │   ├── Uploads
│   │   │   └── (original & reconstructed images)
│   │   └── Style.css
│   │
│   ├── Templates
│   │   ├── Login.html
│   │   ├── Signup.html
│   │   └── Index.html
│   │
│   └── app.py
│
└── MLModel.ipynb


---

## 📄 File Description
- **MLModel.ipynb**  
  Contains image preprocessing, noise addition, model architecture, training, and evaluation of the denoising autoencoder.

- **app.py**  
  Flask backend handling routing, image upload, model inference, and user authentication.

- **Denoising_autoencoder_cnn.keras**  
  Pre-trained CNN-based denoising autoencoder model.

- **users.db**  
  SQLite database used for user authentication.

- **Templates/**  
  HTML files for login, signup, and main interface.

- **Static/Uploads/**  
  Stores uploaded original images and reconstructed images.

---

## ▶️ Steps to Run the Application
### 1️⃣ Navigate to the Project Directory
cd Denoising_app
2️⃣ Create a Virtual Environment
python -m venv venv
3️⃣ Activate the Virtual Environment
On Windows
venv\Scripts\activate
On macOS / Linux
source venv/bin/activate
4️⃣ Install Required Dependencies
pip install flask opencv-python pandas tensorflow
5️⃣ Run the Flask Application
python app.py
6️⃣ Open in Browser
Open the following link in your browser:
http://127.0.0.1:5000/

