# DSO101 Assignment IV - CI/CD

This project demonstrates a simple Flask backend with automated tests and a GitHub Actions CI/CD pipeline.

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

## Deployment

Render is configured to auto-deploy on push to the `main` branch. Use a start command like:

```
gunicorn app:app
```
