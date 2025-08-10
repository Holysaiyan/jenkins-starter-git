# Jenkins Starter Kit

This repo is for your first Jenkins pipelines.

## Contents
- `Jenkinsfile.simple` – a minimal Declarative Pipeline that runs on any agent and archives build artifacts.
- `Jenkinsfile.docker` – optional: runs inside a Python Docker container (requires Docker on the Jenkins agent).
- `app/` – tiny Python app with one unit test to demonstrate CI.
- `.jenkins/` – extras (docker-compose for local Jenkins).

## Quick start
1) Push this repo to GitHub or your Git host.
2) In Jenkins, create a **Pipeline** job and point it at this repo's URL (or start with **Pipeline script** and paste `Jenkinsfile.simple`).
3) Build the job. You should see the stages pass and a test report.

### Webhook (optional)
Add a webhook to your repo pointing to `http://<your-jenkins>/github-webhook/` so Jenkins builds on every push.

## Notes
- `Jenkinsfile.docker` uses `agent { docker { image 'python:3.11-slim' } }`, which needs Docker available to Jenkins.
- If you don't have Docker available on the agent yet, start with `Jenkinsfile.simple`.
