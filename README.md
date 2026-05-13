# Customer Support Ticketing System

A containerized customer support ticketing platform built with Flask microservices, MySQL, Docker Compose, Kubernetes, Prometheus, and Grafana.

The system lets users create support tickets, assign tickets to agents, close tickets, view ticket notifications, and monitor service metrics through a Grafana dashboard.

## Highlights

- Microservice-based application with separate ticket, support, notification, reporting, frontend, and database services
- Dockerized services with independent Dockerfiles and dependency files
- Docker Compose support for development, testing, and production configurations
- Kubernetes manifests for deploying the full stack with Minikube or another Kubernetes cluster
- Prometheus metrics exposed by backend services through `/metrics`
- Grafana dashboard provisioned automatically for monitoring request counts, latency, errors, and ticket status
- Tested on a Linux virtual machine using Docker, Docker Compose, Minikube, and Kubernetes

## Architecture

```text
User Browser
    |
    v
Frontend (Nginx static dashboard)
    |
    |---> Ticket Service -------> MySQL
    |          |
    |          `-----------> Notification Service
    |
    |---> Support Service -----> Ticket Service
    |          |
    |          `-----------> Notification Service
    |
    |---> Reporting Service ---> Ticket Service
    |
    `---> Notification Service

Prometheus scrapes backend /metrics endpoints.
Grafana reads Prometheus and displays monitoring dashboards.
```

## Services

| Service | Description | Internal Port |
|---|---|---:|
| Frontend | Static dashboard served by Nginx | 80 |
| Ticket Service | Creates, updates, deletes, and lists tickets | 5000 |
| Support Service | Assigns tickets, closes tickets, and adds responses | 5001 |
| Notification Service | Receives and returns ticket event notifications | 5002 |
| Reporting Service | Generates ticket statistics and exports ticket metrics | 5003 |
| MySQL | Stores ticket records | 3306 |
| Prometheus | Scrapes service metrics | 9090 |
| Grafana | Displays monitoring dashboards | 3000 |

## Tech Stack

- Python Flask
- MySQL 8
- Nginx
- Docker
- Docker Compose
- Kubernetes
- Minikube
- Prometheus
- Grafana

## Project Structure

```text
ticketing-system/
|-- docker-compose.yml
|-- docker-compose.dev.yml
|-- docker-compose.test.yml
|-- docker-compose.prod.yml
|-- frontend/
|   |-- Dockerfile
|   |-- index.html
|   |-- style.css
|   |-- config.js
|   |-- config.dev.js
|   |-- config.test.js
|   `-- config.prod.js
|-- ticket-service/
|   |-- Dockerfile
|   |-- app.py
|   `-- requirements.txt
|-- support-service/
|   |-- Dockerfile
|   |-- app.py
|   `-- requirements.txt
|-- notification-service/
|   |-- Dockerfile
|   |-- app.py
|   `-- requirements.txt
|-- reporting-service/
|   |-- Dockerfile
|   |-- app.py
|   `-- requirements.txt
|-- monitoring/
|   |-- prometheus.yml
|   `-- grafana/
|       |-- dashboards/
|       `-- provisioning/
`-- k8s/
    |-- db.yaml
    |-- frontend.yml
    |-- ticket-service.yaml
    |-- support-service.yaml
    |-- notification-service.yaml
    |-- reporting-service.yaml
    |-- prometheus-config.yaml
    |-- promethues.yaml
    |-- grafana-config.yaml
    |-- grafana-dashboard-config.yaml
    |-- grafana-dashboard-json.yaml
    `-- grafana.yaml
```

Note: `promethues.yaml` is intentionally listed with its current filename in the repository.

## Docker Compose Environments

The base `docker-compose.yml` defines the shared application stack. Environment-specific files override ports, database names, volumes, and frontend configuration.

| Environment | Frontend | Ticket | Support | Notification | Reporting | Database |
|---|---:|---:|---:|---:|---:|---:|
| Development | 8080 | 5000 | 5001 | 5002 | 5003 | 3306 |
| Testing | 8180 | 5100 | 5101 | 5102 | 5103 | 3310 |
| Production | 8280 | 5200 | 5201 | 5202 | 5203 | 3320 |

Development also exposes:

| Tool | URL |
|---|---|
| Prometheus | `http://localhost:9090` |
| Grafana | `http://localhost:3000` |

Default Grafana credentials:

```text
Username: admin
Password: admin
```

## Run With Docker Compose

Development:

```bash
docker compose -p ticketing-dev -f docker-compose.yml -f docker-compose.dev.yml up --build
```

Open:

```text
http://localhost:8080
```

Testing:

```bash
docker compose -p ticketing-test -f docker-compose.yml -f docker-compose.test.yml up --build
```

Open:

```text
http://localhost:8180
```

Production:

```bash
docker compose -p ticketing-prod -f docker-compose.yml -f docker-compose.prod.yml up --build
```

Open:

```text
http://localhost:8280
```

Stop an environment:

```bash
docker compose -p ticketing-dev -f docker-compose.yml -f docker-compose.dev.yml down
```

