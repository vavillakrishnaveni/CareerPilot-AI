# 🚀 CareerPilot AI – AI-Powered Career Automation Platform

CareerPilot AI is an AI-powered career assistance platform built using **n8n, Google Gemini, Google Sheets, and JavaScript**.

It automates important job preparation activities, helping candidates analyze job descriptions, evaluate resume alignment, identify skill gaps, prepare for interviews, and track job applications.

## ✨ Features

### 1. Job Analysis
- Analyzes job descriptions.
- Extracts responsibilities and required skills.
- Identifies preferred skills and resume keywords.
- Generates important interview topics.

### 2. Resume Matcher
- Accepts resume PDF uploads.
- Extracts candidate information and technical skills.
- Compares resume content with job requirements.
- Generates an AI-based resume match estimate.
- Identifies matched skills and missing skills.

### 3. Skill Gap Analyzer
- Analyzes resume matching results.
- Identifies priority skills.
- Generates a personalized 30-day learning roadmap.
- Recommends a portfolio project.

### 4. Interview Preparation
- Generates technical interview questions and answers.
- Provides coding questions and approaches.
- Creates HR and scenario-based questions.
- Offers interview preparation tips.

### 5. Application Tracker
- Records company and job details.
- Tracks application status.
- Stores application dates and follow-up dates.
- Maintains application notes.

## 🛠️ Tech Stack

- **Workflow Automation:** n8n
- **AI Model:** Google Gemini API
- **Programming:** JavaScript
- **Data Storage:** Google Sheets
- **Document Processing:** PDF extraction

## 🔄 Workflow Overview

Each feature is implemented as an independent n8n workflow.

The workflows connect AI processing, JavaScript data transformation, and Google Sheets to automate career preparation tasks.

## ⚙️ Setup

1. Clone this repository.
2. Import the workflow JSON files into your n8n workspace.
3. Configure your Google Gemini API credentials in n8n.
4. Connect your Google Sheets account.
5. Create a spreadsheet with the required sheet tabs and column headers.
6. Update the Google Sheets nodes to use your own spreadsheet.
7. Execute each workflow with sample input data.

## 📂 Repository Structure

```text
CareerPilot-AI/
│
├── 01-Job-Analysis.json
├── 02-Resume-Matcher.json
├── 03-Skill-Gap-Analyzer.json
├── 04-Interview-Preparation.json
├── 05-Application-Tracker.json
├── screenshots/
└── README.md
```

## 🔐 Security

- API credentials should be configured inside n8n.
- Never upload API keys, passwords, or private credentials.
- Do not commit personal resumes or confidential application data.
- Use sample data when demonstrating workflows.

## 🚀 Project Status

All five workflows have been manually tested with sample inputs and connected to Google Sheets where applicable.

## 🔮 Future Enhancements

- Automated job discovery.
- Job recommendation system.
- Email-based application follow-ups.
- Career progress dashboard.
- Advanced interview analytics.

## 👩‍💻 Author

**Vavilla Krishnaveni**

B.Tech – Computer Science and Engineering (AI & ML)

Interested in Backend Development, Artificial Intelligence, and Workflow Automation.

---

⭐ If you find this project interesting, consider giving this repository a star!
