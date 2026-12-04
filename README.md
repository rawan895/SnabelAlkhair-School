# Snabel Alkhair School

## Project Description

Snabel Alkhair School is a school website that provides information about the school, its services, sections, team, and contact details.

The application also provides user registration and login functionality through a backend API.

## Technologies Used

| Technology | Purpose |
|---|---|
| React | Frontend user interface |
| Vite | Frontend development and build tool |
| NestJS | Backend API framework |
| Node.js | JavaScript runtime |
| Nginx | Frontend web server |
| Docker | Application containerization |
| Docker Compose | Running frontend and backend services |

## Project Structure

- `backend/`: NestJS backend application
- `frontend/`: React frontend application
- `docs/`: Project notes and screenshots
- `docker-compose.yml`: Docker Compose configuration
- `Dockerfile`: Root Docker configuration
- `.dockerignore`: Files excluded from Docker build context
- `.gitignore`: Files excluded from Git
- `README.md`: Project documentation

## Prerequisites

- Git
- Docker
- Docker Compose

Make sure Docker is installed and running.

## Run the Project with Docker

Build and start both services:

```bash
docker compose up --build -d
```

## Application URLs (Local Development)

- Website: http://localhost:8000
- Registration: http://localhost:8000/register
- Login: http://localhost:8000/login
- Backend API: http://localhost:3000

## Check Running Containers

```bash
docker compose ps
```

## View Logs

```bash
docker compose logs
```

## Stop the Project

```bash
docker compose down
```

## Configuration

| Service | Internal Port | Host Port |
|---|---:|---:|
| Frontend (Nginx) | 80 | 8000 |
| Backend (NestJS) | 3000 | 3000 |

## Testing

1. Start Docker.
2. Run `docker compose up --build -d`.
3. Open http://localhost:8000.
4. Register a test account.
5. Log in using the same account.
6. Check both containers using `docker compose ps`.

## Backend API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | / | Check backend status |
| POST | /auth/register | Register a new user |
| POST | /auth/login | Log in an existing user |

## Deployment on GitHub Codespaces

The project was deployed and tested using GitHub Codespaces as a cloud-based Linux environment, with the instructor's approval.

### 1. Verify Git and Docker

```bash
git --version
docker --version
docker compose version
```

### 2. Install Git and Docker (if needed)

On an Ubuntu VPS, install Git using:

```bash
sudo apt update
sudo apt install git -y
```

Install Docker by following the official instructions:

https://docs.docker.com/engine/install/ubuntu/

Verify the installations after setup.

### 3. Clone the GitHub Repository

```bash
git clone https://github.com/rawan895/SnabelAlkhair-School.git
cd SnabelAlkhair-School
```

### 4. Build and Run Docker Containers

```bash
docker compose up --build -d
```

### 5. Verify Deployment

```bash
docker compose ps
docker compose logs
```

Make sure both frontend and backend containers are running and healthy.

### 6. Access the Application

Open the forwarded frontend port (8000) in the browser to access the deployed website.

## Production URL

**Deployment Environment:** GitHub Codespaces

**Frontend URL:**

https://humble-goggles-v67p64rrp57qfjx4-8000.app.github.dev/

**Frontend Port:** 8000

**Backend Port:** 3000

## Current Limitations

- User accounts are stored in backend memory.
- Accounts are cleared when the backend restarts.
- The application does not currently use a persistent database.
- Passwords are hashed using Node.js scrypt.

## GitHub Repository

https://github.com/rawan895/SnabelAlkhair-School

## Documentation

Additional project notes and deployment screenshots are available in the `docs/` directory.

