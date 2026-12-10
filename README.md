# Job Application Generator

Personal project by [Ayush Prajapati](https://github.com/ayushp2563).

A Streamlit app that uses LangChain and Groq's LLaMA-3 model to draft tailored resumes and cover letters from a job posting URL.

Portfolio: [prajapatiayush.in](https://prajapatiayush.in) · GitHub: [github.com/ayushp2563](https://github.com/ayushp2563)

## What it does

- Drafts a tailored resume or cover letter from a job posting URL.
- Extracts job details from that page: role, experience, and skills, plus the company name and the description text used in the draft.
- Can also draft a cold email. With `HUNTER_API_KEY` set, it can look up a recruiter email through Hunter.io. The draft is shown in the app and can be downloaded as Markdown.
- Accounts use email and a bcrypt-hashed password. Each user can save jobs, generated documents, and portfolio entries.
- Portfolio entries can be uploaded as a CSV with `Techstack` and `Links` columns, or added by hand. The LinkedIn import control reports that import is still in development.
- Matches a user's saved portfolio items to the job's skills with simple text matching, and includes those links in the cover letter and cold email prompts.

## Tech stack

- Python
- Streamlit
- LangChain
- Groq, model `llama-3.3-70b-versatile`
- SQLAlchemy, with SQLite as the default database

Users, saved jobs, generated documents, and portfolio entries are stored with SQLAlchemy. When `DATABASE_URL` is unset, the app uses SQLite at `sqlite:///./cover_letter_app.db`. Set `DATABASE_URL` to another SQLAlchemy URL to use a different database. `psycopg2-binary` is listed in `requirements.txt`, so a PostgreSQL URL can be used.

## Setup

### Clone the repository

```bash
git clone https://github.com/ayushp2563/job-application-generator.git
cd job-application-generator
```

### Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate  # macOS/Linux
venv\Scripts\activate     # Windows
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Environment variables

Create a `.env` file in the project root. `GROQ_API_KEY` is required.

```
GROQ_API_KEY=your_groq_api_key_here
```

Optional:

```
DATABASE_URL=sqlite:///./cover_letter_app.db
HUNTER_API_KEY=your_hunter_api_key_here
```

## Usage

```bash
streamlit run main.py
```

Register or log in, paste a job posting URL, and choose Cover Letter, Resume, or Cold Email.

## Project structure

```
job-application-generator/
├── main.py                 # Streamlit entry point (streamlit run main.py)
├── chains.py               # LangChain prompts and Groq calls
├── database.py             # SQLAlchemy models; SQLite unless DATABASE_URL is set
├── db_operations.py        # Users, jobs, documents, and portfolio queries
├── auth.py                 # Password hashing (bcrypt)
├── portfolio.py            # CSV portfolio helpers; the UI uses db_operations.py
├── utils.py                # Page-text cleaning and optional Hunter.io lookup
├── requirements.txt
├── resource/
│   └── my_portfolio.csv    # Sample portfolio rows
└── README.md
```

## Author

Ayush Prajapati  
[prajapatiayush.in](https://prajapatiayush.in)  
[github.com/ayushp2563](https://github.com/ayushp2563)
