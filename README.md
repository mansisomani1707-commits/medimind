# 🧠 MediMind — AI Health Assistant

## 🌐 Live Demo  
👉 https://medi-mind-nu.vercel.app/

---

## 📌 Overview  
MediMind is an AI-powered health assistant that predicts the risk of heart disease based on user input and medical parameters. It combines machine learning with an intuitive web interface to provide quick, data-driven health insights.

---

## 🎯 Problem Statement  
Early detection of heart-related risks is crucial, but many people lack access to quick and understandable preliminary analysis tools. MediMind aims to bridge this gap by providing an easy-to-use system for basic health risk assessment.

---

## ⚙️ How It Works  
- User inputs medical parameters (age, cholesterol, blood pressure, etc.)  
- Backend processes data using a trained machine learning model  
- Model predicts risk level of heart disease  
- Results are displayed through a clean and interactive dashboard  

---

## ✨ Features  
- 🧠 Machine learning-based prediction system  
- 📊 Interactive dashboard with clear outputs  
- ⚡ FastAPI backend for real-time inference  
- 🎨 Clean and modern UI (React + Vite)  
- 🔍 Uses real medical dataset (UCI Heart Disease Dataset)  
- 📈 Scalable architecture for future expansion  

---

## 🛠 Tech Stack  

**Frontend:**  
- React, Vite, CSS  

**Backend:**  
- Python, FastAPI, Uvicorn  

**Machine Learning:**  
- Scikit-learn, Pandas, NumPy  

---

## 📂 Project Structure  
- `frontend/` → React-based UI  
- `main.py` → FastAPI backend serving ML model  
- `train_model.py` → Model training pipeline  
- `verify_model.py` → Local testing of model inference  

---

## 🚀 Setup Instructions  

### 🔹 Backend Setup  
```bash
python -m venv venv
venv\Scripts\activate   # Windows
source venv/bin/activate  # macOS/Linux

pip install -r requirements.txt
python main.py
