# 🥔 Potato Leaf Disease Detection

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-Deep%20Learning-D00000?style=for-the-badge&logo=keras&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Web%20App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

An end-to-end **Deep Learning & Computer Vision** web application built with **TensorFlow/Keras** and **Streamlit** to automatically classify potato leaf images and detect diseases early for sustainable agriculture. Developed as a **2nd-year B.Tech AICTE Virtual Internship project**.

---

## 📌 Project Overview

Potato crops are highly susceptible to foliar diseases such as **Early Blight** and **Late Blight**, which can cause severe yield loss if not identified in time. Manual inspection is slow and error-prone. This application uses a custom-trained **Convolutional Neural Network (CNN)** to analyze uploaded leaf images and return instant disease predictions through an easy-to-use web interface.

---

## ✨ Key Features

- **Instant Disease Classification:** Upload any potato leaf image (`.jpg`, `.png`, `.webp`) and receive real-time predictions.
- **Image Preview:** Inspect the uploaded leaf image directly inside the app before running prediction.
- **Deep Learning Backend:** Powered by a trained CNN model (`trained_plant_disease_model.keras`) built on **128 × 128** RGB image inputs.
- **Interactive UI:** Clean, responsive interface built with **Streamlit** including visual feedback animations.
- **Ready-to-Deploy Setup:** Includes pre-trained model weights, training notebook, and dependency configuration.

---

## 🏷️ Supported Classes

The model is trained on the **Potato** subset of the **Kaggle PlantVillage** dataset and classifies images into three categories:

| Class Name | Condition | Description |
| :--- | :--- | :--- |
| `Potato___Early_blight` | Early Blight | Fungal infection characterized by dark concentric rings on older leaves. |
| `Potato___Late_blight` | Late Blight | Fast-spreading disease causing dark, water-soaked lesions on foliage. |
| `Potato___healthy` | Healthy Leaf | Normal, green potato leaf free from visible fungal or bacterial damage. |

---

## 🧠 Model Architecture & Training

- **Framework:** TensorFlow / Keras (`Sequential` API)
- **Input Size:** `128 × 128 × 3` (RGB images, normalized via `Rescaling(1./255)`)
- **Architecture:**
  - `Conv2D(32, 3×3, ReLU)` → `MaxPooling2D`
  - `Conv2D(64, 3×3, ReLU)` → `MaxPooling2D`
  - `Flatten` → `Dense(64, ReLU)` → `Dense(3, Softmax)`
- **Optimizer & Loss:** Adam Optimizer | Categorical Cross-Entropy
- **Train / Validation Split:** 80% Training / 20% Validation
- **Saved Model:** `trained_plant_disease_model.keras`

---

## 🛠️ Tech Stack

- **Language:** Python
- **Deep Learning & ML:** TensorFlow, Keras
- **Web Framework:** Streamlit
- **Dataset:** [PlantVillage Dataset (Kaggle)](https://www.kaggle.com/datasets/arjuntejaswi/plant-village)
- **Training Environment:** Google Colab (T4 GPU)
- **Version Control:** Git & GitHub

---

## 📂 Project Structure

```text
Potato-Leaf-Disease-Detection/
├── trained_plant_disease_model.keras   # Trained CNN model weights
├── webpy.py                            # Main Streamlit web application
├── Train_potato_disease.ipynb          # Model training notebook
├── requirements.txt                    # Python dependencies
├── Diseases.png                        # Reference banner image
└── README.md                           # Project documentation
```

---

## 🚀 How to Run Locally

### 1. Clone the repository
```bash
git clone [https://github.com/Bhagya242656/Potato-Leaf-Disease-Detection.git](https://github.com/Bhagya242656/Potato-Leaf-Disease-Detection.git)
cd Potato-Leaf-Disease-Detection
```

### 2. Create and activate a virtual environment
**On Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Launch the Streamlit application
```bash
streamlit run webpy.py
```
The app will open automatically in your browser at `http://localhost:8501`.

---

## 🔮 Future Enhancements

- Display **prediction confidence percentages** alongside the predicted class.
- Add **treatment and prevention recommendations** tailored to Early Blight and Late Blight.
- Support **batch image uploads** for analyzing multiple leaves at once.
- Deploy the live web app on **Streamlit Community Cloud** or **Hugging Face Spaces**.

---

## 👩‍💻 Author

**Bhagya Sri Ellapu**
- B.Tech CSE Student | Built during 2nd Year AICTE Virtual Internship
- GitHub: [@Bhagya242656](https://github.com/Bhagya242656)
- Repository: [Potato-Leaf-Disease-Detection](https://github.com/Bhagya242656/Potato-Leaf-Disease-Detection)
-
