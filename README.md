# SwiftBite — Cloud-Native Microservices Food Delivery Platform

> Design and Implementation of SwiftBite: A Cloud-Native Microservices-Based Food Delivery Platform Using DevOps and AWS

SwiftBite is a full food-delivery platform (like a mini Uber Eats) built as **14 microservices** on **AWS EKS**, deployed with **Helm + Terraform + GitHub Actions**.

> **STATUS — PROVEN 2026-12-16:** CD pipeline proven end-to-end on `production` (GitHub Actions run 49823063299, 4m12s). 20 SwiftBite pods `Running`, frontend 200, cart ₦9,200. Full observability + logging + alerting + backup proven below. Infra destroyed after demo to stop billing.

---

## Architecture

```mermaid
flowchart TB
    User([Customer Browser]) --> CF[Frontend - React]
    CF --> GW[API Gateway]
    GW --> Auth[Auth Service]
    GW --> UserSvc[User Service]
    GW --> Rest[Restaurant Service]
    GW --> Menu[Menu Service]
    GW --> Search[Search Service]
    GW --> Cart[Cart Service]
    GW --> Order[Order Service]
    GW --> Pay[Payment Service]
    GW --> Review[Review Service]
    GW --> Notif[Notification Service]
    GW --> Deliv[Delivery Service]
    GW --> Analy[Analytics Service]
    Order --> PG[(Postgres - EBS gp3)]
    Auth --> PG
    UserSvc --> PG
    Rest --> PG
    Menu --> PG
    Order --> RMQ[(RabbitMQ)]
    Deliv --> RMQ
    Notif --> RMQ
    GW --> Redis[(Redis Cache)]
    subgraph EKS[AWS EKS - eu-north-1 - swiftbite-eks]
        CF; GW; Auth; UserSvc; Rest; Menu; Search; Cart; Order; Pay; Review; Notif; Deliv; Analy
    end
    subgraph AWS[AWS]
        EKS
        ECR[ECR - 14 repos]
        VPC[VPC + Private Nodes + NAT]
        IAM[IAM OIDC - IRSA]
    end
    GH[GitHub Actions - CI/CD] --> ECR
    GH --> EKS
```

### Request flow

1. Customer opens Frontend (React).
2. Frontend calls API Gateway.
3. Gateway routes to the right microservice.
4. Order Service writes to Postgres, publishes event to RabbitMQ.
5. Delivery + Notification consume the event.
6. Redis caches hot reads (menus, search).

---

## Tech Stack

| Layer | Choice |
|---|---|
| Cloud | AWS eu-north-1 |
| Kubernetes | EKS, private nodes, single managed node for demo (cost control) |
| IaC | Terraform (terraform-aws-modules) in swiftbite-infra repo |
| Packaging | Helm (swiftbite + data charts) |
| CI/CD | GitHub Actions - CI DevSecOps + CD Deploy |
| Images | Docker + ECR |
| Data | Postgres (EBS gp3 via EBS CSI), Redis, RabbitMQ |
| Security | OIDC / IRSA, least-privilege IAM, Gitleaks, Trivy |
| Observability | Prometheus + Grafana + Loki/Promtail + Grafana Alerting + Velero, HPA |
| Namespace | swiftbitens |

---

## Services (14)

| Service | Job |
|---|---|
| frontend | React UI - Restaurants, Vendors, Riders, Orders |
| api-gateway | Single entry, routing, auth check |
| auth-service | Login, JWT, roles |
| user-service | Customers, vendors, riders profiles |
| restaurant-service | Restaurants + vendors |
| menu-service | Menus, items, prices |
| search-service | Search + filters |
| cart-service | Cart |
| order-service | Orders, order lifecycle |
| payment-service | Payment (mock / gateway-ready) |
| review-service | Ratings + reviews |
| notification-service | Email / push events |
| delivery-service | Riders, assignment, tracking |
| analytics-service | Orders, revenue, dashboards |

Plus data plane: **Postgres + Redis + RabbitMQ** (Helm `data` chart).

---

## Repo Layout

```
.
├── .github/workflows/
│   ├── ci.yml            # CI: Gitleaks + Trivy
│   └── cd.yml            # CD: build + push ECR + Helm deploy + verify
├── docs/screenshots/     # Proof gallery (15 screenshots, 16 Dec 2026)
├── helm/
│   ├── swiftbite/        # 14 services chart
│   └── data/             # Postgres + Redis + RabbitMQ chart
├── k8s/
│   ├── gp3-storageclass.yaml
│   ├── hpa.yaml
│   ├── observability/    # Prometheus/Grafana, Loki/Promtail
│   └── security/         # NetworkPolicy, RBAC
├── scripts/              # Local/manual helpers (Minikube + ECR)
│   ├── 1-build-and-push-ecr.sh
│   ├── 2-setup-minikube-ecr-auth.sh
│   ├── 3-deploy-with-ecr.sh
│   └── 4-destroy-script.sh
├── swiftbite/            # 14 microservices source + docker-compose.yml
├── versions.env          # Image tags — single source of truth
└── README.md
```

