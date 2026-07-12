# 🎓 Quiz Evaluation System

A modern **Quiz Evaluation System** that allows administrators to create and manage quizzes while enabling students to participate in online examinations with automatic evaluation and instant result generation.

## 🌐 Live Demo

**Project URL:** https://concrete-lime-g7dqtyis.edgeone.dev/

---

## 📖 Overview

The Quiz Evaluation System is an online examination platform designed to simplify quiz creation, management, and evaluation. It provides separate interfaces for administrators and students. Administrators can manage quizzes, questions, and users, while students can attempt quizzes and receive instant results after submission.

---

## ✨ Features

### 👨‍💼 Admin Features

- Secure Admin Login
- Dashboard with statistics
- Create, Update, and Delete Quizzes
- Add, Edit, and Remove Questions
- Set Correct Answers
- Assign Marks to Questions
- View Student Performance
- Manage Users
- Analyze Quiz Results

### 👨‍🎓 Student Features

- User Registration
- Secure Login
- View Available Quizzes
- Attempt Online Quizzes
- Timer-Based Examination
- Auto Submit on Time Completion
- Instant Result Generation
- View Previous Results
- Performance Dashboard

### ⚡ Evaluation Features

- Automatic Answer Checking
- Instant Score Calculation
- Percentage Calculation
- Pass/Fail Status
- Correct & Incorrect Answer Count
- Result History
- Leaderboard Support

---

## 🛠️ Tech Stack

### Frontend

- HTML5
- CSS3
- JavaScript
- Bootstrap / Tailwind CSS
- React.js

### Backend

- Node.js
- Express.js

### Database

- MongoDB

### Authentication

- JWT Authentication
- Password Hashing (bcrypt)

### Deployment

- EdgeOne

---

## 📂 Project Structure

```text
Quiz-Evaluation-System/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── assets/
│   │   ├── services/
│   │   └── App.js
│   └── package.json
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   ├── server.js
│   └── package.json
│
├── README.md
└── package.json
```

---

## 🚀 Getting Started

### Clone the Repository

```bash
git clone https://github.com/yourusername/quiz-evaluation-system.git
```

### Navigate to Project

```bash
cd quiz-evaluation-system
```

### Install Dependencies

```bash
npm install
```

### Start Backend

```bash
npm start
```

### Start Frontend

```bash
npm run dev
```

---

## ⚙️ Environment Variables

Create a `.env` file inside the backend directory.

```env
PORT=5000

MONGODB_URI=your_mongodb_connection_string

JWT_SECRET=your_secret_key
```

---

## 📊 Quiz Workflow

```text
Student Login
      │
      ▼
Select Quiz
      │
      ▼
Read Instructions
      │
      ▼
Start Quiz
      │
      ▼
Answer Questions
      │
      ▼
Submit Quiz
      │
      ▼
Automatic Evaluation
      │
      ▼
Score Generation
      │
      ▼
Save Result
      │
      ▼
View Dashboard
```

---

## 📸 Screenshots

- Home Page
- Login Page
- Registration Page
- Admin Dashboard
- Student Dashboard
- Quiz Interface
- Result Page
- Leaderboard

---

## 📋 Core Modules

- Authentication Module
- User Management
- Quiz Management
- Question Management
- Evaluation Engine
- Result Management
- Dashboard Analytics

---

## 📈 Future Enhancements

- AI-Based Question Generation
- Negative Marking
- Subjective Question Evaluation
- PDF Certificate Generation
- Email Notifications
- Multi-language Support
- Dark Mode
- Mobile App
- Live Quiz Sessions
- Random Question Generation

---

## 🔐 Security

- JWT Authentication
- Password Encryption
- Secure API Routes
- Role-Based Access
- Input Validation
- Protected Resources
- Session Management

---

## 📊 Result Evaluation

The system automatically calculates:

- Total Questions
- Attempted Questions
- Correct Answers
- Wrong Answers
- Total Marks
- Percentage
- Pass/Fail Status
- Time Taken

---

## 💡 Advantages

- Fully Automated Evaluation
- Instant Results
- Secure Authentication
- Responsive Design
- Easy Quiz Management
- User-Friendly Interface
- Fast Performance
- Scalable Architecture

---

## 🌍 Live Demo

**Visit Here:** https://concrete-lime-g7dqtyis.edgeone.dev/

---

## 👨‍💻 Author

**Spandan Parhi**
---

## 📄 License

This project is licensed under the **MIT License**.

---

## ⭐ Support

If you found this project useful, please consider giving it a ⭐ on GitHub.
