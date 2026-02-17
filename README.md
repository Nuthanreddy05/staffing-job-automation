# Staffing Agency Automation Pipeline: End-to-End Walkthrough

This document explains the process for the staffing agency automation system implemented in `staffing_job_apply.py`. This pipeline is designed to target agency portals like JobDiva and Mitchell Martin for rapid application generation and recruiter outreach.

## 🛠️ Prerequisites & Setup

### 1. System Requirements
- **Python 3.10+**
- **Homebrew** (for macOS dependencies)

### 2. Software Dependencies
```bash
# Install Python libraries
pip install -r requirements.txt

# Install Playwright
playwright install chromium

# Install Tectonic (for PDF generation)
brew install tectonic
```

### 3. Required Configuration (.env)
You need the following keys in your `.env` file:
- `DEEPSEEK_API_KEY`: For JD cleaning and resume tailoring.
- `GEMINI_API_KEY`: For resume evaluation and scoring.
- `JOBDIVA_USERNAME` & `JOBDIVA_PASSWORD`: For authenticated agency portal access.
- `GMAIL_USER` & `GMAIL_APP_PASSWORD`: For automated recruiter outreach (drafts or sends).

---

## 📐 The Staffing Pipeline Process

The staffing pipeline builds upon the core engine of the internet pipeline but adds specialized agency scrapers and an outreach layer.

1. **Agency Scraping**:
   - **JobDiva**: Authenticates into the portal, searches for jobs (e.g., "Software Engineer"), and extracts full details from the "Details" buttons.
   - **Mitchell Martin**: Scrapes public listings from the agency website.
2. **AI Filtering**:
   - Uses an **AI Universal Extractor** to determine if a job matches your 5-year experience profile and checks for blockers (sponsorship, citizenship).
3. **Tailoring & Evaluation**:
   - Leverages the core `job_auto_apply_internet.py` logic to write, score, and refine the resume until it hits a score of 85+.
4. **Recruiter Outreach**:
   - Automatically identifies recruiter names/emails from the JD.
   - **AI Email Drafting**: Generates a high-confidence, conversational outreach email using a personalized "Personal Initialization" framework.
   - **Gmail Integration**: Automatically creates a draft in your Gmail "Drafts" folder with the tailored PDF attached.

---

## 🚀 How to Execute

### 1. Run for Public Agency (Mitchell Martin)
```bash
python staffing_job_apply.py --agency mitchell_martin --query "Software" --max_jobs 5
```

### 2. Run for Authenticated Portal (JobDiva)
```bash
python staffing_job_apply.py --use-jobdiva --query "Software Engineer" --hours-limit 48
```

### 3. Enable Direct Email (Careful!)
Add the `--send-email` flag to bypass drafts and send directly to the recruiter.

---

## 📂 Repository Structure (The "Clean 10")

1. `staffing_job_apply.py`: The staffing-specific orchestrator.
2. `job_auto_apply_internet.py`: The core engine (Logic provider).
3. `resume_json_prompt_v3.txt`: Tailoring instructions.
4. `resume_evaluator_prompt_v3.txt`: Evaluation logic.
5. `resume_iteration_prompt_v3.txt`: Refinement logic.
6. `base_resume.tex`: Your primary resume template.
7. `resume_template.tex`: The formatting structure.
8. `requirements.txt`: Dependencies.
9. `README.md`: This guide.
10. `.gitignore`: Protection for your secrets.
