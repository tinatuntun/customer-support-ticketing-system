# Customer Support Ticketing System

A containerized Customer Support Ticketing System built with Flask, MySQL, Docker, Docker Compose, Kubernetes, Minikube, Prometheus, and Grafana.

The system allows users to create support tickets, assign them to agents, close tickets, view notifications, generate reports, and monitor service metrics.

## Architecture

The project is organized as independent microservices:

| Service | Description | Internal Port |
|---|---|---:|
| Frontend | Static dashboard served by Nginx | 80 |
| Ticket Service | Creates, updates, deletes, and lists tickets | 5000 |
| Support Service | Handles ticket assignment, closing, and responses | 5001 |
| Notification Service | Stores and returns ticket event notifications | 5002 |
| Reporting Service | Generates ticket statistics and exposes ticket metrics | 5003 |
| MySQL Database | Stores ticket data | 3306 |
| Prometheus | Scrapes service metrics | 9090 |
| Grafana | Displays monitoring dashboards | 3000 |

Services communicate through HTTP APIs using Docker Compose or Kubernetes service names, such as `ticket-service`, `notification-service`, `reporting-service`, and `db`.

## Technologies Used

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

Note: `k8s/promethues.yaml` is the Prometheus deployment file. The filename has a spelling typo, but Kubernetes still applies it correctly because it reads the YAML content.

## Docker Compose Environments

The project supports three Docker Compose environments:

| Environment | Frontend | Ticket | Support | Notification | Reporting | Database |
|---|---:|---:|---:|---:|---:|---:|
| Development | 8080 | 5000 | 5001 | 5002 | 5003 | 3306 |
| Testing | 8180 | 5100 | 5101 | 5102 | 5103 | 3310 |
| Production | 8280 | 5200 | 5201 | 5202 | 5203 | 3320 |

The base file `docker-compose.yml` contains shared service definitions. The environment-specific files override ports, database names, volumes, and frontend configuration.

## Frontend Configuration

The frontend uses different API configuration files depending on the environment:

| File | Used By | API Ports |
|---|---|---|
| `frontend/config.dev.js` | Docker Compose development | 5000-5003 |
| `frontend/config.test.js` | Docker Compose testing | 5100-5103 |
| `frontend/config.prod.js` | Docker Compose production | 5200-5203 |
| `frontend/config.js` | Kubernetes/Minikube | 5010-5013 |

Docker Compose mounts the correct config file over `/usr/share/nginx/html/config.js`. Kubernetes uses the `config.js` file copied into the frontend image.

## Run With Docker Compose

Development:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up --build
```

Open:

```text
http://localhost:8080
```

Testing:

```bash
docker compose -f docker-compose.yml -f docker-compose.test.yml up --build
```

Open:

```text
http://localhost:8180
```

Production:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up --build
```

Open:

```text
http://localhost:8280
```

Stop an environment:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml down
```

## Run All Compose Environments Together

Use separate Compose project names so containers, networks, and volumes do not conflict:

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

Stop all three:

```bash
docker compose -p ticketing-dev -f docker-compose.yml -f docker-compose.dev.yml down
docker compose -p ticketing-test -f docker-compose.yml -f docker-compose.test.yml down
docker compose -p ticketing-prod -f docker-compose.yml -f docker-compose.prod.yml down
```

## Monitoring With Docker Compose

Prometheus and Grafana are included in the base Compose file.

In the development environment, monitoring is exposed at:

```text
Prometheus: http://localhost:9090
Grafana:    http://localhost:3000
```

Grafana login:

```text
Username: admin
Password: admin
```

Prometheus scrapes:

```text
ticket-service:5000/metrics
support-service:5001/metrics
notification-service:5002/metrics
reporting-service:5003/metrics
```

Useful Prometheus queries:

```promql
up
http_requests_total
sum by (service) (http_requests_total)
sum by (status) (ticket_status_total)
sum by (service, status) (http_requests_total{status=~"4..|5.."})
```

## Kubernetes Deployment With Minikube

Start Minikube:

```bash
minikube start --driver=docker
```

Point Docker to Minikube's Docker environment:

```bash
eval $(minikube docker-env)
```

On Windows PowerShell:

```powershell
& "C:\Program Files\Kubernetes\Minikube\minikube.exe" docker-env --shell powershell | Invoke-Expression
```

Build images using the project name expected by the Kubernetes manifests:

```bash
docker compose -p ticketing-system build
```

This is required because the Kubernetes manifests reference images such as:

```text
ticketing-system-ticket-service:latest
ticketing-system-frontend:latest
```

Deploy:

```bash
kubectl apply -f k8s/
```

Check:

```bash
kubectl get pods
kubectl get services
```

Wait until all pods show `1/1 Running`.

## Kubernetes Port Forwarding

The Kubernetes services use `ClusterIP`, so port forwarding is used to access them locally:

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

## Kubernetes Monitoring

Monitoring in Kubernetes uses ConfigMaps and Deployments:

| File | Purpose |
|---|---|
| `prometheus-config.yaml` | Prometheus scrape configuration |
| `promethues.yaml` | Prometheus Deployment and Service |
| `grafana-config.yaml` | Grafana Prometheus datasource |
| `grafana-dashboard-config.yaml` | Grafana dashboard provider |
| `grafana-dashboard-json.yaml` | Grafana dashboard JSON stored as a ConfigMap |
| `grafana.yaml` | Grafana Deployment and Service |

Grafana dashboard provisioning works by mounting:

- datasource config into `/etc/grafana/provisioning/datasources/`
- dashboard provider config into `/etc/grafana/provisioning/dashboards/`
- dashboard JSON into `/var/lib/grafana/dashboards/`

## API Endpoints

### Ticket Service

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Health check |
| POST | `/create` | Create ticket |
| GET | `/tickets` | List tickets |
| PUT | `/update/<ticket_id>` | Update ticket |
| DELETE | `/delete/<ticket_id>` | Delete ticket |
| GET | `/metrics` | Prometheus metrics |

### Support Service

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Health check |
| GET | `/get-tickets` | Get tickets from Ticket Service |
| POST | `/assign/<ticket_id>` | Assign ticket |
| PUT | `/close/<ticket_id>` | Close ticket |
| POST | `/respond/<ticket_id>` | Add response notification |
| GET | `/metrics` | Prometheus metrics |

### Notification Service

| Method | Endpoint | Description |
|---|---|---|
| POST | `/notify` | Create notification |
| GET | `/notifications` | List notifications |
| GET | `/metrics` | Prometheus metrics |

### Reporting Service

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Health check |
| GET | `/report` | Generate report |
| GET | `/metrics` | Prometheus metrics including ticket status totals |

## Notes

- Ticket data is persisted in MySQL through Docker volumes.
- Notifications are stored in memory by the Notification Service, so they reset when the service restarts.
- `docker compose down -v` deletes database volumes and stored tickets.
- `imagePullPolicy: Never` is used for Minikube local images.
- If pods show `ErrImageNeverPull`, rebuild images inside Minikube with `docker compose -p ticketing-system build`.
- After using `eval $(minikube docker-env)`, return to normal Docker with `eval $(minikube docker-env -u)` before running regular Docker Compose.
