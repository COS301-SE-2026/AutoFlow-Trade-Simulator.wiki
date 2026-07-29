{introduction}

{architectural requirements}

# 3.2.2 Technology Requirements
 
---
 
## 3.2.2.1 Overview
 
AutoFlow Trade Simulator is a virtual trading and investment platform with gamified learning features. This section defines the technology stack, platforms, environments, and infrastructure required to build, deploy, and operate the system.
 
---
 
## 3.2.2.2 Platform Requirements
 
| Requirement               | Description                                                 |
|---------------------------|-------------------------------------------------------------|
| Target Platform(s)        | Web (SPA)                                                   |
| Supported Browsers        | Chrome 110+, Firefox 100+, Safari 16+, Edge 110+            |
| Minimum Screen Resolution | 1280x720                                                    |
| Responsive/Mobile Support | No                                                          |
 
---
 
## 3.2.2.3 Software Architecture
 
- **Architecture Style:** N-tier
- **Deployment Model:** Cloud (Vercel frontend, AWS backend)
- **Client-Server Model:** REST API with async request/response
---
 
## 3.2.2.4 Technology Stack
 
### Frontend
| Component        | Technology/Framework      | Version        |
|------------------|---------------------------|----------------|
| Framework        | Next.js                   | 15.0.0         |
| Language         | TypeScript                | 5.9.3          |
| Styling          | Tailwind CSS + shadcn     | 3.4.19 + 4.7.0 |
| State Management | React Context API         | 19.0.0         |
| UI Components    | Radix UI                  | 1.4.3          |
| Charting         | Recharts                  | 3.8.1          |
| Icons            | Lucide React, React Icons | 1.16.0, 5.6.0  |
 
### Backend
| Component   | Technology/Framework | Version |
|-------------|----------------------|---------|
| Language    | Python               | 3.x     |
| Framework   | FastAPI              | 0.136.1 |
| API Style   | REST                 | N/A     |
| ORM         | SQLModel             | 0.0.38  |
| Task Queue  | Celery               | 5.6.3   |
| ASGI Server | Uvicorn              | 0.46.0  |
 
### Database
| Component           | Technology | Version   |
|---------------------|------------|-----------|
| Primary Database    | PostgreSQL | 16-alpine |
| Caching Layer       | Redis      | 7-alpine  |
| Database Migrations | Alembic    | 1.18.4    |
 
### Infrastructure & DevOps
| Component          | Technology                       | Notes                                  |
|--------------------|----------------------------------|----------------------------------------|
| Cloud Provider     | Vercel (frontend), AWS (backend) | Multi-cloud                            |
| Hosting/Compute    | AWS Fargate and EC2 containers   | Ephemeral + Persistent                 |
| CI/CD              | GitHub Actions                   | Automated testing, linting, deployment |
| Containerization   | Docker                           | Alpine-based images for services       |
| Orchestration      | Docker Compose                   | Local development                      |
| Version Control    | GitHub                           | COS301-SE-2026 organization            |
 
---
 
## 3.2.2.5 Third-Party Integrations & APIs
 
| Integration      | Purpose                                                                               | Provider                                                                                      |
|------------------|---------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| Live Market Data | Acquisition of stocks, options, indices, commodities, forex and cryptocurrencies data | Massive, TwelveData, FCS, CoinMarketCap, CoinGecko, EOD Historical Data, Vectrade and Finnhub |
| Authentication   | OAuth 2.0 / JWT tokens                                                                | Custom (backend-managed)                                                                      |
 
---
 
## 3.2.2.6 Development Environment & Tools
 
| Tool                 | Purpose                                  |
|----------------------|-------------------------------------------|
| IDE                  | VS Code, Jetbrains Webstorm, Vim         |
| Package Manager      | npm (root), pip (backend)                |
| Testing Frameworks   | pytest (backend)                         |
| Code Quality/Linting | ESLint (frontend), Ruff (backend)        |
| Type Checking        | TypeScript (frontend), Pyright (backend) |
| API Documentation    | Swagger/OpenAPI                          |
 
