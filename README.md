# Naukri Smart Automation

Automates Naukri login, job search, filter application, smart matching, and auto-apply with CSV logging.

## Features

- Login to Naukri with your account credentials.
- Search jobs by configurable keyword, location, and experience.
- Apply optional filters (salary, industry, work mode, job type, freshness).
- Score each job description against your skills.
- Auto-apply to matching jobs (configurable threshold and max applies).
- Log all outcomes to CSV (`applied`, `skipped`, `apply_failed`) with timestamp and job metadata.

## Project Structure

- `app/main.py` - entrypoint.
- `app/config.py` - all search/apply settings.
- `app/driver.py` - Chrome + ChromeDriver initialization.
- `app/login.py` - Naukri login flow.
- `app/job_search.py` - search and filter logic.
- `app/smart_apply.py` - scoring and apply logic.
- `app/application_logger.py` - CSV logging.

## Prerequisites

- Python 3.10+ (3.11 recommended).
- Google Chrome installed.
- Naukri account with valid username/password.

## Setup - Windows

1. Open PowerShell/CMD in project root:
   - `d:\test\naukri-smart-automation`
2. Create and activate virtual environment:
   - `python -m venv .venv`
   - `.venv\\Scripts\\activate`
3. Install dependencies:
   - `pip install -r requirements.txt`
4. Create `.env` file in project root with required values:

```env
EMAIL=your_email@example.com
PASSWORD=your_password

SEARCH_KEYWORD=DevOps Engineer
SEARCH_LOCATION=Hyderabad
SEARCH_EXPERIENCE=4
SEARCH_SALARY=14
SEARCH_INDUSTRY=IT Services & Consulting
SEARCH_WORK_MODE=Remote
SEARCH_JOB_TYPE=Full Time
SEARCH_FRESHNESS=Last 7 days
SKILLS=aws,docker,kubernetes,linux,ci/cd,terraform,github actions,jenkins,cloud

RESULTS_CSV_PATH=applied_jobs.csv
OPEN_SRP_SEO_PAGE_FIRST=true
SKIP_LOCATION_FILTER_WHEN_IN_URL=true

# Optional: set only if you want to force your own driver binary path
# CHROMEDRIVER_PATH=D:\\test\\naukri-smart-automation\\chromedriver-win64\\chromedriver-win64\\chromedriver.exe
```

5. Run:
   - `python app/main.py`

## Setup - Ubuntu

1. Install Python and venv:
   - `sudo apt update`
   - `sudo apt install -y python3 python3-venv python3-pip`
2. Install Google Chrome (if not already installed).
3. In project root, create and activate virtual environment:
   - `python3 -m venv .venv`
   - `source .venv/bin/activate`
4. Install dependencies:
   - `pip install -r requirements.txt`
5. Create `.env` (same as above; use Linux paths if needed).
6. Run:
   - `python app/main.py`

## How ChromeDriver Is Chosen

Driver selection is handled in `app/driver.py`:

1. If `CHROMEDRIVER_PATH` is set in environment, that exact binary is used.
2. If `CHROMEDRIVER_PATH` is not set, `webdriver-manager` auto-downloads and uses a compatible ChromeDriver.

This makes the project portable across Windows and Ubuntu without hardcoding local driver paths.

## Key Config Values (`app/config.py`)

- `SEARCH_KEYWORD` - role/title to search.
- `SEARCH_LOCATION` - location/city.
- `SEARCH_EXPERIENCE` - years of experience.
- `SEARCH_SALARY`, `SEARCH_INDUSTRY` - optional filter values.
- `SEARCH_WORK_MODE`, `SEARCH_JOB_TYPE`, `SEARCH_FRESHNESS` - extra UI filters.
- `SKILLS` - comma-separated list used for job matching.
- `SMART_APPLY` - enable/disable applying.
- `MATCH_THRESHOLD` - minimum score to apply.
- `MAX_APPLY` - max applications per run.
- `RESULTS_CSV_PATH` - where CSV is written.

## CSV Output

Default CSV file path:

- `applied_jobs.csv` (project root)

Columns:

- `timestamp_utc`
- `status`
- `reason`
- `score`
- `company`
- `job_title`
- `job_location`
- `job_url`
- `apply_url`

## Notes

- Naukri UI changes frequently; selectors may need periodic updates.
- Prefer testing with:
  - `SMART_APPLY = False` first, then enable once results look correct.
- To increase strictness:
  - raise `MATCH_THRESHOLD`
  - reduce `MAX_APPLY`
