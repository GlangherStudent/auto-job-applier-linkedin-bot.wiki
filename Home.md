## Auto Job Applier for LinkedIn – Wiki (EN)

This Wiki explains, step by step, how to install, configure, and use the bot that automatically applies to **LinkedIn Easy Apply** jobs using your preferences and data.

---

## 1. What this bot does

The bot:

- searches LinkedIn jobs using your chosen keywords and locations;
- filters jobs by experience level, job type (full-time, part-time, etc.), and other criteria;
- opens **Easy Apply** forms and fills them automatically:
  - using your personal details,
  - using predefined answers to common questions,
  - using AI-generated (LLM) answers when no predefined match exists;
- keeps track of successful and failed applications in CSV files;
- offers a simple local web interface (Flask) where you can view and filter your application history.

The bot is designed to run **locally**, on your computer, using your own LinkedIn account.

---

## 2. Minimum requirements

- **OS**: Windows 10/11 (Linux/Mac can work, but steps may differ slightly)
- **Python**: 3.10+ (ideally 3.11)
- **Google Chrome** installed
- An active **LinkedIn** account
- (Optional) API keys/tokens for LLM providers (OpenAI, etc.) if you want auto-generated answers

---

## 3. Download and install

### 3.1. Clone the repository

Open a terminal (PowerShell / CMD) and run:

```bash
git clone https://github.com/GlangherStudent/auto-job-applier-linkedin-bot.git
cd auto-job-applier-linkedin-bot
```

### 3.2. Create and activate a virtual environment

```bash
python -m venv venv
venv\Scripts\activate      # Windows
# or: source venv/bin/activate  # Linux/Mac
```

### 3.3. Install dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

---

## 4. Project structure (quick overview)

- `app.py` – the web app (Flask UI) for viewing applied jobs.
- `runAiBot.py` – the main script that runs the auto-apply bot.
- `config/`
  - `personals.py` – your personal details (name, phone, email, city, etc.).
  - `search.py` – keywords, locations, and filters for job searching.
  - `questions.py` – predefined questions/answers used in application forms.
  - `settings.py` – general settings (daily limits, break timings, etc.).
  - `constants.py`, `secrets.py` (if present) – constants and any local-only secrets.
- `modules/` – internal logic: Selenium, AI, CV selection, CSV handling, anti-detection, etc.
- `templates/`
  - `index.html` – the web UI for application history.
- `docs/` – deeper documentation (overview, setup, usage, architecture).

---

## 5. Initial configuration

### 5.1. Personal data (`config/personals.py`)

In this file you set:

- full name;
- contact email;
- phone number;
- city / location;
- your LinkedIn profile link;
- other common fields used in forms.

**Recommendation:** use real, up-to-date data, because the bot will paste it into application forms.

### 5.2. Job search configuration (`config/search.py`)

Here you set:

- `search_terms` list (e.g., “Python Developer”, “Data Analyst”);
- `search_location` (e.g., “Romania”, “Germany (Remote)”);
- experience filters (junior / mid / senior);
- job type filters (full-time, part-time, remote, hybrid, etc.);
- exclude lists for keywords/companies/roles you don’t want.

The bot uses these settings to filter LinkedIn results.

### 5.3. Predefined Q&A (`config/questions.py`)

Add common Easy Apply questions and your standard answers, for example:

- “What is your salary expectation?” – your preferred answer;
- “How many years of experience do you have in X?” – numeric answer;
- Yes/No questions.

When the bot recognizes a question, it uses your predefined answer automatically.

If it cannot find a good match, it can fall back to an **LLM** (AI model) to generate an answer, depending on your settings.

### 5.4. General settings (`config/settings.py`)

Examples:

- maximum applications per day;
- breaks and “reading time” delays between actions (to look more human);
- logging and UI behavior;
- how it selects resumes that are already uploaded to LinkedIn.

---

## 6. How to start the apply bot

### 6.1. Activate the virtual environment

If not already active:

```bash
cd auto-job-applier-linkedin-bot
venv\Scripts\activate
```

### 6.2. Run the bot

```bash
python runAiBot.py
```

What happens:

- Chrome opens and navigates to LinkedIn;
- if you’re not logged in, log in manually;
- the bot starts searching and applying based on your settings;
- progress and errors are shown in the terminal.

---

## 7. Web interface (Flask UI) for application history

### 7.1. Start the UI

In a terminal with the virtual environment activated:

```bash
python app.py
```

Then open in your browser:

```text
http://localhost:5000
```

### 7.2. What you can do in the UI

- view the list of applied jobs (from CSV files);
- filter and sort by:
  - job title,
  - company,
  - application date,
  - status (applied, failed, etc.);
- manually flag items or open job links in a new tab.

This UI is local-only; it does not expose anything publicly.

---

## 8. CSV files and application history

The bot stores applications in CSV files (e.g., in folders like `all_excels/`):

- each row is one application attempt;
- typical columns include:
  - job title,
  - company name,
  - job link,
  - date applied,
  - status (success / fail / skipped),
  - failure reason (if available).

You can open these files with Excel, Google Sheets, or any spreadsheet editor.

---

## 9. Safety, limitations, and best practices

- Use the bot **only on your own LinkedIn account**.
- Respect LinkedIn usage limits — don’t set extremely high applications/day.
- Keep anti-detection delays enabled to mimic human behavior.
- Do not share `config/personals.py`, `secrets.py`, or any API keys.
- The bot doesn’t guarantee job offers — it only helps you apply faster.

---

## 10. Common issues and fixes

### Browser won’t start / Selenium error

- make sure **Google Chrome** is updated;
- ensure dependencies are installed:
  - `pip install -r requirements.txt`.

### Bot gets stuck during applying

Possible causes:

- LinkedIn UI changes;
- unstable internet connection;
- extra popups / dialogs.

In these cases:

1. stop the bot in the terminal (Ctrl + C),
2. restart `runAiBot.py`,
3. check logs and CSVs to see where it stopped.

### AI answers don’t show up

- verify you correctly set LLM provider keys/config;
- verify LLM fallback is enabled in `settings.py`.

---

## 11. Frequently Asked Questions (FAQ)

**Q: Can I use the bot on multiple LinkedIn accounts?**  
A: Technically yes, but it’s recommended to use **one personal account** to reduce risk.

**Q: Can the bot upload new resumes to LinkedIn automatically?**  
A: No. The bot only **selects** among resumes you already uploaded to LinkedIn.

**Q: Can I run the bot on a server / in the cloud?**  
A: It’s possible, but the project is intended to run locally on your machine.

---

## 12. Contributing and reporting issues

- For bugs or suggestions, use GitHub **Issues**:
  - `https://github.com/GlangherStudent/auto-job-applier-linkedin-bot/issues`
- If you want to contribute:
  - fork the repo,
  - create a branch,
  - open a Pull Request with a clear description.

---

## 13. License

This project is licensed under the **GNU Affero General Public License v3 (AGPLv3)**.  
See the `LICENSE` file in the repository for full details.