---
 
## 3.2.2.7 Security & Compliance Technology Requirements
 
- **Encryption Standards:** TLS 1.2+ (HTTPS in transit)
- **Authentication/Authorization:** JWT (Bearer tokens), bcrypt password hashing
- **Database Security:** PostgreSQL user/password, sessionStorage token storage
- **Vulnerability Scanning Tools:** SonarQube
---
 
## 3.2.2.8 Performance & Scalability Requirements
 
| Requirement                    | Target                                                               |
|--------------------------------|------------------------------------------------------------------------|
| Response Time                  | TBD (target < 200ms for API calls)                                   |
| Uptime/Availability            | 99.9% (target)                                                       |
| Scalability Approach           | Horizontal scaling via cloud providers (Vercel, Render auto-scaling) |
 
---
 
## 3.2.2.9 Compatibility & Interoperability
 
- **Data Exchange Formats:** JSON (REST API)
- **Interoperability Standards:** REST, OpenAPI 3.0
---

# 3.2.3 Deployment

---

## 3.2.3.1 Deployment Overview

This section describes how the system is deployed, hosted, and maintained in a production environment. It documents the
deployment architecture, deployment process, infrastructure, environment configuration, and CI/CD pipeline used to
ensure that the application can be reliably reproduced from the repository.

---

## 3.2.3.2 Deployment Requirements

## Live Accessible System

| Item                 | Details      |
|----------------------|--------------|
| Production URL       |              |
| Hosting Provider     | AWS & Vercel |
| Availability         | 24/7         |
| Public Accessibility | Yes          |

---

## Environment Configuration

### Development

| Property          | Value                                                    |
|-------------------|----------------------------------------------------------|
| Purpose           | Develop and test new features, fix bugs                  |
| Frontend          | Local (`http://localhost:3000`)                          |
| Backend           | Local (`http://localhost:8000`)                          |
| Database          | Local Docker (`PostgreSQL 15` / `TimescaleDB` container) |
| Deployment Method | Docker Compose (`docker compose up`)                     |

---

### Production

| Property          | Value                                                                                               |
|-------------------|-----------------------------------------------------------------------------------------------------|
| Purpose           | Publicly accessible URL to demonstrate system functionality                                         |
| Frontend          | Vercel                                                                                              |
| Backend           | AWS EC2 (`t4g.small` ARM64 / CodeDeploy Blue/Green via Docker)                                      |
| Database          | AWS EC2 (`t4g.small` ARM64 / Co-located with Backend via Docker Compose)                            |
| Ingestion Worker  | AWS ECS Fargate (`ARM64` / Immutable Container Task)                                                |
| Deployment Method | Automated GitHub Actions CI/CD (OIDC Auth + AWS CodeDeploy Lifecycle Hooks + ECS Task Redefinition) |

---

## Environment Parity

Here is a brief overview of how environment parity is maintained across tiers:

* **Containerization:** Built targeted for `ARM64` using `docker buildx` and native `ubuntu-24.04-arm` runners to ensure
  runtime parity across local ARM environments, Fargate tasks, and EC2 instances.
* **Config Separation:** Usage of unified `.env.example` templates locally and secure production `.env` files / AWS
  Systems Manager (SSM) Parameter Store in production. Application container images remain immutable across
  environments.
* **Database Migrations:** Schema, hypertable, and continuous aggregate changes are version-controlled via Alembic. In
  production, migrations are executed against the database directly on the EC2 host via the new Docker image *before*
  application traffic is routed (Expand-Contract strategy).

### Differences Between Environments

