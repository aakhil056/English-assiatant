# 🚀 English tutorial and speaking practice assistant 

An AI-powered backend API designed to serve as an interactive English language tutor. This service listens to user input, analyzes it using Google's Gemini AI, and provides instant, gentle grammar corrections and encouragement to help users improve their conversational skills.

## ✨ Features
* **Real-Time Grammar Checking:** Processes text input and returns concise, helpful feedback.
* **AI-Powered:** Utilizes the Google Gemini 1.5 Flash model for fast and intelligent responses.
* **Cross-Origin Ready:** Fully configured with CORS middleware to accept requests from any frontend website.
* **Containerized:** Includes a Dockerfile for easy, reliable deployment on cloud platforms.

## 🛠️ Tech Stack
* **Language:** Python 3.9
* **Framework:** FastAPI
* **AI Engine:** Google Generative AI (Gemini)
* **Server:** Uvicorn
* **Deployment:** Docker / Hugging Face Spaces

## 🔌 API Endpoints

### 1. Health Check
* **URL:** `/`
* **Method:** `GET`
* **Description:** Verifies that the AI Brain is online and running.
* **Response:** `{"message": "XLR8 Academy AI Brain is Live!"}`

### 2. Check Grammar
* **URL:** `/check-grammar`
* **Method:** `POST`
* **Description:** Sends student text to the AI for grammar analysis.
* **Body (JSON):**
  ```json
  {
    "text": "I is going to the market.",
    "practice_mode": false,
    "ignore_capitalization": false
  }
  
## 3.Response (JSON):

{
  "tutor_feedback": "Almost! You should say 'I am going to the market.'"
}
💻 Local Setup & Installation
If you want to run this backend on your own computer, follow these steps:

## 4.💻 Local Setup & Installation
If you want to run this backend on your own computer, follow these steps
1.git clone repository :
[https://github.com/aakhil056/english-assistant-backend.git](https://github.com/aakhil056/english-assistant-backend.git)
cd english-assistant-backend

2.Install dependencies:
pip install -r requirements.txt

3.Set your API Key:
Create an environment variable named GEMINI_API_KEY with your Google Gemini key.

☁️ Cloud Deployment
This project is configured to deploy instantly on Docker-supported platforms like Hugging Face Spaces or Koyeb. Simply connect your repository, set the GEMINI_API_KEY in the environment variables, and expose port 7860.
