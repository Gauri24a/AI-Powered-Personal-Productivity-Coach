# AI-Powered Personal Productivity Coach

An intelligent AI-based productivity assistant designed to help students optimize their academic routines, manage time effectively, and improve overall productivity through personalized planning and recommendations.

---

## 📌 Project Overview
The **AI-Powered Personal Productivity Coach** is an interactive chatbot system that acts as a virtual academic mentor. It analyzes user inputs related to study habits, schedules, and goals to generate customized routines, productivity plans, and actionable suggestions.

The system combines **Artificial Intelligence, Machine Learning, and Natural Language Processing (NLP)** to bridge the gap between productivity theory and practical implementation for students and young professionals.

---

## 🎯 Objectives
- Assist students in planning daily and weekly study routines
- Provide AI-driven academic productivity suggestions
- Improve time management and goal-setting behavior
- Offer an interactive and user-friendly AI coaching experience

---

## ✨ Key Features
- Personalized routine and schedule generation  
- Smart productivity and academic suggestions  
- NLP-based conversational chatbot interface  
- Voice-based interaction (text-to-speech & speech recognition)  
- Modular architecture for future enhancements  

---

## 🏗️ System Architecture
The project follows a modular, scalable architecture:

- **Frontend**
  - Streamlit-based GUI
  - Command-line and voice interaction
  - Pyttsx3 (Text-to-Speech)
  - SpeechRecognition (Voice Input)

- **Backend**
  - Flask-based server
  - REST API (`/predict`) for productivity analysis
  - Session handling and request management

- **Machine Learning & AI**
  - Scikit-learn models for prediction
  - Joblib for model deployment
  - NLP-based chatbot logic
  - GPT4All integration for natural interactions

- **Recommendation Engine**
  - Rule-based and ML-driven productivity analysis
  - Customized study and habit suggestions

---

## 🧠 How It Works
1. The user interacts with the chatbot via text or voice.
2. User inputs (schedule, goals, habits) are processed using NLP.
3. The backend analyzes inputs using ML models and custom logic.
4. Personalized routines and productivity recommendations are generated.
5. The system continuously adapts suggestions based on user responses.

---

## 🛠️ Tech Stack
- **Programming Language:** Python  
- **Frontend:** Streamlit  
- **Backend:** Flask  
- **Machine Learning:** Scikit-learn  
- **NLP & AI:** GPT4All, custom NLP logic  
- **Voice Interface:** Pyttsx3, SpeechRecognition  

---

## 📂 Codebase Structure
Key files in the repository:
- `flask_app.py` – Flask backend and API endpoints
- `op.py` – Core chatbot and assistant logic
- `student_model_trainer.py` – ML model training and prediction logic

---

## Installation
1. Clone the repository
   ```bash
   git clone https://github.com/Gauri24a/AI-Powered-Personal-Productivity-Coach.git
   
2. Navigate to the project directory
   cd AI-Powered-Personal-Productivity-Coach

3.Install dependencies
   pip install -r requirements.txt
   
4.Run the application:
   python flask_app.py
or (for Streamlit interface):
   streamlit run app.py

---

##🔮 Future Enhancements
-PDF and marksheet upload with academic performance analysis
-Advanced ML models for deeper personalization
-Analytics dashboard for progress tracking
-Mobile-friendly UI support

---

Author
Gauri Agarwal

---
