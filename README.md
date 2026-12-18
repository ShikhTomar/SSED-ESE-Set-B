# SSED ESE Set B – Docker, Kubernetes & Monitoring

## 1. Project Overview

This project demonstrates the containerization, deployment, and monitoring of a full-stack Food Ordering Application using Docker, Docker Compose, Kubernetes, Prometheus, and Grafana.

The application consists of:
- **Frontend:** Angular application served using Nginx.
- **Backend:** Spring Boot REST API.
- **Database:** MySQL 8.4.
- **Containerization:** Docker and Docker Compose.
- **Orchestration:** Kubernetes.
- **Monitoring:** Prometheus and Grafana.

The main objective is to deploy the application using containers, manage service communication, maintain persistent database storage, and monitor backend application metrics.

## 2. Technology Stack

| Component | Technology |
|---|---|
| Frontend | Angular, Nginx |
| Backend | Java, Spring Boot |
| Database | MySQL 8.4 |
| Containerization | Docker |
| Orchestration | Docker Compose, Kubernetes |
| Monitoring | Prometheus |
| Visualization | Grafana |
| Version Control | Git, GitHub |

## 3. Project Structure

```text
SSED-ESE-Set-B/
│
├── backend/
│   ├── src/
│   └── Dockerfile
│
├── frontend/
│   ├── src/
│   ├── Dockerfile
│   └── nginx.conf
│
├── k8s/
│   ├── 00-namespace.yaml
│   ├── 01-configmap.yaml
│   ├── 02-secret.yaml
│   ├── 03-database-pvc.yaml
│   ├── 04-database.yaml
│   ├── 05-backend.yaml
│   ├── 06-frontend.yaml
│   └── 07-ingress.yaml
│
├── prometheus/
│   └── prometheus.yml
│
├── .env.example
├── docker-compose.yml
└── README.md
```

## 4. Prerequisites

Install the following tools:

- Docker Desktop
- Docker Compose
- Git
- Kubernetes (Docker Desktop Kubernetes or Minikube, for Kubernetes deployment)
- kubectl
- Web browser

## 5. Environment Configuration

Create a local `.env` file using the example configuration:

```powershell
Copy-Item .env.example .env
```

Configure the following variables in `.env`:

```env
MYSQL_DATABASE=food
MYSQL_USER=food
MYSQL_PASSWORD=your_private_password
MYSQL_ROOT_PASSWORD=your_private_root_password
```

Replace the example passwords with secure private values.

**Important:** Never commit the actual `.env` file or expose database credentials publicly.

## 6. Docker Compose Deployment

### Step 1: Clone the Repository

```bash
git clone https://github.com/ShikhTomar/SSED-ESE-Set-B.git
```

### Step 2: Navigate to the Project

```bash
cd SSED-ESE-Set-B
```

### Step 3: Build and Start Services

```bash
docker compose up -d --build
```

### Step 4: Verify Running Containers

```bash
docker compose ps
```

### Step 5: View Application Logs

```bash
docker compose logs -f
```

To view individual service logs:

```bash
docker compose logs -f backend
docker compose logs -f frontend
docker compose logs -f mysql
```

### Step 6: Stop Services

```bash
docker compose down
```

The MySQL data is stored in a persistent Docker volume.

## 7. Application URLs

After starting the Docker Compose services, access the application using:

| Service | URL |
|---|---|
| Frontend | http://localhost:8081 |
| Backend | http://localhost:8082 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |
| Backend Health | http://localhost:8082/actuator/health |
| Backend Metrics | http://localhost:8082/actuator/prometheus |

These are local development URLs and require the respective containers to be running.

## 8. Prometheus Monitoring

Prometheus collects application metrics from the Spring Boot backend.

The configuration file is:

```text
prometheus/prometheus.yml
```

The backend exposes metrics through:

```text
/actuator/prometheus
```

Prometheus uses the internal Docker service address:

```text
backend:8080
```

To verify monitoring:

1. Open http://localhost:9090
2. Navigate to Status → Target Health.
3. Check the `food-ordering-spring` target.
4. Confirm that its state is UP.
5. Open the Query page.
6. Execute the following query:

```promql
jvm_memory_used_bytes
```

The query displays JVM memory usage metrics from the Spring Boot application.

## 9. Grafana Dashboard

Grafana is used to visualize the metrics collected by Prometheus.

### Configuration Steps

1. Open http://localhost:3000.
2. Log in using the Grafana credentials configured in Docker Compose.
3. Navigate to Connections → Data Sources.
4. Add Prometheus as a data source.
5. Configure the URL as:

```text
http://prometheus:9090
```

6. Click Save & Test.
7. Create a new dashboard.
8. Add a visualization panel.
9. Select Prometheus as the data source.
10. Enter the metric query:

```promql
jvm_memory_used_bytes
```

11. Save the dashboard.

Grafana displays JVM memory usage as a time-series graph.

## 10. Kubernetes Deployment

The project contains Kubernetes manifests in the `k8s/` directory.

These files define:

- Namespace
- ConfigMap
- Secret
- Persistent Volume Claim (PVC)
- MySQL Deployment and Service
- Backend Deployment and Service
- Frontend Deployment and Service
- Ingress configuration

### Deployment Commands

Ensure that Kubernetes is enabled and kubectl is configured.

Apply the manifests in order:

```bash
kubectl apply -f k8s/00-namespace.yaml
kubectl apply -f k8s/01-configmap.yaml
kubectl apply -f k8s/02-secret.yaml
kubectl apply -f k8s/03-database-pvc.yaml
kubectl apply -f k8s/04-database.yaml
kubectl apply -f k8s/05-backend.yaml
kubectl apply -f k8s/06-frontend.yaml
kubectl apply -f k8s/07-ingress.yaml
```

Before applying, replace placeholder credentials in the Secret manifest with private values.

### Kubernetes Verification

```bash
kubectl get namespaces
kubectl get pods -n food-ordering
kubectl get services -n food-ordering
kubectl get pvc -n food-ordering
kubectl get deployments -n food-ordering
```

Note: The Kubernetes manifests are provided for deployment. Run the commands in a configured Kubernetes cluster to verify the deployment.

## 11. Verification and Testing

The following checks were performed during the Docker Compose deployment:

- Frontend and backend Docker images built successfully.
- MySQL container reached Healthy status.
- Spring Boot backend started successfully.
- Frontend container started successfully.
- Prometheus successfully scraped backend metrics.
- Prometheus target health showed UP.
- JVM memory metrics were successfully queried.
- Grafana successfully connected to the Prometheus API.
- Grafana displayed JVM memory metrics in a time-series panel.

## 12. GitHub Submission

**Forked Repository:**

https://github.com/ShikhTomar/SSED-ESE-Set-B

**Pull Request:**

https://github.com/atindeRR/SSED-ESE-Set-B/pull/144

**Pull Request Title:**

SSED ESE Set B - 202401100400174-Shikha Tomar-CSEAI/ML-3C

The pull request targets the instructor's master branch and has been submitted for review.

## 13. Conclusion

This project demonstrates how a full-stack application can be containerized using Docker, managed through Docker Compose, prepared for Kubernetes deployment, and monitored using Prometheus and Grafana.

It provides practical experience with containerization, service networking, persistent storage, health checks, orchestration, application metrics, and monitoring.

---

**Project:** SSED ESE Set B  
**Student:** Aneka Srivastava  
**Branch:** CSE (AI)  
**Academic Session:** 2026–27