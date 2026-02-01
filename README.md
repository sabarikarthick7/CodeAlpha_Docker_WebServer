# CodeAlpha DevOps Task 4 – Docker Web Server

This project is created as part of the CodeAlpha DevOps Internship.

## Project Description
This project demonstrates how to deploy a web server inside a Docker container using NGINX.  
The website is containerized and served on localhost using Docker.

## Technologies Used
- Docker
- NGINX
- HTML & CSS
- Git

## How to Run

1. Build the Docker image:
   docker build -t codealpha .

2. Run the container:
   docker run -d -p 8080:80 codealpha

3. Open browser:
   http://localhost:8080

## Output
The website will run inside a Docker container and be accessible through the browser.

## Author
Sabari Karthick
