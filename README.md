# NOVA Chatbot (Flask + Gemini)
# 🤖 Gemini Chatbot using Flask  
A simple and elegant web-based chatbot application built using **Flask** and **Google Gemini (Generative AI)**.  
This project demonstrates how to integrate Google's Generative AI models into a Python web application and deploy an interactive chat interface.

---

## 🚀 Features

✔ Simple and beautiful UI  
✔ Real-time chat responses using Gemini API  
✔ AJAX-based message sending (no page reloads)  
✔ Fully responsive (works on desktop & mobile)  
✔ Easy to run locally  
✔ Secure — API key stored in environment variables  

---

## 🛠️ Tech Stack

### **Backend**
- Python 3
- Flask framework  
- Google Generative AI (Gemini API)

### **Frontend**
- HTML / Bootstrap 5
- JavaScript (jQuery for AJAX)

---

## 📁 Project Structure
Chatbot/
│
├── app.py # Main Flask backend
├── requirements.txt # Python dependencies
├── .env.example # Example environment file
├── templates/
│ └── index.html # Chat page UI
└── static/ # (Optional if future CSS/JS added)

---

## 🔧 Installation & Setup

Follow these steps to run NOVA on your local machine.

---

1️⃣ Clone the Repository
git clone https://github.com/YOUR_USERNAME/nova-chatbot.git
cd nova-chatbot

2️⃣ Create a Virtual Environment (Recommended)
python -m venv venv

Activate:
venv\Scripts\Activate.ps1

3️⃣ Install Required Libraries
pip install -r requirements.txt

If you don’t have the file yet, install manually:
pip install flask google-generativeai

4️⃣ Create Your .env File
Copy the sample file:
copy .env.example .env

Edit .env and replace values:
GOOGLE_API_KEY=your_real_api_key_here
SECRET_KEY=your_flask_secret_key

5️⃣ Run the Chatbot
python app.py

Your app will start at:

👉 http://127.0.0.1:5000

💬 How It Works
----------Frontend Workflow----------
--> User types a message
--> JavaScript sends it to backend using AJAX (/chat endpoint)
--> Message is displayed instantly in user bubble
--> Bot’s response is displayed when backend replies

----------Backend Workflow----------
--> Flask receives user message
--> Gemini model processes message and generates a response
--> Response is returned as JSON
--> Frontend displays bot bubble

---

# ✅ DONE!


