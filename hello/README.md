# Dockerized Flask Hello World App

This project demonstrates how to containerize a simple Flask application using Docker.

## Tech Stack
- Python
- Flask
- Docker

## How to Run

```bash
docker build -t hello-flask .
docker run -p 5000:5000 hello-flask