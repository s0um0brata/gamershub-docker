# GamersHub – Full-Stack PC Game Store

GamersHub is a full-stack PC Game Store built using React, Node.js, Express, and MongoDB.

This repository contains the Docker Compose configuration to build and run the frontend and backend together.

## GitHub Repositories

| Component | Repository                                       |
| --------- | ------------------------------------------------ |
| Frontend  | https://github.com/s0um0brata/gamershub-frontend |
| Backend   | https://github.com/s0um0brata/gamershub-backend  |
| Docker    | https://github.com/s0um0brata/gamershub-docker   |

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

### 1. Create a project directory

```bash
mkdir GamersHub
cd GamersHub
```

### 2. Clone all three repositories

```bash
git clone https://github.com/s0um0brata/gamershub-frontend.git

git clone https://github.com/s0um0brata/gamershub-backend.git

git clone https://github.com/s0um0brata/gamershub-docker.git
```

### 3. Configure backend environment variables

Navigate to the backend directory and create your environment file using the example:

Windows PowerShell:

```powershell
Copy-Item .env.docker.example .env.docker
```

Linux/macOS:

```bash
cp .env.docker.example .env.docker
```

Update `.env.docker` with your own credentials for MongoDB, JWT, Cloudinary, Brevo SMTP, Stripe, and Google authentication.

Configure local URLs:

```env
PORT=5000
NODE_ENV=production
FRONTEND_URL=http://localhost:5173
BACKEND_URL=http://localhost:5000
```

Never commit your actual environment file or credentials.

### 4. Configure frontend environment variables

Navigate to the frontend directory:

Windows PowerShell:

```powershell
cd ../gamershub-frontend
Copy-Item .env.example .env
```

Linux/macOS:

```bash
cd ../gamershub-frontend
cp .env.example .env
```

The `.env` file configures the frontend API endpoint:

```env
VITE_API_BASE_URL=http://localhost:5000/api/v1
```

Return to the Docker repository before starting the application:

```bash
cd ../gamershub-docker
```

### 5. Start GamersHub

Navigate to the Docker repository:

```bash
cd ../gamershub-docker
```

Build and start both services:

```bash
docker compose up -d --build
```

### 6. Access the application

| Service  | URL                   |
| -------- | --------------------- |
| Frontend | http://localhost:5173 |
| Backend  | http://localhost:5000 |

## Docker Commands

Check running containers:

```bash
docker compose ps
```

View logs:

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

## Project Structure

```text
GamersHub/
├── gamershub-frontend/
│   ├── Dockerfile
│   ├── nginx.conf
│   └── src/
│
├── gamershub-backend/
│   ├── Dockerfile
│   ├── .env.docker.example
│   └── src/
│
└── gamershub-docker/
    ├── docker-compose.yml
    ├── README.md
    └── .gitignore
```

## Important Notes

- MongoDB Atlas and external services must be configured separately.
- The backend requires a valid `.env.docker` file.
- Both services are built into separate Docker images.
- Docker Compose manages containers, ports, and networking.
- The three repositories must remain siblings in the same parent directory for the relative build paths to work.
