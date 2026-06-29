# Render-FastAPI-Project

A minimal FastAPI application configured for deployment on Render.

## Features

- FastAPI framework
- Single home (`/`) endpoint
- Ready for Render deployment
- Lightweight starter template

## Project Structure

```
Render-FastAPI-Project/
│── main.py
│── requirements.txt
└── README.md
```

## Installation

1. Clone the repository

```bash
git clone https://github.com/<your-username>/Render-FastAPI-Project.git
cd Render-FastAPI-Project
```

2. Create a virtual environment

```bash
python -m venv .venv
```

3. Activate the environment

**Windows**

```bash
.venv\Scripts\activate
```

**macOS/Linux**

```bash
source .venv/bin/activate
```

4. Install dependencies

```bash
pip install -r requirements.txt
```

## Run Locally

```bash
uvicorn main:app --reload
```

The application will be available at:

```
http://127.0.0.1:8000/
```

## API Endpoint

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/` | Returns a welcome message |

## Tech Stack

- Python
- FastAPI
- Uvicorn

## Deployment

This project is intended for deployment on **Render**.

Start Command:

```bash
uvicorn main:app --host 0.0.0.0 --port $PORT
```