| Component     | Development                   | Production                                                       |
|---------------|-------------------------------|------------------------------------------------------------------|
| Database      | Local Docker Container        | Co-located Docker Container on EC2 (Persistent EBS Volume)       |
| External APIs | Test Key set / Mock endpoints | Production Key set (Rate-limited, real-time keys)                |
| Debugging     | Local terminal stdout errors  | AWS CloudWatch & Module-level Python Loggers                     |
| Logging       | Local console formatting      | Centralized `stdout` / AWS CloudWatch Logs (`/ecs/stock-poller`) |
| Scaling       | Single Developer Workstation  | AWS Fargate Autoscaling (Worker) / EC2 Vertical Resize (Backend) |

---

## Infrastructure as Code / Containerisation

### Deployment Technology

| Component            | Technology                                     |
|----------------------|------------------------------------------------|
| Containerisation     | Docker / Docker Buildx                         |
| CI/CD & Automation   | GitHub Actions / AWS CodeDeploy Agent          |
| Worker Orchestration | Amazon ECS (Fargate)                           |
| Reverse Proxy        | Amazon Application Load Balancer (ALB) / NGINX |
| Web Server           | Uvicorn / FastAPI                              |
| Database             | PostgreSQL 15 with TimescaleDB Extension       |
| Cloud Platform       | AWS & Vercel                                   |

---

### Deployment Process

#### 1. Clone Repository & Local Setup

* Clone the repository to your local 64-bit ARM/x86_64 development environment.
* Ensure `docker`, `docker buildx`, and `aws-cli` are installed and authenticated to your AWS account.
* Obtain free API keys from external providers (Massive, TwelveData, Vectrade, CoinGecko, EOD Historical Data,
  CoinMarketCap, FCS, and Finnhub).

---

#### 2. Configure Environment & Secrets

* **Local Development:** Copy `.env.example` to `.env` inside `backend/`, `stock-poller/`, and `frontend/` to populate
  mock credentials and local database parameters for `docker compose up`.
* **Cloud Environments:** Populate sensitive secrets (JWT secrets, DB credentials, market data API keys) into
  `/opt/autoflow/.env` on the EC2 host and **AWS SSM Parameter Store** for ECS tasks.

---

#### 3. Provision Infrastructure

* Provision target AWS infrastructure:
* VPC, subnets, and security groups.
* AWS Application Load Balancer (ALB), target groups, and listener rules.
* EC2 `t4g.small` (ARM64) instance hosting NGINX, the TimescaleDB container, and the CodeDeploy agent.
* ECS Cluster, Fargate Task Definitions (`stock-poller`), and CloudWatch log groups.
* S3 Bucket for CodeDeploy deployment bundles.

---

#### 4. Continuous Integration (CI) / Build Phase

* GitHub Actions securely authenticates to AWS via OIDC (`id-token: write`).
* Application containers are built, pinned to their exact Git commit SHA, and pushed to Amazon ECR.
* A CodeDeploy bundle (containing `appspec.yml`, lifecycle shell scripts, and an injected `image.env` file) is zipped
  and uploaded to Amazon S3.

---

#### 5. Automated Blue/Green Deployment (CodeDeploy)

When GitHub Actions triggers the deployment, the EC2 CodeDeploy agent executes the following lifecycle hooks:

* **`after_install.sh`:** Authenticates to ECR, pulls the exact commit SHA image, and securely runs database
  migrations (`alembic upgrade head`) from within the VPC.
* **`application_start.sh`:** Determines the idle port (8001 or 8002) and starts the newly pulled container (Green
  environment) in the background.
* **`validate_service.sh`:** Polls the new container's `/health` endpoint. Once healthy, it seamlessly swaps the NGINX
  configuration to route live traffic to the new port and cleanly shuts down the old (Blue) container.

---

### Reproducibility

A clean clone of the repository can completely reproduce the deployment by executing the following steps:

1. **Local Stack:** Run `docker compose up --build` at the repository root. This spins up the local TimescaleDB instance
   and FastAPI backend service using standard `.env` configurations.
2. **Fargate Container Stack:** Navigate to `stock-poller/` and build the container using
   `docker build -t stock-poller .`. The `Dockerfile` includes `PYTHONUNBUFFERED=1` and multi-stage dependency installs
   via lockfiles.
