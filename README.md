# GamersHub – Docker Setup

GamersHub is a full-stack PC Game Store built with React, Node.js, Express, and MongoDB.

This repository contains the Docker Compose configuration required to run the frontend and backend together.

## Tech Stack

- **Frontend:** React.js, Vite, Redux Toolkit
- **Backend:** Node.js, Express.js
- **Database:** MongoDB Atlas
- **Frontend Server:** Nginx
- **Containerization:** Docker and Docker Compose

## Project Structure

The following three repositories must be cloned into the same parent directory:

```text
GamersHub/
├── gamershub-frontend/
├── gamershub-backend/
└── GamersHub-Docker/
    └── docker-compose.yml
```

## Prerequisites

Install the following:

- Docker Desktop
- Git

Docker Desktop includes Docker Compose.

## Setup Instructions

### 1. Clone the repositories

Clone the frontend, backend, and Docker configuration repositories into the same parent directory.

### 2. Configure environment variables

Create the backend Docker environment file:

```text
gamershub-backend/.env.docker
```

Configure the required MongoDB, JWT, Cloudinary, email, Stripe, and Google authentication environment variables.

Use the appropriate local frontend and backend URLs:

```env
PORT=5000
NODE_ENV=production
FRONTEND_URL=http://localhost:5173
BACKEND_URL=http://localhost:5000
```

Never commit real credentials or API secrets to GitHub.

### 3. Start the application

Open a terminal inside `GamersHub-Docker` and run:

```bash
docker compose up -d --build
```

Docker Compose will build and start both services.

## Access the Application

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend | http://localhost:5000 |

## Useful Docker Commands

Check running containers:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs -f
```

Stop the application:

```bash
docker compose down
```

Rebuild and restart:

```bash
docker compose up -d --build
```

## Notes

- MongoDB Atlas and other external services must be configured separately.
- Environment variables must be supplied before starting the application.
- The frontend and backend are built into separate Docker images.
- Docker Compose manages both containers and their shared network.