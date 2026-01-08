# Flask Docker App (Beginner)

This is a beginner Flask web application containerized using Docker.
It includes a home endpoint and a health check endpoint.

## Features
- Flask web app
- `/` returns a simple message
- `/health` returns `OK` for health checks
- Runs on port `5000`
- Dockerized using a Dockerfile

## Project Files
- `app.py` - Flask application code
- `requirements.txt` - Python dependencies
- `Dockerfile` - Docker image build instructions

## Run Without Docker (EC2)
Install Flask:
```bash
pip3 install flask


