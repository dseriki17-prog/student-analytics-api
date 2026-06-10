# Student Analytics API – Cloud/DevOps Mini Project

This project is a simple containerized REST API built with Python and Flask. It demonstrates foundational Cloud/DevOps skills including Git, REST APIs, Docker, CI/CD, and deployment readiness.

## Features

- Python Flask REST API
- `/` endpoint for application status
- `/students` endpoint returning sample student analytics data
- `/health` endpoint for health checks
- Dockerfile for containerization
- Docker Compose for local deployment
- GitHub Actions CI pipeline that checks Python code and builds the Docker image

## Tech Stack

- Python
- Flask
- REST API
- Docker
- Docker Compose
- GitHub Actions
- Git/GitHub
- Linux-based CI runner

## How to Run Locally

### Option 1: Run with Python

```bash
pip install -r requirements.txt
python app/main.py
```

Then open:

```text
http://localhost:5000
http://localhost:5000/students
http://localhost:5000/health
```

### Option 2: Run with Docker

```bash
docker build -t student-analytics-api .
docker run -p 5000:5000 student-analytics-api
```

### Option 3: Run with Docker Compose

```bash
docker compose up --build
```

## What This Project Demonstrates

This project demonstrates foundational DevOps and cloud-readiness skills by packaging a REST API into a Docker container and using GitHub Actions to automate basic validation and Docker image building.

## Future Improvements

- Add unit tests with pytest
- Deploy to a cloud platform such as Google Cloud Run, Azure App Service, or AWS Elastic Beanstalk
- Add environment variables for configuration
- Add logging and monitoring
- Add a database connection