Infra (Terraform VPC/EKS/IRSA) lives in separate repo: `promise1991/swiftbite-infra`

---

## CI / CD — No Manual Deploys

### CI (`ci.yml`) — on every PR
- Gitleaks (secrets scan)
- Trivy (Docker/IaC scan)
- Checks must pass + 1 approval to merge

### CD (`cd.yml`) — on push to `staging` / `production` — PROVEN 2026-12-16
1. Configure AWS via OIDC (no static keys)
2. Build 14 Docker images, push to ECR (`<AWS_ACCOUNT_ID>.dkr.ecr.eu-north-1.amazonaws.com`)
3. Ensure EBS CSI addon + IRSA
4. Apply `gp3` StorageClass
5. Create / update `ecr-secret` (ECR pull secret)
6. `helm upgrade --install data` (Postgres + Redis + RabbitMQ)
7. `helm upgrade --install swiftbite` (14 services)
8. Apply security + HPA
9. `kubectl rollout status` + `kubectl get pods` verify

**Branches:** `main` (stable) <- `staging` (test / demo) <- `feature/*` (work) — and `production` (live).
- `staging` = where we test the pipeline first. Push here, watch CD, verify app live.
- `production` = where app go LIVE for real users.
- Flow: `feature/*` -> PR -> `staging` (test pipeline) -> PR `staging` -> `production` (go live). PR flow: `promise1991` opens PR, `dev-opah` approves, `promise1991` merges.

---

## Architecture Decision Records (ADRs)

### ADR 1 — Why EKS, not EC2 / ECS?
- Need real Kubernetes for interviews + prod pattern.
- EKS gives managed control plane, IRSA, EBS CSI, HPA.
- Trade-off: costs more, so we destroy infra when not demoing.

### ADR 2 — Why Helm, not raw kubectl YAML?
- 14 services x env = too many YAMLs.
- Helm values let us change image tag / registry in one place (`values.yaml`).
- `helm upgrade --install` is idempotent — safe to re-run in pipeline.

### ADR 3 — Why Terraform + terraform-aws-modules?
- VPC + EKS + IAM in code, reproducible, in separate `swiftbite-infra` repo.
- Community modules give tested defaults for VPC, EKS, IRSA and Karpenter IAM.

### ADR 4 — CNI fix: Amazon VPC CNI + Worker policies
- **Problem:** Nodes stayed `NotReady`, pods stuck `Pending` — CNI could not assign IPs.
- **Fix:** Permanent fix in Terraform (`swiftbite-infra` repo): attach `AmazonEKS_CNI_Policy` + `AmazonEKSWorkerNodePolicy` + `AmazonEC2ContainerRegistryReadOnly` to node role, plus creator admin.
- **Lesson:** Do not patch CNI by hand — fix it in Terraform so rebuild works.

### ADR 5 — EBS CSI + gp3 StorageClass
- **Problem:** Postgres PVC stayed `Pending` — no provisioner.
- **Fix:** EBS CSI addon with IRSA role `AmazonEKS_EBS_CSI_DriverRole-swiftbite`, service account annotated. Created `k8s/gp3-storageclass.yaml` with `provisioner: ebs.csi.aws.com`, `type: gp3`, set as default.
- **Result:** PVC `Bound`, Postgres `Running`.

### ADR 6 — OIDC / IRSA, no static keys
- GitHub Actions assumes IAM role via OIDC (`token.actions.githubusercontent.com`).
- EBS CSI uses IRSA. No long-lived AWS keys in repo or CI.
- Least-privilege: deploy role scoped to EKS + ECR + needed actions, not `AdministratorAccess`.

### ADR 7 — Demo CIDR `0.0.0.0/0` (demo-only)
- Power / light outages change public IP, so fixed CIDR kept locking us out (`i/o timeout`).
- For demo, `public_access_cidrs = ["0.0.0.0/0"]` keeps cluster reachable.
- **Production rule:** Lock to office / VPN CIDR, keep nodes private + NAT, never leave `0.0.0.0/0` in prod.

### ADR 8 — Cost control
- Region locked to `eu-north-1` (cheapest + single region).
- Destroy Terraform + delete ECR images after demo to stop billing.
- ECR lifecycle: keep only `latest` + last tag.

---

## Run It

### 1. Infra (once, separate repo)
```bash
# Clone promise1991/swiftbite-infra, then:
terraform init
terraform apply
aws eks update-kubeconfig --name swiftbite-eks --region eu-north-1
```

### 2. Deploy via pipeline (preferred) — TEST ON STAGING FIRST
```bash
git checkout staging
git push origin staging
# GitHub Actions -> CD runs -> verify in Actions logs
# Watch video proof: pipeline -> EKS -> app live
# Only after staging proof: open PR staging -> production, get approval, merge to go live
```

### 3. Deploy locally (if you must)
```bash
bash scripts/1-build-and-push-ecr.sh
bash scripts/3-deploy-with-ecr.sh
kubectl get pods -n swiftbitens
kubectl port-forward svc/frontend -n swiftbitens 8080:80
# open http://localhost:8080
```

