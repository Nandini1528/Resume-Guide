# 📑 ResumeGuide

*A student-centric AI-powered resume builder that helps students create professional, ATS-friendly resumes while learning how to write them effectively.*

<p align="center">
  <a href="https://resume-guide-nifu.vercel.app">
    <img src="https://img.shields.io/badge/🌐%20Live%20Demo-Visit%20Website-success?style=for-the-badge" />
  </a>
  <a href="https://github.com/Nandini1528/ResumeGuide">
    <img src="https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge&logo=github" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white"/>
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express"/>
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwind-css&logoColor=white"/>
  <img src="https://img.shields.io/badge/Gemini_AI-4285F4?style=flat-square"/>
</p>

---

##  Overview

ResumeGuide is a full-stack web application designed to help students and fresh graduates build well-structured, ATS-friendly resumes through guided learning rather than automated content generation.

Unlike traditional resume builders that generate generic content, ResumeGuide encourages users to understand each section of a resume, write authentic content, and improve it with AI-powered guidance. The goal is to help students build confidence while creating resumes that better match industry expectations.

---

##  Live Demo

🔗 **Try ResumeGuide:** **https://resume-guide-nifu.vercel.app**

No installation is required to explore the application.

---

##  Preview

###  Home Interface
<p align="center">
  <img src="./frontend/src/assets/home.png" width="900"/>
</p>

###  Job Description Analysis
<p align="center">
  <img src="./frontend/src/assets/jd.png" width="900"/>
</p>

###  ResumeGuide Story
<p align="center">
  <img src="./frontend/src/assets/ss.png" width="900"/>
</p>

###  AI Chatbot (Raga AI)
<p align="center">
  <img src="./frontend/src/assets/raga.png" width="900"/>
</p>

---

#  Features

- 📄 Step-by-step guided resume creation
- 👀 Real-time live resume preview
- 🎨 Multiple professional resume templates
- 🔄 Switch templates without losing data
- 📥 Export resumes as PDF
- 🤖 AI-powered Resume Assistant (Raga AI)
- 🎯 AI Job Description Analysis
- 💡 ATS optimization suggestions
- 📱 Fully responsive interface

---

#  AI Job Description Analysis

ResumeGuide integrates **Raga AI**, powered by **Google Gemini**, to help users tailor their resumes according to specific job descriptions.

Simply paste a job description and the AI provides:

- Relevant keywords to include
- Missing skills and technologies
- Suggestions on what to highlight
- ATS (Applicant Tracking System) recommendations
- Personalized improvement tips

Rather than writing the resume for users, the AI acts as a mentor by helping improve and refine user-written content.

---

#  Objectives

- Help students understand resume writing fundamentals
- Encourage authentic, self-written resume content
- Improve resume quality through guided learning
- Reduce dependency on copied or generic resumes
- Increase confidence during internship and job applications

---

#  Tech Stack

### Frontend
- React.js
- Tailwind CSS
- HTML5
- JavaScript

### Backend
- Node.js
- Express.js

### Database
- MongoDB

### AI & Tools
- Google Gemini API
- Raga AI
- Git
- GitHub

---

#  Project Structure

```text
ResumeGuide/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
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
└── .gitignore
```

---

#  Installation

### Clone the repository

```bash
git clone https://github.com/Nandini1528/ResumeGuide.git
```

### Navigate into the project

```bash
cd ResumeGuide
```

### Install frontend dependencies

```bash
cd frontend
npm install
```

### Install backend dependencies

```bash
cd ../backend
npm install
```

### Configure environment variables

Create a `.env` file inside the backend directory.

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
GEMINI_API_KEY=your_gemini_api_key
```

### Run the backend

```bash
npm start
```

### Run the frontend

```bash
cd ../frontend
npm start
```

Visit:

```
http://localhost:3000
```

---

#  System Approach

ResumeGuide follows a learning-first approach where users are guided through each section of the resume with contextual prompts and explanations.

Instead of producing generic AI-generated resumes, the platform encourages users to write about their own experiences while using AI to receive constructive suggestions, job-specific insights, and ATS recommendations.

This ensures that every resume remains authentic, personalized, and professionally aligned.

---

#  Future Improvements

- Resume score analyzer
- Cover letter generator
- Additional resume templates
- Dark mode
- Resume version history
- Interview preparation assistant
- LinkedIn profile analyzer
- One-click resume sharing

---

#  Author

**Nandini Dipak Tekwade**

Full-Stack Developer • MERN Stack • UI/UX Enthusiast • AI

**GitHub:** https://github.com/Nandini1528

**LinkedIn:** www.linkedin.com/in/nandini-tekwade

---

#  License

This project is licensed under the MIT License.
