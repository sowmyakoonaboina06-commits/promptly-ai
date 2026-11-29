
# ✨ Promptly AI – AI Powered Content Generator

Promptly AI is an AI-powered web application that helps users generate high-quality content quickly and easily using Artificial Intelligence.

The application provides multiple content generation tools, including blog writing, social media content creation, email writing, text summarization, and sentiment analysis.

Users can create an account, log in securely, generate content, and access their personal generation history.

## 🌐 Live Website

https://promptly-ai-ic27.onrender.com

## 🚀 Features

- **AI Content Generator:** Generate content based on user prompts.
- **Blog Writer:** Create engaging blog posts.
- **Social Media Generator:** Generate captions and posts for social media platforms.
- **Email Writer:** Create professional emails.
- **Text Summarizer:** Summarize lengthy text into shorter content.
- **Sentiment Analyzer:** Analyze text sentiment.
- **User Authentication:** Secure registration and login functionality.
- **Personal Generation History:** Users can view their previously generated content.
- **Privacy Protection:** Each user can access only their own generation history.
- **Copy Content:** Copy generated content easily.
- **Download Content:** Download generated content as a text file.

## 🛠️ Technologies Used

### Frontend
- HTML5
- CSS3
- JavaScript

### Backend
- Python
- Flask

### Artificial Intelligence
- Google Gemini API

### Database
- SQLite (Local Development)
- PostgreSQL (Production Database)
- Neon PostgreSQL

### Deployment and Version Control
- GitHub
- Render

## 📂 Project Structure

```text
AI_Content_Generator/
│
├── static/
│   └── style.css
│
├── templates/
│   ├── index.html
│   ├── history.html
│   ├── login.html
│   └── register.html
│
├── app.py
├── ai_engine.py
├── database.py
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

Follow these steps to run Promptly AI on your local machine.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-GITHUB-USERNAME/promptly-ai.git
```

### 2. Open the Project Folder

```bash
cd promptly-ai
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Install Required Packages

```bash
pip install -r requirements.txt
```

### 6. Configure Environment Variables

Create a `.env` file in the project root directory.

Add the following variables:

```env
GEMINI_API_KEY=your_gemini_api_key
SECRET_KEY=your_secret_key
DATABASE_URL=your_postgresql_connection_string
```

For local SQLite development, you can omit DATABASE_URL.

**Important:** Never upload your `.env` file or expose your API keys and database credentials on GitHub.

### 7. Run the Application

```bash
python app.py
```

### 8. Open in Browser

```text
http://127.0.0.1:5000
```

## 🔐 Security and Privacy

- Passwords are stored using password hashing.
- User sessions are managed through Flask.
- API keys and secret credentials are stored in environment variables.
- Generation history is associated with individual user accounts.
- Users cannot access another user's generation history.

## 🎯 Project Objective

The main objective of Promptly AI is to simplify content creation through Artificial Intelligence by providing multiple useful writing and text analysis tools in a single web application.

## 🔮 Future Enhancements

- Improve the user interface and user experience.
- Add a user profile management page.
- Enhance mobile responsiveness.
- Add more AI-powered content generation tools.
- Improve content organization and management.

## 👩‍💻 Developed As

**Internship Project**

**Project Name:** Promptly AI – AI Powered Content Generator

**Domain:** Artificial Intelligence and Web Development

## 📄 License

This project is developed for educational and internship purposes.
