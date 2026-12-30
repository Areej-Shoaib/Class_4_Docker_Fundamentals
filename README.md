# Dockerized Flask App

A simple Flask web app that runs inside a Docker container, built and tested on an AWS EC2 Ubuntu instance.

## Project Structure

```
flask-app/
├── app.py
├── requirements.txt
└── Dockerfile
```

## Steps Followed

1. Launched an AWS EC2 Ubuntu instance and connected to it
2. Updated the system and installed Docker
3. Verified the installation with the `hello-world` container
4. Pulled the `python:3.12-slim` image and listed images and containers
5. Created the Flask app files: `app.py`, `requirements.txt` and `Dockerfile`
6. Pushed the project to GitHub from the EC2 instance
7. Built the Docker image `flask-app:1.0`
8. Ran the container `flask-web` with port mapping `5000:5000`
9. Tested the app locally using `curl` and checked the container logs
10. Accessed the app in the browser using the EC2 public IP

## Technologies Used

Python 3.12, Flask, Docker, AWS EC2
