# Kittygram - containerised deployment

Final assignment of the infrastructure sprint: take the Kittygram cat service
(Django backend, React frontend) and make it run in containers with CI/CD.

## What is in the repository

```
backend/            Django REST API for cats and their achievements
frontend/           React single-page app
nginx/              reverse-proxy configuration and Dockerfile
docker-compose.yml  backend, frontend, gateway and database services
tests/              Practicum checks for the compose setup
```

## What the assignment asked for

- Run Kittygram in containers.
- Build and publish the images to Docker Hub.
- Deploy on a server through GitHub Actions on every push to `main`.
- Send a Telegram message when the deploy succeeds.

## Run locally

```bash
cp .env.example .env      # fill in the secrets
docker compose up -d --build
```

The gateway then serves the app on port 80.

## Tests

```bash
pip install -r backend/requirements.txt
pytest
```

The suite validates that the compose file names the expected images, that the
required files exist and that the settings are complete.