3. **AWS Deployment:** Commit and push changes to the `main` branch. GitHub Actions workflows automatically perform
   supply-chain-hardened builds, bundle state files (`image.env`), and trigger zero-downtime rollouts.

---

## Secrets Management

### Secret Storage

| Secret                 | Storage Method                                             |
|------------------------|------------------------------------------------------------|
| Database Credentials   | `/opt/autoflow/.env` (EC2) & AWS SSM Parameter Store (ECS) |
| API Keys               | AWS SSM Parameter Store (`/autoflow/prod/API_*`)           |
| Authentication Secrets | AWS SSM Parameter Store (`/autoflow/prod/AUTH_SECRET`)     |
| Auth Signing Secret    | AWS SSM Parameter Store (`/autoflow/prod/SECRET_KEY`)      |
| Cloud Credentials      | GitHub Actions OIDC IAM Roles (No long-lived access keys)  |

---

### Environment Variables

**Database & Connection Pooling**

| Variable           | Required | Description                                                                                            |
|--------------------|----------|--------------------------------------------------------------------------------------------------------|
| `DB_HOST`          | Yes      | Database host (Docker service name, e.g. `db`)                                                         |
| `DB_PORT`          | Yes      | Database port (default `5432`)                                                                         |
| `DB_NAME`          | Yes      | Target database name (`autoflow`)                                                                      |
| `DB_USER`          | Yes      | Database username                                                                                      |
| `DB_PASSWORD`      | Yes      | Database password                                                                                      |
| `DATABASE_URL`     | Yes      | SQLAlchemy connection string, e.g. `postgresql+psycopg2://autoflow:autoflow_password@db:5432/autoflow` |
| `REDIS_URL`        | Yes      | Redis connection string, e.g. `redis://localhost:6379/0`                                               |
| `AUTO_SYNC_DB`     | No       | Automatically syncs schema on startup when `true` (development only)                                   |
| `DB_POOL_PRE_PING` | No       | Enables connection liveness checks before reuse (`true`/`false`)                                       |
| `DB_POOL_RECYCLE`  | No       | Seconds before a pooled connection is recycled (default `1800`)                                        |
| `DB_POOL_SIZE`     | No       | Base SQLAlchemy connection pool size (default `10`)                                                    |
| `DB_MAX_OVERFLOW`  | No       | Maximum additional connections beyond the base pool size (default `20`)                                |

**Authentication**

| Variable                      | Required | Description                                         |
|-------------------------------|----------|-----------------------------------------------------|
| `SECRET_KEY`                  | Yes      | Secret key used to sign and verify JWT tokens       |
| `ALGORITHM`                   | Yes      | JWT signing algorithm (`HS256`)                     |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Yes      | JWT access token lifetime in minutes (default `30`) |

**Frontend & Service URLs**

| Variable              | Required | Description                                                    |
|-----------------------|----------|----------------------------------------------------------------|
| `NEXT_PUBLIC_API_URL` | Yes      | Base URL the frontend uses to reach the backend API            |
| `FRONTEND_URL`        | Yes      | Base URL of the deployed frontend, used for CORS and redirects |

**Market Data Providers**

| Variable                  | Required | Description                                   |
|---------------------------|----------|-----------------------------------------------|
| `FINFEED_API_KEY`         | Yes      | API key for Finfeed market data               |
| `FCS_API_KEY`             | Yes      | Backend API key for FCS market data           |
| `NEXT_PUBLIC_FCS_API_KEY` | Yes      | Frontend-exposed API key for FCS market data  |
| `FINNHUB_API_KEY`         | Yes      | API key for Finnhub market data               |
| `TWELVE_DATA_API_KEY`     | Yes      | API key for TwelveData market data            |
| `VECTRADE_API_KEY`        | Yes      | API key for Vectrade market data              |
| `EODHD_API_KEY`           | Yes      | API key for EOD Historical Data               |
| `COINMARKETCAP_API_KEY`   | Yes      | API key for CoinMarketCap cryptocurrency data |
| `COINGECKO_API_KEY`       | Yes      | API key for CoinGecko cryptocurrency data     |

