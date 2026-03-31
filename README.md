# 🏥 MedX – AI Clinical Validation System

AI-powered clinical validation system for prescription analysis using OCR, RAG, and voice interaction.

---

## 📌 Overview

MedX is a healthcare support system that helps analyze prescriptions, identify possible drug interactions, and assist medical professionals through intelligent automation. The project combines OCR, Retrieval-Augmented Generation (RAG), and Voice AI to improve prescription validation and clinical workflow support.

---

## 🚀 Features

- 📸 Prescription scanning using OCR  
- 💊 Drug interaction detection with status output:
  - SAFE  
  - CAUTION  
  - NOT SAFE  
- 🧠 RAG-based intelligent clinical validation  
- 🎤 Voice assistant for hands-free interaction  
- 👨‍⚕️ Patient and doctor record management  
- 🚨 Alert system using Email / SMS notifications  

---

## 🛠️ Tech Stack

### Frontend
- React (Vite)  
- Axios  

### Backend
- FastAPI  
- Uvicorn  

### AI / ML
- EasyOCR  
- Sentence Transformers (`all-MiniLM-L6-v2`)  
- Gemini API  

### Database
- MongoDB Atlas  
- ChromaDB  

---

## ⚙️ Setup Instructions

### 1. Clone the repository
git clone https://github.com/your-username/medx-project.git
cd medx-project

2. Create a virtual environment
python -m venv venv
venv\Scripts\activate

4. Install dependencies
pip install -r requirements.txt

6. Configure environment variables
Create a .env file and add:

GEMINI_API_KEY=your_key
MONGO_URI=your_mongodb_uri
ALERT_SENDER_EMAIL=your_email
ALERT_APP_PASSWORD=your_app_password

7. Run the backend
uvicorn module2_rag.src.api:app --reload

8. Run the frontend
cd medx-frontend
npm install
npm run dev

📡 Core Modules
OCR Module – Extracts text from prescription images
Validation Module – Checks drug safety and interactions
Voice Module – Supports voice-based interaction
History Module – Stores patient and doctor records
Alert Module – Sends notifications when risk is detected
