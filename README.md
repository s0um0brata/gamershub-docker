# GamersHub – Full-Stack PC Game Store

GamersHub is a full-stack PC Game Store built using React, Node.js, Express, and MongoDB.

This repository contains the Docker Compose configuration to run the frontend and backend using pre-built Docker images published on Docker Hub.

## Docker Hub Images

| Component | Docker Image |
|---|---|
| Frontend | `chandadeep/gamershub-frontend:latest` |
| Backend | `chandadeep/gamershub-backend:latest` |

## GitHub Repositories

| Component | Repository |
|---|---|
| Frontend | https://github.com/s0um0brata/gamershub-frontend |
| Backend | https://github.com/s0um0brata/gamershub-backend |
| Docker | https://github.com/s0um0brata/gamershub-docker |

## Tech Stack

- Frontend: React.js, Vite, Redux Toolkit
- Backend: Node.js, Express.js
- Database: MongoDB Atlas
- Image Storage: Cloudinary
- Authentication: JWT and Google OAuth
- Payments: Stripe
- Frontend Server: Nginx
- Containerization: Docker and Docker Compose

## Prerequisites

Install:

- Git
- Docker Desktop

Docker Compose is included with Docker Desktop.

## Installation

### 1. Clone the Docker repository

```bash
git clone https://github.com/s0um0brata/gamershub-docker.git
cd gamershub-docker
```

### 2. Configure backend environment variables

Create the backend environment file from the provided example:

Windows PowerShell:

```powershell
Copy-Item .env.docker.example .env.docker
```

Linux/macOS:

```bash
cp .env.docker.example .env.docker
```

Update `.env.docker` with your own credentials for:

- MongoDB Atlas
- JWT authentication
- Cloudinary
- Brevo SMTP
- Stripe
- Google OAuth

Configure the local application URLs:

```env
PORT=5000
NODE_ENV=production
FRONTEND_URL=http://localhost:5173
BACKEND_URL=http://localhost:5000
```

Never commit your actual environment file or credentials.

### 3. Start GamersHub

Run:

```bash
docker compose up -d
```

Docker Compose automatically pulls the published frontend and backend images from Docker Hub and starts both services.

No local Node.js or npm installation is required.

### 4. Access the application

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend | http://localhost:5000 |

## Docker Commands

Check running containers:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs -f
```

View backend logs:

```bash
docker compose logs -f backend
```

View frontend logs:

```bash
docker compose logs -f frontend
```

Stop the application:

```bash
docker compose down
```

Restart the application:

```bash
docker compose restart
```

Pull the latest published images and recreate containers:

```bash
docker compose pull
docker compose up -d
```

## Project Structure

```text
gamershub-docker/
├── docker-compose.yml
├── .env.docker.example
├── README.md
└── .gitignore
```

## Important Notes

- MongoDB Atlas and other external services must be configured separately.
- A valid `.env.docker` file is required for the backend.
- The frontend and backend run as separate Docker containers.
- Docker Compose manages containers, networking, and port mappings.
- The frontend is available on port `5173`.
- The backend is available on port `5000`.
- Docker images are pulled directly from Docker Hub.
- The frontend and backend source repositories are not required to run the published images.
- For application source code and development, visit the respective frontend and backend GitHub repositories.