**Testing**

| Variable             | Required | Description                                          |
|----------------------|----------|------------------------------------------------------|
| `TEST_USER_EMAIL`    | No       | Seeded test account email used in automated tests    |
| `TEST_USER_PASSWORD` | No       | Seeded test account password used in automated tests |

---

### Security Considerations

* **OIDC Authentication:** GitHub Actions uses OpenID Connect to request short-lived credentials from AWS. No permanent
  AWS keys are stored in GitHub Secrets.
* **Supply Chain Security:** All dependencies in `requirements.txt` are strictly version-pinned. Actions in CI workflows
  use immutable 40-character commit SHAs instead of mutable version tags. Secrets are mapped to step-level environment
  variables to prevent log expansion leaks.
* **Network Isolation:** Migrations run locally on the EC2 host prior to traffic cutover, bypassing the need to expose
  the database to GitHub runner IP ranges.

---

## Rollback Strategy

### Deployment Rollback Method

| Item                     | Description                                                                   |
|--------------------------|-------------------------------------------------------------------------------|
| Strategy                 | Automated Validation Halt / Immutable Re-deployment                           |
| Trigger                  | Healthcheck failure in `validate_service.sh` / Manual Re-deploy in CodeDeploy |
| Estimated Recovery Time  | Immediate (Zero Downtime) / < 1 minute                                        |
| Previous Version Storage | AWS ECR (pinned to specific `github.sha`) & S3 Deployment Bundles             |

---

### Rollback Procedure

1. **Pre-Cutover Failure (Automated):** If the new container fails its health checks during `validate_service.sh`,
   CodeDeploy aborts the deployment with an exit code `1`. NGINX is never re-routed, meaning live traffic continues
   flowing to the old container with **zero downtime**.
2. **Post-Cutover Revert (Manual):** If a bug is detected after a successful deployment, developers navigate to the AWS
   CodeDeploy console and trigger "Redeploy previous revision".
3. **Immutable Execution:** CodeDeploy pulls the previous zip bundle from S3, which contains the exact `$GITHUB_SHA` in
   `image.env`. The CodeDeploy agent reliably pulls and executes the older, stable image.

---

## 3.2.3.3 Deployment Architecture

## Deployment Diagram

### Purpose

The UML Deployment Diagram illustrates the physical topology of the AutoFlow architecture across cloud and local
environments, detailing communication paths, network boundaries, protocols, and security controls.

---

### Infrastructure Nodes

| Node                                         | Description                                                                                             |
|----------------------------------------------|---------------------------------------------------------------------------------------------------------|
| **Vercel Edge Network**                      | Serverless CDN edge hosting the React/Next.js frontend application.                                     |
| **AWS Application Load Balancer (ALB)**      | Public-facing load balancer routing external HTTP/HTTPS traffic to backend endpoints.                   |
| **AWS EC2 Instance (`t4g.small` - VPC)**     | Unified ARM64 host running NGINX, the CodeDeploy Agent, Blue/Green Backend containers, and TimescaleDB. |
| **AWS ECS Fargate Cluster (Private Subnet)** | Serverless container execution tier running `stock-poller` worker tasks on ARM64 architecture.          |

---

### Deployed Artifacts

| Artifact                          | Hosted On                                            |
|-----------------------------------|------------------------------------------------------|
| **Frontend Web App**              | Vercel Global Edge Network                           |
| **Backend REST API (Blue/Green)** | AWS EC2 Instance (Docker Containers swapping ports)  |
| **TimescaleDB Database Engine**   | AWS EC2 Instance (Docker Container / EBS Storage)    |
| **Stock Poller Worker Container** | AWS ECS Fargate Task (`autoflow-stock-poller` image) |

---

### Communication Paths

