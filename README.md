# 🧠 Medical AI Prediction System

**Heart Failure Risk Prediction and Oral Cancer Detection**

---

# 📖 Overview

This project is a **full-stack AI-based medical prediction system** designed to analyze health-related inputs and generate predictive insights.

The system provides:

* ❤️ Heart Failure Risk Prediction using clinical parameters
* 🦷 Oral Cancer Detection using medical image classification
* 🤖 AI Chatbot for explaining prediction outputs
* 🗄 MongoDB storage for saving prediction results

The application integrates **machine learning models, deep learning, backend APIs, and a modern frontend interface** into a single workflow.

---

# 🚀 Features

## ❤️ Heart Failure Risk Prediction

* Accepts structured clinical parameters
* Uses a **Random Forest machine learning model**
* Returns probability-based risk percentage
* Stores prediction results in MongoDB

---

## 🦷 Oral Cancer Detection

* Accepts oral cavity images
* Uses a **CNN deep learning model**
* Automatically processes and resizes images
* Returns cancer probability

---

## 🤖 AI Chatbot Integration

* Generates explanations for prediction outputs
* Uses **Gemini API**
* Produces structured responses based on results

---

# 🧰 Tech Stack

## Backend

* FastAPI
* TensorFlow
* Scikit-learn
* MongoDB
* NumPy
* Pandas
* Pillow
* Pydantic
* Uvicorn
* Google Gemini API

---

## Frontend

* React
* Vite
* TailwindCSS
* Axios

---

# 🏗 Project Structure

```
Heart-Disease-Oral-Cancer/

├── backend/
│   ├── models/
│   │   ├── heart_failure_rf_model.pkl
│   │   └── oral_cancer_model.h5
│   │
│   ├── routes/
│   │   ├── heart.py
│   │   ├── oral.py
│   │   └── chatbot.py
│   │
│   ├── uploads/
│   │
│   ├── main.py
│   ├── db.py
│   ├── config.py
│   ├── models_loader.py
│   ├── requirements.txt
│   └── .env
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── services/
│   │
│   ├── package.json
│   ├── vite.config.js
│   └── .env
│
├── docker-compose.yml
└── README.md
```

---

# ⚙️ Environment Setup

Create the following file:

```
backend/.env
```

Add:

```
MONGO_URL=mongodb+srv://<username>:<password>@cluster.mongodb.net
DB_NAME=medical_ai_db
GEMINI_API_KEY=your_gemini_api_key_here
```

Replace placeholders with valid credentials.

---

# ▶️ Running the Backend

Navigate to backend directory:

```
cd backend
```

Create virtual environment:

```
python -m venv venv
```

Activate environment:

**Windows**

```
venv\Scripts\activate
```

**Mac/Linux**

```
source venv/bin/activate
```

Install dependencies:

```
pip install -r requirements.txt
```

Run FastAPI server:

```
uvicorn main:app --reload
```

Backend runs at:

```
http://localhost:8000
```

---

# ▶️ Running the Frontend

Open a new terminal.

Navigate to frontend:

```
cd frontend
```

Install dependencies:

```
npm install
```

Run frontend:

```
npm run dev
```

Frontend runs at:

```
http://localhost:5173
```

---

# 🔗 API Endpoints

## Heart Prediction

```
POST /predict-heart
```

Returns:

```
risk_percentage
```

---

## Oral Cancer Prediction

```
POST /predict-oral
```

Accepts:

```
Image file
```

Returns:

```
cancer_probability
```

---

## Chatbot

```
POST /chat
```

Accepts:

```
message
```

Returns:

```
AI-generated response
```

---

# 🔄 System Workflow

```
User Input
     ↓
Frontend (React)
     ↓
FastAPI Backend
     ↓
Machine Learning Models
     ↓
Prediction Generated
     ↓
MongoDB Storage
     ↓
Chatbot Response
     ↓
Result Displayed
```

---
