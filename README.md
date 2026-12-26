# FastAPI Issue Tracker

A simple REST API built with FastAPI to create, retrieve, update, and manage issues.

## Features

- Create and list issues with UUIDs, priorities, and statuses
- Persistent local JSON storage
- Automatic interactive API documentation via Swagger UI

## Setup & Installation

1. **Clone the repository:**

   ```bash
   git clone <your-repo-url>
   cd FastAPI-issue-tracker
   ```

2. **Create and activate a virtual environment:**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Running the App

Start the development server:

```bash
fastapi dev app/main.py
```

_(Or if using Uvicorn directly: `uvicorn app.main:app --reload`)_

Once running, open your browser to view the interactive API docs:

- **Swagger UI:** http://127.0.0
- **ReDoc:** http://127.0.0

## API Endpoints

| Method | Endpoint          | Description         |
| :----- | :---------------- | :------------------ |
| `GET`  | `/api/v1/issues/` | Retrieve all issues |
| `POST` | `/api/v1/issues/` | Create a new issue  |
