# Full-Stack App with CI/CD

This project demonstrates a simple full-stack application with Python backend and React frontend, set up with GitHub Actions for CI/CD.

## Project Structure

- `backend/`: Python Flask application
- `frontend/`: React application
- `.github/workflows/`: GitHub Actions CI/CD pipeline

## Backend

The backend is a simple Flask app that returns a hello message.

### Running Locally

```bash
cd backend
python3 -m pip install -r requirements.txt
python3 app.py
```

### Testing

```bash
cd backend
python3 -m pytest
```

## Frontend

The frontend is a simple React app displaying a hello message.

### Running Locally

```bash
cd frontend
npm install
npm start
```

### Testing

```bash
cd frontend
npm test -- --coverage --watchAll=false
```

## CI/CD

The GitHub Actions workflow runs on pull requests to the `main` branch and performs:

- **Frontend**:
  - ESLint for linting
  - Prettier for code formatting checks
  - Jest tests with coverage

- **Backend**:
  - flake8 for linting
  - black for code formatting checks
  - pytest for testing

Ensure all checks pass before merging PRs.

## Testing the CI Pipeline

To test the CI/CD pipeline, create a pull request from a feature branch.