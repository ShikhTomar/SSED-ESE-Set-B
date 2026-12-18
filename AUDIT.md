# ESE Set B Project Audit

Audit basis: the question paper included in the existing `README.md` (read only) and the repository state on `feature/docker-kubernetes-monitoring`. The README is the only copy of the paper found in the repository. `AUDIT.md` and the other requested documentation are added separately; `README.md` remains untouched.

## Completed

- [x] Existing Angular application, Spring Boot API, MySQL configuration, Docker Compose file, Kubernetes manifests, and Prometheus config inspected.
- [x] Existing branch is `feature/docker-kubernetes-monitoring`.
- [x] Namespace manifest declares `food-ordering`.
- [x] MySQL Deployment and ClusterIP Service, PVC, backend Deployment and ClusterIP Service manifests exist; the frontend Deployment and NodePort Service have been added. `08-prometheus.yaml` provides in-cluster Prometheus scraping.
- [x] Frontend and backend Dockerfiles exist and use multi-stage builds.
- [x] Backend includes Spring Boot Actuator and Micrometer Prometheus registry dependencies; `/actuator/prometheus` is exposed by application properties.
- [x] Application source provides `/api/menu`, `/api/orders`, and `/health` endpoints.
- [x] Docker Compose defines MySQL, backend, frontend, Prometheus, and Grafana services.
- [x] All Kubernetes manifests pass strict `kubeconform` schema validation (14 resources across 9 files); Prometheus/Grafana YAML parses, and dashboard JSON parses with four panels.
- [x] Secret manifest has no embedded credential values; the deployment guide creates it from the ignored `.env` file.
- [x] ConfigMap now defines database host/name/port and application port, and database/backend workloads consume it.
- [x] Backend probes target the actual `/health` endpoint. Frontend and backend CPU/memory requests and limits are configured.
- [x] Kubernetes Prometheus scrape config now targets the backend Service DNS in `food-ordering`; a separate Compose target file supports local Compose DNS.
- [x] Grafana dashboard JSON, datasource/dashboard provisioning, alert rule provisioning, `DEPLOYMENT_GUIDE.md`, and `PROMQL.md` have been added.
- [x] Frontend and backend Dockerfiles built successfully in separate Docker builds, producing local tags `food-frontend:1.0.0` and `food-backend:1.0.0`.
- [x] Published and pulled `docker.io/shikhzztom/food-backend:1.0.0` and `docker.io/shikhzztom/food-frontend:1.0.0`; pull digests matched their push results.
- [x] Kubernetes backend and frontend manifests use the verified Docker Hub image references.
- [x] Strict Kubernetes schema validation passed again after the registry image update: 14 resources valid in 9 files.
- [x] `docker compose config --quiet` passed.
- [x] Local Compose stack was started; frontend menu returned 3 items and demo order returned `Demo order received` with an order ID. It was later stopped using `docker compose down` without `-v`; named volumes remain.
- [x] Compose Prometheus target reported `up`; `/actuator/prometheus` returned HTTP 200; request-rate and p95 queries returned data after enabling HTTP histogram buckets.
- [x] Grafana health API returned `ok`; after restart, Grafana logs confirm alerting and dashboard provisioning finished without provisioning errors.

## Incomplete

- [ ] Runtime behavior of Kubernetes manifests, ConfigMap/Secret wiring, health probes, and services still needs cluster verification.
- [ ] The 5xx query is syntactically successful but has no series because no server errors were generated during the smoke check.
- [ ] Grafana authenticated API verification returned HTTP 401; provisioning log confirms dashboard and alert files loaded, but live alert state and dashboard panel data were not retrieved.
- [ ] Kubernetes application, workload status, PVC binding, menu/order flow, Prometheus target in Kubernetes, and Ingress/NodePort reachability are pending.

## Missing

- [ ] Evidence screenshots or captured outputs for a successful deployment, Prometheus target, dashboard data, and alert evaluation.
- [ ] Pull Request URL and submission details (these require the repository owner's identity and an actual PR).

## Verification required

- [x] The pre-existing Secret edit contained literal credential values. Those values were removed from the tracked manifest; a local Secret creation flow uses the ignored `.env` instead.
- [x] Docker image build and Compose config validation succeeded after using Docker outside the sandbox.
- [ ] Kubernetes API availability, cluster type, storage provisioner, ingress controller availability, and resulting Pod/Service/PVC states. `kubectl config current-context` reports no context; Minikube is installed but has no profile/cluster.
- [x] Compose `/health` returned `ok`, its readiness healthcheck passed, `/actuator/prometheus` returned HTTP 200, and the frontend menu/order smoke check succeeded.
- [ ] Kubernetes liveness/readiness probes, service paths, and Kubernetes frontend menu/order flow remain unverified until a cluster is available.
- [x] Compose Prometheus target `UP`; request-rate and p95 query results observed. Grafana dashboard and alert provisioning completed in logs.
- [ ] Kubernetes Prometheus target status and Grafana alert rule evaluation under real or controlled traffic.
- [x] Docker Hub images were pushed and verified by pulling both exact tags: `docker.io/shikhzztom/food-backend:1.0.0` and `docker.io/shikhzztom/food-frontend:1.0.0`.
- [ ] Screenshots/evidence, fork ownership, PR creation, and final Moodle submission.

## Scope and safety notes

The repository contains no separate question-paper file; the paper in `README.md` was used as the requirements source. The user's pre-existing `k8s/02-secret.yaml` edit was reviewed; its credential values were removed from the tracked manifest to honor the no-credentials rule. The local Secret creation flow uses the ignored `.env` file. No README change, Git commit/push, volume deletion, or Kubernetes deployment claim has been made. Docker image publication was explicitly requested and verified by pull.
