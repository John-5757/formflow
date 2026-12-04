# FormFlow

# FormFlow | Cloud & DevOps Capstone

TechCrush — compulsory Dockerized 3-Tier App with Full CI/CD

FormFlow is a message submission application that accepts a name, email and message, stores submissions in PostgreSQL and displays recent messages. The client needs frequent releases, identifiable production versions and fast recovery without paying for a second staging environment.

## Architecture

![FormFlow architecture](docs/architecture.png)

The frontend uses Nginx on public HTTP port 80; the backend runs under Gunicorn on internal port 5000; PostgreSQL 16 Alpine uses internal port 5432. Docker Compose coordinates the services on one Ubuntu EC2 instance. Only the frontend application port is published. GitHub Actions builds, tests, publishes and deploys SHA-tagged images through SSH.

## Repository and stack

- Repository: https://github.com/John-5757/formflow
- Docker Hub: `johndammy/formflow-frontend` and `johndammy/formflow-backend`
- Tools: Git, GitHub Actions, Docker, Docker Compose, Nginx, Gunicorn, PostgreSQL, AWS EC2, SSH.

```text
formflow/
├── .github/workflows/       # CI/CD and rollback
├── backend/                 # API and backend Dockerfile
├── frontend/                # HTML, Nginx configuration, Dockerfile
├── deploy/                  # Deployment automation
├── infra/                   # Infrastructure configuration
├── docs/                    # Design, operations, evidence
├── docker-compose.yml
├── docker-compose.prod.yml
├── .env.example
└── README.md
```

## Quick start

Install Git, Docker and Docker Compose v2. From a terminal:

```bash
git clone https://github.com/John-5757/formflow.git
cd formflow
cp .env.example .env
```

On PowerShell use `Copy-Item .env.example .env` instead of `cp`. Set the required values using the existing template; never commit `.env`. Then run:

```bash
docker compose up -d --build
docker compose ps
curl http://localhost/api/health
curl http://localhost/api/version
```

Open http://localhost in a browser. Expected local health evidence: database `up`, status `ok`, version `local-dev`. Submit synthetic test data only. These setup commands should be checked against a fresh clone before submission.

## Production and release verification

Use the current EC2 public IPv4 address, not a saved address from a previous stop/start cycle. Open `http://75.101.254.166` without an explicit application port. Check `/api/health` and `/api/version` and compare the frontend and backend version labels with the successful workflow tag.

Application images use `sha-<7-character-commit>` rather than a bare `latest` tag. The most recent captured production version is `sha-51ccb30` (3 December 2026); this is historical evidence, not a claim about the live server today.

## Supporting documentation

- [Design worksheet — final implementation reference](docs/design-worksheet-final.md)
- [Deployment and rollback runbook](docs/deployment-runbook.md)
- [Incident report](docs/incident-report.md)
- [Evidence index and final checks](docs/evidence-index.md)

## Limitations

Single VM, no independent staging environment, HTTP without TLS, dynamic public IPv4 and no demonstrated database restore test. SHA tags identify source revisions but registry tags can still be overwritten unless immutability is enforced. A rollback of application images is not a database rollback. Do not use real personal data in the public demo.

## Contributors

ChapGPT and Google Search