| Source                    | Destination                          | Protocol   | Port        |
|---------------------------|--------------------------------------|------------|-------------|
| Web Client                | Vercel Frontend                      | HTTPS      | 443         |
| Web Client / Frontend     | AWS ALB                              | HTTPS      | 443         |
| AWS ALB                   | EC2 NGINX Reverse Proxy              | HTTP       | 80          |
| EC2 NGINX                 | FastAPI Backend Container            | HTTP       | 8001 / 8002 |
| Stock Poller Container    | External Market APIs (Finnhub, etc.) | HTTPS      | 443         |
| FastAPI Backend Container | Co-Located TimescaleDB Container     | PostgreSQL | 5432        |
| Stock Poller Container    | Co-Located TimescaleDB Container     | PostgreSQL | 5432        |

---

### Deployment Diagram


<img width="1132" height="792" alt="image" src="https://github.com/user-attachments/assets/32c845fe-14a5-46c9-bc4d-ae78791b0cae" />

---

## 3.2.3.4 CI/CD Pipeline

## Pipeline Overview

The AutoFlow CI/CD pipeline automates testing, containerization, supply-chain verification, and zero-downtime
deployment. Built using **GitHub Actions**, the pipeline separates backend deployments (handled via CodeDeploy
Blue/Green) and worker deployments (handled natively via `ubuntu-24.04-arm` runners pushing to ECR/ECS Fargate).

---

## Trigger Events

| Trigger             | Description                                                                                                            |
|---------------------|------------------------------------------------------------------------------------------------------------------------|
| **Push (`main`)**   | Merges or pushes to `main` path-filtered to `backend/**` or `stock-poller/**` trigger respective deployment pipelines. |
| **Pull Request**    | Pull requests targeting `main` execute test suites, static analysis, and Docker build dry-runs without deploying.      |
| **Manual Dispatch** | On-demand workflow execution via GitHub `workflow_dispatch`.                                                           |

---

## Pipeline Stages

| Stage              | Tool                                | Output Artifact                        |
|--------------------|-------------------------------------|----------------------------------------|
| **Authentication** | GitHub OIDC / AWS IAM               | Temporary AWS Credentials              |
| **Checkout**       | `actions/checkout` (Pinned SHA)     | Source Repository                      |
| **Build**          | `docker build` (Native ARM/Buildx)  | Native `linux/arm64` Container Image   |
| **Package**        | Zip & S3 / Amazon ECR               | Tagged Image & CodeDeploy Zip Bundle   |
| **Deploy API**     | AWS CodeDeploy (`aws deploy wait`)  | Running Blue/Green NGINX Configuration |
| **Deploy Worker**  | `amazon-ecs-deploy-task-definition` | Running ECS Fargate Service Revision   |

---

## Artifact Storage

| Artifact             | Storage Location                        |
|----------------------|-----------------------------------------|
| **Docker Images**    | AWS Elastic Container Registry (ECR)    |
| **Deploy Bundles**   | AWS S3 (`deployment-${GITHUB_SHA}.zip`) |
| **Task Definitions** | AWS ECS Task Definition Revisions       |

---

## Manual Approval Gates

* **Production Branch Protection:** Direct commits to `main` are restricted. Code must pass peer review and automated CI
  status checks prior to merging.

---

## Failure Handling

* **Pipeline Failure Behaviour:** Any non-zero exit code during linting, build, or deployment immediately halts the
  pipeline.
* **Concurrency Protection:** Concurrency groups (`cancel-in-progress: false`) prevent race conditions caused by rapid
  consecutive merges.
* **Automatic Rollback Behaviour:**
* CodeDeploy aborts the deployment and leaves NGINX routing to the original container if the validation script fails.
* ECS Fargate performs circuit-breaker rollbacks if new task instances fail health checks.

---

## CI/CD Pipeline Diagram

<img width="1086" height="747" alt="image" src="https://github.com/user-attachments/assets/4e937ab5-e1a3-48de-ba7b-a00b07607766" />