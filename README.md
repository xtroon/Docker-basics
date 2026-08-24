# Docker Test

A small Express application with Docker configuration for local PostgreSQL and Redis services.

## Requirements

- [Docker](https://docs.docker.com/get-docker/)
- Docker Compose (included with Docker Desktop)
- Node.js 20 or later, if running the Express app outside Docker

## Run the supporting services

Start PostgreSQL and Redis with:

```bash
docker compose up -d
```

The services are available at:

| Service | Address | Credentials / database |
| --- | --- | --- |
| PostgreSQL | `localhost:5432` | User: `myuser`, password: `mypassword`, database: `mydatabase` |
| Redis | `localhost:6379` | No password configured |

Stop the services with:

```bash
docker compose down
```

## Run the Express app locally

Install dependencies and start the server:

```bash
npm install
node main.js
```

The app listens on `http://localhost:3000`.

### Health check

```bash
curl http://localhost:3000/
```

Expected response:

```json
{"msg":"Hello World!"}
```

## Build and run the app with Docker

```bash
docker build -t docker-test-app .
docker run --rm -p 3000:3000 docker-test-app
```

The application container is intentionally separate from the PostgreSQL and Redis Compose services.