# Laviab CI/CD deployment package

This package adds Docker and Jenkins deployment files for the existing application.

## Project layout

- `backend/` — Spring Boot API (Java 21, Maven)
- `frontend/Luviab/` — customer website (React + Vite)
- `admin/` — admin UI (React + Vite)
- `docker-compose.yml` — MySQL, backend, website and admin services
- `Jenkinsfile` — checkout, Docker build, Docker Hub push and deployment

## Required Jenkins setup

Install/enable these Jenkins plugins:
- Pipeline
- Credentials Binding

Create these credentials (IDs must match exactly):
1. `dockerhub-creds` — Username with password; Docker Hub username and access token/password.
2. `laviab-env` — Secret file containing the production environment variables. Start from `.env.production.example`, fill real values securely, and upload it as a Jenkins Secret file.

The Jenkins agent must have:
- Docker Engine installed and running
- Docker Compose v2 (`docker compose`)
- Permission for the Jenkins user to run Docker commands
- Git access to this repository

The pipeline assumes Jenkins runs on the same EC2 host where the Compose stack should run. It builds and pushes versioned images, then updates the stack on that same host.

## First-time setup

1. Copy `.env.production.example` to a secure local file named `.env.production`.
2. Replace placeholders with strong unique secrets. Do not commit `.env.production`.
3. Upload `.env.production` to Jenkins as Secret file credential `laviab-env`.
4. Add Docker Hub credentials as `dockerhub-creds`.
5. Make sure the EC2 security group allows inbound TCP 80 and 8081 only as required. Do not expose MySQL port 3306 publicly.
6. In Jenkins, create a Pipeline job configured to use `Jenkinsfile` from the repository's `main` branch.
7. Run the job manually once. Then configure a GitHub webhook to notify Jenkins on pushes to `main` (or enable a suitable SCM polling trigger).

## Local test (from repository root)

Create `.env.production` from the example, then run:

```bash
docker compose --env-file .env.production config
docker compose --env-file .env.production build
docker compose --env-file .env.production up -d
docker compose --env-file .env.production ps
```

Website: `http://SERVER_PUBLIC_IP/`
Admin UI: `http://SERVER_PUBLIC_IP:8081/`

The frontend containers proxy `/api`, `/ws` and `/uploads` requests to the backend container over the private Compose network. The backend and MySQL ports are not published to the host.

## Database safety

- MySQL data is stored in the named volume `laviab_mysql_data`.
- Uploaded files are stored in the named volume `laviab_uploads`.
- The deployment command does not delete volumes.
- Never run `docker compose down -v` on production.
- Back up the database and uploads before production changes. Flyway migrations may change the database schema when the backend starts.

## Important application security review before production

The supplied source currently contains hard-coded demo administrator credentials in:
- `admin/src/config.js`
- `frontend/Luviab/src/config.js`

These are client-side values and can be read by anyone who downloads the website. Remove the demo login mechanism and use server-side authentication before exposing the admin panel publicly. Also rotate any credentials/secrets that have previously been shared or committed. Do not put real passwords, API keys, JWT secrets or `.env.production` in Git.

The supplied backend has no confirmed health endpoint in the files inspected, so this setup does not assume one. MySQL health is checked before the backend starts; review application logs after deployment.

## Notes

- Maven tests run in the Jenkins "Test backend" stage against a temporary MySQL; a failure stops the deployment.
- Vite builds happen inside the frontend/admin Docker builds.
- Images are tagged with the Jenkins build number and pushed to Docker Hub.
- Keep the Jenkins job and Docker Hub repositories private if the application source/images are private.