Use the matching project name and compose files for `ticketing-test` or `ticketing-prod`.

## Run Multiple Compose Environments At The Same Time

The project supports running development, testing, and production at the same time because each environment uses different host ports and named volumes.

```bash
docker compose -p ticketing-dev -f docker-compose.yml -f docker-compose.dev.yml up --build -d
docker compose -p ticketing-test -f docker-compose.yml -f docker-compose.test.yml up --build -d
docker compose -p ticketing-prod -f docker-compose.yml -f docker-compose.prod.yml up --build -d
```

Access:

```text
Development: http://localhost:8080
Testing:     http://localhost:8180
Production:  http://localhost:8280
```

## Kubernetes Deployment

The `k8s/` folder contains Kubernetes Deployments, Services, ConfigMaps, and monitoring manifests.

For local Minikube usage, build the images inside Minikube's Docker environment:

```bash
minikube start --driver=docker
eval $(minikube docker-env)
docker compose -p ticketing-system build
kubectl apply -f k8s/
kubectl get pods
kubectl get services
```

The custom Kubernetes workloads use local Docker images, so the Compose project name must be:

```text
ticketing-system
```

This produces image names such as:

```text
ticketing-system-frontend
ticketing-system-ticket-service
ticketing-system-support-service
ticketing-system-notification-service
ticketing-system-reporting-service
```

## Access Kubernetes Services Locally

The Kubernetes services are `ClusterIP`, so port forwarding is used to access them from the browser:

```bash
kubectl port-forward service/frontend 8080:80
kubectl port-forward service/support-service 5010:5001
kubectl port-forward service/ticket-service 5011:5000
kubectl port-forward service/notification-service 5012:5002
kubectl port-forward service/reporting-service 5013:5003
kubectl port-forward service/prometheus 9090:9090
kubectl port-forward service/grafana 3000:3000
```

Open:

```text
Frontend:   http://localhost:8080
Prometheus: http://localhost:9090
Grafana:    http://localhost:3000
```

Stop Kubernetes resources:

```bash
kubectl delete -f k8s/
minikube stop
```

## Monitoring

Each Flask backend service exposes Prometheus metrics at `/metrics`.

Prometheus scrapes:

```text
ticket-service:5000/metrics
support-service:5001/metrics
notification-service:5002/metrics
reporting-service:5003/metrics
```

Grafana is provisioned with:

- Prometheus datasource
- Ticketing System Monitoring dashboard
- Panels for request counts, response latency, error responses, and ticket status totals

The reporting service exports ticket-specific metrics such as:

```text
tickets_total
ticket_status_total
```

## Logging

The services write structured logs to standard output. These logs can be viewed with:

```bash
docker compose logs
kubectl logs <pod-name>
```

Centralized log storage with a dedicated tool such as Loki or ELK is not included in this version.

## API Overview

Ticket Service:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/tickets` | List tickets |
| POST | `/create` | Create a ticket |
| PUT | `/update/<ticket_id>` | Update a ticket |
| DELETE | `/delete/<ticket_id>` | Delete a ticket |
| GET | `/metrics` | Prometheus metrics |

Support Service:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/get-tickets` | Get tickets through Ticket Service |
| POST | `/assign/<ticket_id>` | Assign a ticket |
| PUT | `/close/<ticket_id>` | Close a ticket |
| POST | `/respond/<ticket_id>` | Add a response |
| GET | `/metrics` | Prometheus metrics |

Notification Service:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/notify` | Store a notification event |
| GET | `/notifications` | List notifications |
| GET | `/metrics` | Prometheus metrics |

Reporting Service:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/report` | Generate ticket statistics |
| GET | `/metrics` | Prometheus and ticket metrics |

## Environment Configuration

Service URLs and database settings are configured through environment variables.

Examples:

```text
DB_HOST=db
DB_USER=root
DB_PASSWORD=root
DB_NAME=tickets_db
TICKET_SERVICE_URL=http://ticket-service:5000
NOTIFICATION_SERVICE_URL=http://notification-service:5002
```

The frontend uses environment-specific config files:

```text
config.dev.js
config.test.js
config.prod.js
config.js
```

Docker Compose mounts the correct config file for each environment. Kubernetes uses `config.js`, which is configured for local port-forwarded service ports.

## Requirement Coverage

| Requirement | Status |
|---|---|
| Hosted and tested on a Linux VM | Completed |
| Multiple communicating containers | Completed |
| Each service containerized | Completed |
| At least three different Docker images | Completed |
| Docker Compose used for multi-container environments | Completed |
| Development, testing, and production Compose configurations | Completed |
| Kubernetes orchestration | Completed |
| Prometheus and Grafana monitoring | Completed |
| Service logs available through container logs | Completed |
| Centralized log storage | Not included |

## Future Improvements

- Add centralized logging with Loki + Promtail or ELK
- Add authentication for users and support agents
- Persist notifications in the database instead of in memory
- Add CI/CD pipeline for image builds and deployment
- Rename `promethues.yaml` to `prometheus.yaml` for consistency
- Replace Flask development server with a production WSGI server such as Gunicorn

