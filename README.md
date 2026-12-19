# Production-Ready Docker & Nginx Server Template

A lightweight, containerized web application template powered by Python, Nginx (as a reverse proxy), and Docker Compose.

## Project Structure
- app.py — Backend web application
- Dockerfile — Container build instructions for the application
- nginx.conf — Nginx reverse proxy configuration
- docker-compose.yml — Multi-container orchestration setup

## Quick Start

1. Clone the repository:
bash
git clone https://github.com docker-nginx-production-template


2. Start the services:
bash
docker compose up -d --build


3. Verify running containers:
bash
docker compose ps

