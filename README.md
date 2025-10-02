# Docker & Docker Compose Lab

This lab shows how to run databases and admin GUIs using Docker Compose. It includes MySQL with phpMyAdmin, and PostgreSQL with pgAdmin. Data is persisted with volumes, and pgAdmin waits until PostgreSQL is healthy before starting. All credentials are stored in a .env file.

## How to Run
1. Clone the repo and go inside:
   git clone <https://github.com/Deepak-Tamizhalagan/Docker-Docker-compose.git>
   cd docker-lab

2. Copy the example environment file and update with your credentials:
   cp .env.example .env

3. Start MySQL + phpMyAdmin:
   docker compose up -d
   Open phpMyAdmin at http://localhost:8081

4. Start PostgreSQL + pgAdmin:
   docker compose -f docker-compose.pg.yml up -d
   Open pgAdmin at http://localhost:8082

## Files
- docker-compose.yml (MySQL + phpMyAdmin)
- docker-compose.pg.yml (PostgreSQL + pgAdmin)
- .env ( environment file)
- screenshots/ (contains proof of work)

## Features
- Multi-service orchestration with Docker Compose
- Persistent volumes for MySQL and PostgreSQL
- pgAdmin waits for PostgreSQL using healthcheck
- Environment variables used for credentials
