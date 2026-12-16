# MongoMingle

A containerized Node.js, Express, and MongoDB CRUD web application using EJS server-side templates, packaged with Docker, Docker Compose, and GitHub Actions CI/CD.

## Project Overview

MongoMingle provides a clean user-management interface for creating, viewing, editing, and deleting user profiles (name, email, and avatar image URL) persisted in MongoDB. It demonstrates full-stack server-side rendering with Express 5 and Mongoose 9 alongside containerization and health-checked multi-service orchestration.

## Screenshots

### Create User Page (`/`)
![Create User Page](docs/screenshots/home-create-user.png)

### Users Directory (`/read`)
![Users Directory](docs/screenshots/users-list.png)

## Features

- **Create Users**: Submit user details (`name`, `email`, `image`) via `POST /create`.
- **Read Users**: List all stored user profiles on `/read`.
- **Update Users**: Edit existing user records via `/edit/:id` and `POST /update/:id`.
- **Delete Users**: Remove user records via `/delete/:id`.
- **Containerized Deployment**: Non-root `node:20-slim` Dockerfile and Docker Compose setup with MongoDB health checks.
- **CI/CD**: Automated workflow configured in `.github/workflows/main.yml`.

## Technology Stack

- **Backend**: Node.js 20, Express 5 (`express`)
- **Database**: MongoDB, Mongoose (`mongoose`)
- **Templating**: EJS (`ejs`)
- **Containerization**: Docker, Docker Compose

## Architecture

```mermaid
flowchart LR
    Client["Browser / HTTP Client"] -->|"Port 3000"| App["Express + EJS App (node:20-slim)"]
    App -->|"Mongoose (MONGO_URI)"| DB[("MongoDB (mongo:latest)")]
    DB -->|"Persistent Volume"| Vol["mongo-data"]
```

## Project Structure

```text
mongoMingle/
├── .github/
│   └── workflows/
│       └── main.yml
├── models/
│   └── user.js
├── public/
├── views/
├── .dockerignore
├── .gitignore
├── app.js
├── docker-compose.yaml
├── Dockerfile
├── package.json
└── README.md
```

## Prerequisites

- Node.js 20+ and npm (for local execution)
- Docker & Docker Compose (for containerized execution)
- MongoDB instance (if running without Docker Compose)

## Running Locally

1. Install dependencies:
   ```bash
   npm install
   ```
2. Ensure MongoDB is running locally, then start the server:
   ```bash
   node app.js
   ```
3. Open `http://localhost:3000` in your browser.

## Docker & Docker Compose

Start both the application and MongoDB with health checks:

```bash
docker compose up -d
```

Build the image locally:

```bash
docker build -t mongo-mingle:local .
```

## Routes

| Method | Path | Description |
|---|---|---|
| `GET` | `/` | Render home / create user form |
| `GET` | `/read` | List all users |
| `POST` | `/create` | Create a new user and redirect to `/read` |
| `GET` | `/edit/:id` | Render edit form for a user |
| `POST` | `/update/:id` | Update user fields |
| `GET` | `/delete/:id` | Delete a user by ID |

## License

ISC

