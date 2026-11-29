# CareBridge Hospital Management System

A Flask and PostgreSQL hospital-management demo prepared for the ENSP461 DevOps & Automation Lab capstone.

## Local run

1. Copy `.env.example` to `.env` and replace all example secrets with local values.
2. Start Docker Desktop.
3. Run `docker compose up --build -d`.
4. Seed demo users with `docker compose exec app flask --app wsgi seed-demo`.
5. Open http://localhost:5000.

Use synthetic patient records only. This is an academic demonstration, not a production clinical system.

## DevOps scope

The project includes starter materials for Docker Compose, Jenkins, Kubernetes, Ansible, Terraform, Prometheus/Grafana, centralized logging, security scanning, Argo Rollouts, and Argo CD. Cloud infrastructure and CI/CD integrations require environment-specific configuration and execution before they can be considered verified.

See `docs/` and the project folders for instructions and evidence checklist.