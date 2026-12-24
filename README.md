# Containerized DevOps Portfolio — Salahudheen Ayyob

A responsive personal portfolio built with semantic HTML5 and CSS3, containerized using **Nginx Alpine** and **Docker**, automated with a **Jenkins CI/CD pipeline**, and monitored in real time on **AWS EC2** using **Prometheus**, **Node Exporter**, and **Grafana**.

## Architecture Overview

1. **Application Server (AWS EC2 - Ubuntu):** Runs the Nginx Docker container serving the portfolio on port `80` alongside `node_exporter` on port `9100`.
2. **CI/CD Automation (Jenkins):** Pulls code changes from GitHub, builds a versioned Docker image (`ayoobi123/portfolio`), pushes it to Docker Hub, and redeploys the container automatically.
3. **Monitoring Server (AWS EC2 - Ubuntu):** Scrapes host metrics via Prometheus (`:9090`) and visualizes CPU, memory, disk, and network telemetry in Grafana (`:3000`, Dashboard ID `1860`).

## Project Structure

```text
.
├── index.html      # Portfolio markup and interactive theme/copy scripts
├── style.css       # Responsive dark/light theme styling
├── Dockerfile      # Lightweight nginx:alpine container definition
├── Jenkinsfile     # Declarative CI/CD pipeline for build, push, and deploy
└── README.md       # Project documentation
```

## Quick Start (Local / Manual Docker Run)

```bash
# Build the Docker image
docker build -t ayoobi123/portfolio:latest .

# Run the container on port 80
docker run -d -p 80:80 --restart unless-stopped --name portfolio ayoobi123/portfolio:latest
```

## Jenkins Setup Prerequisites

1. Install **Docker Pipeline** plugin in Jenkins.
2. Add Docker Hub credentials in Jenkins with ID **`dockerhub-creds`**.
3. Grant the `jenkins` user Docker access on the build node:
   ```bash
   sudo usermod -aG docker jenkins && sudo systemctl restart jenkins
   ```
4. Create a **Pipeline** job pointing to this GitHub repository (`Jenkinsfile` from SCM).

---
*Created by **Salahudheen Ayyob** | DevOps Trainee at Zoople Technologies*
