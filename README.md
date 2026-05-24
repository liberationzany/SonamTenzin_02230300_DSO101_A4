# DSO101 Assignment IV - CI/CD Report

## Title

Build a Complete CI/CD Pipeline with Testing and Deployment

## Objective

Implement a working DevOps pipeline that builds, tests, and deploys a simple backend app with automation.

## Project Overview

This project is a minimal Flask backend with a health endpoint, unit tests using pytest, and a GitHub Actions CI workflow that installs dependencies and runs tests on every push to `main`.

## Tools Used

- GitHub
- GitHub Actions
- Render (auto-deploy on push)
- Flask + pytest

## Project Structure

```
.
├── app.py
├── test_app.py
├── requirements.txt
└── .github
    └── workflows
        └── ci.yml
```

## Run Locally

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

## Run Tests

```bash
pytest
```

## CI/CD Pipeline

Workflow file: .github/workflows/ci.yml

Pipeline steps:

1. Checkout code
2. Set up Python 3.10
3. Install dependencies
4. Run pytest
5. Print deploy message (Render handles actual deployment)

## Test Evidence

Command used:

```bash
c:/python314/python.exe -m pytest -q
```

Result:

```
1 passed in 0.29s
```

Test report file: TEST_REPORT.md

## Deployment

Render is configured to auto-deploy on push to the `main` branch. Use a start command like:

```
gunicorn app:app
```

## Live App URL

https://sonamtenzin-02230300-dso101-a4.onrender.com

## GitHub Repo

https://github.com/liberationzany/SonamTenzin_02230300_DSO101_A4.git

## Screenshots (Evidence)

### GitHub Actions Success Run

Paste screenshot here:

![GitHub Actions Success](./screenshots/github-actions-success.svg)


### Test Output

Paste screenshot here:

![Test Output](./screenshots/test-output.svg)


### Live App Page

Paste screenshot here:

![Live App](./screenshots/live-app.svg)