### 4. Teardown (stop billing)
```bash
helm uninstall swiftbite -n swiftbitens
helm uninstall data -n swiftbitens
# In swiftbite-infra repo: terraform destroy
# delete ECR repos in AWS Console / CLI
```

---

## Proof / Screenshots

### Manual deploy — DONE (before teardown)
- [x] Frontend `Hungry? We're on it.` via port-forward
- [x] `kubectl get pods -n swiftbitens` — 17/17 Running
- [x] `kubectl get pvc -n swiftbitens` — Postgres Bound (gp3)
- [x] PR #7 — approved + merged to staging

### Pipeline deploy — PROVEN 2026-12-16
- [x] Push to `production` triggers CD
- [x] GitHub Actions CD — green run 49823063299 in 4m12s (build + push ECR + Helm + verify)
- [x] App live on EKS from pipeline (no manual kubectl)
- [x] Full video: pipeline -> EKS -> app live

## Proof / Performance — Verified 2026-12-16 (EKS swiftbite-eks, eu-north-1, account <AWS_ACCOUNT_ID>)

| Area | Result |
|---|---|
| CD pipeline | GitHub Actions `CD - Deploy to EKS` run 49823063299, `production`, 4m12s, success |
| App pods | 20 SwiftBite pods `Running` in `swiftbitens` |
| Frontend | HTTP 200 via port-forward `http://localhost:30080`, cart total ₦9,200 |
| Postgres | Pod `postgres-0`, PVC `data-postgres-0` 1Gi gp3 RWO `Bound`, DB `orderdb`, orders 1001 (₦9,200.00 ACCEPTED) + 1002 (₦20,600.00 PLACED) |
| Autoscaling / pressure | HPA + metrics-server, load test scaled pods 2 → 3, Grafana showed cluster CPU spike, scale-down verified |
| Monitoring | Prometheus + Grafana (port-forward 3000 / 9090), `kubectl top` working |
| Logging | Loki + Promtail, Grafana Explore `{namespace="swiftbitens"}` returned 1000 lines, 1.22 MB, `GET /ready 200 OK`, `GET /healthz 200` |
| Alerting | Grafana alert `SwiftBite-High-CPU` — `Normal`, query `sum(rate(container_cpu_usage_seconds_total{namespace="swiftbitens"}[5m]))`, threshold `Is above 80`, eval every 1m, pending 2m, contact point `swiftbite` (Email) |
| Backup | Velero v1.14.1, bucket `swiftbite-velero-backups-<AWS_ACCOUNT_ID>`, backup `swiftbite-first-backup` — `Completed`, Errors 0, Warnings 0, Expires 29d, objects in S3 `backups/swiftbite-first-backup/` |
| Infra | Terraform Apply production in `swiftbite-infra` PR #7 merged, single-node limit hit (`Too many pods`) — freed Velero node-agent DaemonSet + paused Prometheus Alertmanager StatefulSet to schedule Velero |
| Cost control | Port-forwards closed + Terraform destroy after video, ECR images cleaned |

> Note: Single-node cluster hit the pod limit at 37 pods. Velero scheduling needed freeing 2 slots. For production, use 2+ nodes or a larger instance type.

### Proof Gallery — 16 Dec 2026

**CD pipeline success**
![CD pipeline success](docs/screenshots/01-cd-pipeline-success.png)

**Frontend live on EKS**
![Frontend live](docs/screenshots/02-frontend-live.png)

**Pods running in swiftbitens**
![Pods running](docs/screenshots/03-pods-running.png)

**HPA scaled 2 to 3 pods under load**
![HPA scaled](docs/screenshots/04-hpa-scaled.png)

<details>
<summary><b>Click to see full proof gallery (11 more screenshots)</b></summary>

**Prometheus + Grafana monitoring**
![Prometheus Grafana](docs/screenshots/05-prometheus-grafana.png)

**Loki logs in Grafana**
![Loki logs](docs/screenshots/06-loki-logs.png)

**Grafana alert rule**
![Grafana alert](docs/screenshots/07-grafana-alert.png)

**Velero backup completed**
![Velero backup](docs/screenshots/08-velero-backup.png)

**Database tables + Liquibase migration**
![Database Liquibase migration](docs/screenshots/09-database-liquibase-migration.png)

**Database table**
![Database table](docs/screenshots/10-database-table.png)

**Database UI**
![Database UI](docs/screenshots/11-database-ui.png)

**ECR images**
![ECR images](docs/screenshots/12-ecr-images.png)

**Load test in Grafana**
![Load test Grafana](docs/screenshots/13-load-test-grafana.png)

**Order placed**
![Order placed](docs/screenshots/14-order-placed.png)

**Redis cart cache**
![Redis cart cache](docs/screenshots/15-redis-cart-cache.png)

</details>

---

## Author

**Promise Aragba Opah** — DevOps Engineer, Lagos, Nigeria
- GitHub: github.com/promise1991
- Focus: AWS, EKS, Terraform, Helm, GitHub Actions, DevSecOps

Built to prove production-grade DevOps: IaC + GitOps + security + observability, not demo shortcuts.
