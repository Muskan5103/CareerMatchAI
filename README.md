
# 🚀 CareerMatch AI

<h3 align="center">
  AI-Powered Resume Analysis & Intelligent Job Matching Platform
</h3>

<p align="center">
  Connecting the right talent with the right opportunities.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Machine_Learning-FF6F00?style=for-the-badge"/>
</p>

---

## 📌 About The Project

CareerMatch AI is an intelligent recruitment platform designed to simplify the job search and hiring process.

It analyzes candidate resumes, extracts relevant skills, and compares them with job requirements to generate job matching scores and identify skill gaps.

The platform supports two primary user roles: Candidates and Recruiters.

## ✨ Key Features

### 👤 Candidate Module
- Candidate registration and secure login.
- Profile creation and management.
- Resume upload and management.
- Automatic resume text extraction.
- Skill extraction from resumes.
- Job discovery and matching.
- Job match percentage.
- Skill gap analysis.
- Job application management.

### 🏢 Recruiter Module
- Recruiter registration and authentication.
- Recruiter profile management.
- Job posting and management.
- Applicant management.
- Candidate resume review.

### 🤖 AI & Resume Analysis
- PDF and DOCX resume processing.
- Automatic skill extraction.
- TF-IDF vectorization.
- Cosine similarity-based job matching.
- Match score calculation.
- Skill gap identification.

### 🔔 Notifications
- Application-related notifications.
- Platform activity updates.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Backend | Python, Django |
| Frontend | HTML, CSS, JavaScript |
| Database | PostgreSQL |
| Machine Learning | Scikit-learn |
| NLP / Text Processing | TF-IDF, Cosine Similarity |
| Resume Processing | PyPDF, PyMuPDF, python-docx |
| Environment | Python Virtual Environment |
| Version Control | Git & GitHub |

## 📂 Project Structure

```text
CareerMatchAI/
│
├── accounts/
├── applications/
├── jobs/
├── notifications/
├── resumes/
│
├── config/
├── static/
│   └── css/
│
├── templates/
├── .env.example
├── .gitignore
├── manage.py
├── requirements.txt
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/Muskan5103/CareerMatchAI.git
```

### 2. Navigate to project directory

```bash
cd CareerMatchAI
```

### 3. Create virtual environment

```bash
python -m venv venv
```

### 4. Activate virtual environment

Windows:

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure environment variables

Create your local `.env` file using the example:

```bash
copy .env.example .env
```

Configure the required settings:

- DJANGO_SECRET_KEY
- DJANGO_DEBUG
- DJANGO_ALLOWED_HOSTS
- DB_NAME
- DB_USER
- DB_PASSWORD
- DB_HOST
- DB_PORT

Use your own secret key and PostgreSQL credentials.

### 7. Create PostgreSQL database

Create a database named:

```text
careermatch_ai
```

Update your `.env` file with your PostgreSQL credentials.

### 8. Apply database migrations

```bash
python manage.py migrate
```

### 9. Create administrator account

```bash
python manage.py createsuperuser
```

### 10. Run the development server

```bash
python manage.py runserver
```

Open in your browser:

```text
http://127.0.0.1:8000/
```

## 🧠 How Job Matching Works

1. Candidate uploads a resume.
2. Resume text is extracted from the uploaded document.
3. Relevant skills are identified.
4. Job descriptions and candidate skills are processed using TF-IDF.
5. Cosine similarity calculates the matching score.
6. The system identifies missing skills and presents skill-gap information.

## 🔐 Security

- Role-based access control.
- Secure authentication.
- Environment-based configuration.
- Resume file validation.
- Protection of sensitive credentials.

## 🎯 Project Objective

To make recruitment more efficient by automating resume analysis, improving job discovery, and helping candidates understand how their skills align with job requirements.

## 👩‍💻 Developed By

**Muskan Mahajan**

Full Stack Python Developer | Django Developer

- GitHub: https://github.com/Muskan5103
- LinkedIn: https://www.linkedin.com/in/muskan-mahajan-a70209252/

---

<p align="center">
  ⭐ If you find this project interesting, explore the repository!
  <br/>
  <b>Building smarter career opportunities with AI.</b> 🚀
</p>
