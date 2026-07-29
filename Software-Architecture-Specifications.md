## Index

- [3.2.2 Technology Requirements](#322-technology-requirements)
- [3.2.3 Deployment](#323-deployment)
- [3.2.4 API Contracts](#324-api-contracts)

---

{introduction}

{architectural requirements}

# 3.2.2 Technology Requirements

### Index

- [3.2.2.1 Overview](#3221-overview)
- [3.2.2.2 Platform Requirements](#3222-platform-requirements)
- [3.2.2.3 Software Architecture](#3223-software-architecture)
- [3.2.2.4 Technology Stack](#3224-technology-stack)
  - [Frontend](#frontend)
  - [Backend](#backend)
  - [Database](#database)
  - [Infrastructure & DevOps](#infrastructure--devops)
- [3.2.2.5 Third-Party Integrations & APIs](#3225-third-party-integrations--apis)
- [3.2.2.6 Development Environment & Tools](#3226-development-environment--tools)
- [3.2.2.7 Security & Compliance Technology Requirements](#3227-security--compliance-technology-requirements)
- [3.2.2.8 Performance & Scalability Requirements](#3228-performance--scalability-requirements)
- [3.2.2.9 Compatibility & Interoperability](#3229-compatibility--interoperability)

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

### Index

- [3.2.3.1 Deployment Overview](#3231-deployment-overview)
- [3.2.3.2 Deployment Requirements](#3232-deployment-requirements)
- [Live Accessible System](#live-accessible-system)
- [Environment Configuration](#environment-configuration)
  - [Development](#development)
  - [Production](#production)
- [Environment Parity](#environment-parity)
  - [Differences Between Environments](#differences-between-environments)
- [Infrastructure as Code / Containerisation](#infrastructure-as-code--containerisation)
  - [Deployment Technology](#deployment-technology)
  - [Deployment Process](#deployment-process)
    - [1. Clone Repository & Local Setup](#1-clone-repository--local-setup)
    - [2. Configure Environment & Secrets](#2-configure-environment--secrets)
    - [3. Provision Infrastructure](#3-provision-infrastructure)
    - [4. Continuous Integration (CI) / Build Phase](#4-continuous-integration-ci--build-phase)
    - [5. Automated Blue/Green Deployment (CodeDeploy)](#5-automated-bluegreen-deployment-codedeploy)
  - [Reproducibility](#reproducibility)
- [Secrets Management](#secrets-management)
  - [Secret Storage](#secret-storage)
  - [Environment Variables](#environment-variables)
  - [Security Considerations](#security-considerations)
- [Rollback Strategy](#rollback-strategy)
  - [Deployment Rollback Method](#deployment-rollback-method)
  - [Rollback Procedure](#rollback-procedure)
- [3.2.3.3 Deployment Architecture](#3233-deployment-architecture)
- [Deployment Diagram](#deployment-diagram)
  - [Purpose](#purpose)
  - [Infrastructure Nodes](#infrastructure-nodes)
  - [Deployed Artifacts](#deployed-artifacts)
  - [Communication Paths](#communication-paths)
  - [Deployment Diagram](#deployment-diagram-1)
- [3.2.3.4 CI/CD Pipeline](#3234-cicd-pipeline)
- [Pipeline Overview](#pipeline-overview)
- [Trigger Events](#trigger-events)
- [Pipeline Stages](#pipeline-stages)
- [Artifact Storage](#artifact-storage)
- [Manual Approval Gates](#manual-approval-gates)
- [Failure Handling](#failure-handling)
- [CI/CD Pipeline Diagram](#cicd-pipeline-diagram)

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

---

# 3.2.4 API Contracts

### Index

- [Conventions](#conventions)
- [3.2.4.1 Authentication Services](#3241-authentication-services)
  - [User Registration Service](#user-registration-service)
  - [User Login Service](#user-login-service)
- [3.2.4.2 International Account Services](#3242-international-account-services)
  - [Get All Accounts Service](#get-all-accounts-service)
  - [Get Account By ID Service](#get-account-by-id-service)
  - [Create Account Service](#create-account-service)
- [3.2.4.3 Trading Services](#3243-trading-services)
  - [Execute Trade Service](#execute-trade-service)
  - [Get Trade History Service](#get-trade-history-service)
  - [Get Holdings Service](#get-holdings-service)
- [3.2.4.4 Market Data Services](#3244-market-data-services)
  - [Get Asset List Service](#get-asset-list-service)
  - [Get Asset Price History Service](#get-asset-price-history-service)
  - [Get Asset Summary Service](#get-asset-summary-service)
- [3.2.4.5 Chart Data Services](#3245-chart-data-services)
  - [Get Custom Range Chart Service](#get-custom-range-chart-service)
  - [Get Predefined Interval Chart Service](#get-predefined-interval-chart-service)
- [3.2.4.6 Real-Time Data Services](#3246-real-time-data-services)
  - [Get Real-Time Ticks Service](#get-real-time-ticks-service)
- [3.2.4.7 Greeks Services](#3247-greeks-services)
  - [Get Greeks By Symbol Service](#get-greeks-by-symbol-service)
  - [Get Greeks Price History Service](#get-greeks-price-history-service)
  - [Get Market Condition Service](#get-market-condition-service)
- [3.2.4.8 Simulation Services](#3248-simulation-services)
  - [Get Strategy List Service](#get-strategy-list-service)
  - [Get Strategy Detail Service](#get-strategy-detail-service)
  - [Create Practice Simulation Service](#create-practice-simulation-service)
  - [Append Simulation Actions Service](#append-simulation-actions-service)
  - [Finalise Practice Simulation Service](#finalise-practice-simulation-service)
- [3.2.4.9 Reporting Services](#3249-reporting-services)
  - [Generate Report Service](#generate-report-service)
  - [Get Report History Service](#get-report-history-service)
- [3.2.4.10 System Services](#32410-system-services)
  - [Health Check Service](#health-check-service)
  - [Epic Status Service](#epic-status-service)

---

## Conventions

**Base URL:** all endpoints are served from the API root (for example `http://localhost:8000`).

**Authentication:** protected endpoints require a bearer token in the request header:

```
Authorization: Bearer <access_token>
```

The token is obtained from the registration or login service. The authenticated user is resolved from the token's `sub` claim; the client never sends a user ID.

**Common error responses:**

| Status | Meaning |
|--------|---------|
| 400 Bad Request | The request references an entity that does not exist, or violates a business rule |
| 401 Unauthorized | The token is missing, malformed, expired, or the user no longer exists |
| 403 Forbidden | The requested resource belongs to a different user |
| 404 Not Found | No data exists for the requested symbol or identifier |
| 422 Unprocessable Entity | The request body or query parameters failed validation |

**Monetary values** are transmitted as decimal-precision values (18 digits, 4 decimal places) and should be parsed as fixed-point, not floating point, by clients.

---

## 3.2.4.1 Authentication Services

### User Registration Service

**Description:** Registers a new user account, creates the user's portfolio, and returns an authentication token.

**Endpoint:** POST /auth/register

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| email | string | A valid, unique email address |
| password | string | User's password, minimum 8 characters |
| full_name | string | User's full name |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| access_token | string | JWT access token for authenticated requests |
| token_type | string | Token scheme, always `bearer` |

**Usage / Interaction Rules:**
- Send a POST request to /auth/register with email, password, and full_name in JSON format
- The password is hashed before storage; the plaintext password is never persisted
- A portfolio named "{full_name}'s portfolio" is created for the user in the same transaction
- Returns 200 OK on success
- Returns 400 Bad Request if the password is shorter than 8 characters
- Returns 409 Conflict if the email address is already registered
- Returns 422 Unprocessable Entity if the email address is not a valid format

---

### User Login Service

**Description:** Authenticates an existing user and returns an access token.

**Endpoint:** POST /auth/login

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| email | string | The registered email address |
| password | string | The user's password |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| access_token | string | JWT access token for authenticated requests |
| token_type | string | Token scheme, always `bearer` |

**Usage / Interaction Rules:**
- Send a POST request to /auth/login with email and password in JSON format
- The token expires after the configured lifetime and must be reissued by logging in again
- Logout is performed client-side by discarding the stored token; no server call is required
- Returns 200 OK on success
- Returns 401 Unauthorized if the email is unknown or the password does not match

---

## 3.2.4.2 International Account Services

### Get All Accounts Service

**Description:** Retrieves every trading account within the authenticated user's portfolio.

**Endpoint:** GET /accounts

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:** a list of account objects under `accounts`.

| Name | Type | Description |
|------|------|-------------|
| id | integer | Unique account identifier |
| portfolio_id | integer | The portfolio the account belongs to |
| currency_id | integer | Identifier of the account's currency |
| currency_code | string | ISO currency code of the account (e.g. ZAR, USD) |
| balance | Decimal | Available cash balance of the account |
| created_at | datetime | When the account was created |

**Usage / Interaction Rules:**
- Send a GET request to /accounts - no request body required
- Caller must be authenticated; only accounts in the caller's own portfolio are returned
- Returns 200 OK with the list of accounts

---

### Get Account By ID Service

**Description:** Retrieves a single trading account by its unique identifier.

**Endpoint:** GET /accounts/{account_id}

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| account_id | integer | Path variable identifying the account |
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| id | integer | Unique account identifier |
| portfolio_id | integer | The portfolio the account belongs to |
| currency_id | integer | Identifier of the account's currency |
| currency_code | string | ISO currency code of the account |
| balance | Decimal | Available cash balance of the account |
| created_at | datetime | When the account was created |

**Usage / Interaction Rules:**
- Send a GET request to /accounts/{account_id}
- Returns 200 OK with the account object
- Returns 400 Bad Request if no account exists with the given ID
- Returns 403 Forbidden if the account belongs to another user

---

### Create Account Service

**Description:** Creates a new trading account denominated in a chosen currency within the authenticated user's portfolio.

**Endpoint:** POST /accounts

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| user_id | integer | Extracted automatically from the JWT bearer token |
| currency_code | string | ISO code of the currency for the account |
| initial_balance | Decimal | Starting cash balance for the account |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| id | integer | Unique identifier of the created account |
| portfolio_id | integer | The portfolio the account belongs to |
| currency_id | integer | Identifier of the account's currency |
| currency_code | string | ISO currency code of the account |
| balance | Decimal | Cash balance of the account |
| created_at | datetime | When the account was created |

**Usage / Interaction Rules:**
- Send a POST request to /accounts with currency_code and initial_balance in JSON format
- The account is attached to the caller's portfolio automatically
- Returns 200 OK with the created account
- Returns 400 Bad Request if the currency code is not recognised

---

## 3.2.4.3 Trading Services

### Execute Trade Service

**Description:** Executes a buy or sell order against a trading account at the current market price and records the transaction.

**Endpoint:** POST /portfolio/accounts/{account_id}

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| account_id | integer | Path variable identifying the account to trade on |
| user_id | integer | Extracted automatically from the JWT bearer token |
| ticker | string | Symbol of the asset to trade |
| direction | Direction (enum) | `buy` or `sell` |
| quantity | float | Number of units to trade; must be positive |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| transaction_id | integer | Unique identifier of the recorded transaction |
| account_id | integer | The account the trade was executed on |
| ticker | string | Symbol of the traded asset |
| direction | Direction (enum) | `buy` or `sell` |
| quantity | float | Number of units traded |
| price_at_execution | float | Market price used to execute the trade |
| total_cost | float | Total value of the trade |
| executed_at | datetime | When the trade was executed |
| new_cash_balance | float | The account's cash balance after the trade |
| new_position_quantity | float | The net quantity held of the asset after the trade |

**Usage / Interaction Rules:**
- Send a POST request to /portfolio/accounts/{account_id} with ticker, direction, and quantity in JSON format
- Orders execute at market: the price is taken from the asset's current market summary, not from the request
- The balance update and the transaction record are committed together, so a failed trade leaves no partial state
- Returns 200 OK with the trade result
- Returns 400 Bad Request if the account does not exist, the ticker is unknown, the balance is insufficient for a buy, or the held quantity is insufficient for a sell
- Returns 403 Forbidden if the account belongs to another user

---

### Get Trade History Service

**Description:** Retrieves every transaction recorded against a trading account.

**Endpoint:** GET /portfolio/accounts/{account_id}/transactions

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| account_id | integer | Path variable identifying the account |
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:** a list of transaction objects under `transactions`.

| Name | Type | Description |
|------|------|-------------|
| account_id | integer | The account the transaction belongs to |
| account_currency_code | string | ISO currency code the transaction is denominated in |
| asset_id | integer | Identifier of the traded asset |
| asset_ticker | string | Symbol of the traded asset |
| direction | Direction (enum) | `buy` or `sell` |
| quantity | float | Number of units traded |
| price_at_execution | float | Price the trade executed at |
| executed_at | datetime | When the trade was executed |

**Usage / Interaction Rules:**
- Send a GET request to /portfolio/accounts/{account_id}/transactions
- All transactions for the account are returned; the caller applies any filtering or sorting
- Returns 200 OK with the transaction list
- Returns 400 Bad Request if the account does not exist
- Returns 403 Forbidden if the account belongs to another user

---

### Get Holdings Service

**Description:** Retrieves the current open positions for a trading account, derived from its transaction history.

**Endpoint:** GET /portfolio/accounts/{account_id}/holdings

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| account_id | integer | Path variable identifying the account |
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:** a list of holding objects under `holdings`.

| Name | Type | Description |
|------|------|-------------|
| asset_id | integer | Identifier of the held asset |
| ticker | string | Symbol of the held asset |
| net_quantity | float | Net units held, buys less sells |
| average_cost | float | Average price paid across all buy transactions |

**Usage / Interaction Rules:**
- Send a GET request to /portfolio/accounts/{account_id}/holdings
- Positions with a net quantity of zero are excluded from the response
- Returns 200 OK with the holdings list
- Returns 400 Bad Request if the account does not exist
- Returns 403 Forbidden if the account belongs to another user

---

## 3.2.4.4 Market Data Services

### Get Asset List Service

**Description:** Retrieves the set of assets available to trade on the platform, with their latest bar.

**Endpoint:** GET /market-data/assets

**Inputs:** None

**Outputs:** a list of OHLCV bar objects.

| Name | Type | Description |
|------|------|-------------|
| timestamp | string | Timestamp of the bar |
| symbol | string | Ticker symbol of the asset |
| interval | string | Interval the bar covers |
| open | float | Opening price for the bar |
| high | float | Highest price during the bar |
| low | float | Lowest price during the bar |
| close | float | Closing price for the bar |
| volume | float | Volume traded during the bar |

**Usage / Interaction Rules:**
- Send a GET request to /market-data/assets - no authentication required
- Returns 200 OK with the asset list

---

### Get Asset Price History Service

**Description:** Retrieves a series of OHLCV bars for a given ticker.

**Endpoint:** GET /market-data/assets/{ticker}/prices

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| ticker | string | Path variable identifying the asset |
| interval | string | Query parameter for the bar interval (e.g. `1d`) |
| start_date | datetime | Query parameter for the first bar in the series |
| count | integer | Query parameter for the number of bars to return |
| base_price | float | Query parameter seeding the generated series in mock mode |

**Outputs:** a list of OHLCV bar objects.

| Name | Type | Description |
|------|------|-------------|
| timestamp | string | Timestamp of the bar |
| symbol | string | Ticker symbol of the asset |
| interval | string | Interval the bar covers |
| open | float | Opening price for the bar |
| high | float | Highest price during the bar |
| low | float | Lowest price during the bar |
| close | float | Closing price for the bar |
| volume | float | Volume traded during the bar |

**Usage / Interaction Rules:**
- Send a GET request to /market-data/assets/{ticker}/prices with the desired query parameters
- Tickers containing a slash are supported and must be URL-encoded by the caller
- In development environments the series is generated deterministically; in production it is sourced from ingested market data
- Returns 200 OK with the bar list

---

### Get Asset Summary Service

**Description:** Retrieves the latest daily aggregate for a ticker, including the price used to execute trades.

**Endpoint:** GET /market-data/assets/{ticker}/summary

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| ticker | string | Path variable identifying the asset |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| ticker | string | Symbol of the asset |
| current_price | float | Latest traded price |
| daily_high | float | Highest price so far in the current day |
| daily_low | float | Lowest price so far in the current day |
| timestamp | string | When the summary was produced |

**Usage / Interaction Rules:**
- Send a GET request to /market-data/assets/{ticker}/summary
- `current_price` is the price the trading service uses to execute market orders
- Returns 200 OK with the summary object

---

## 3.2.4.5 Chart Data Services

### Get Custom Range Chart Service

**Description:** Retrieves a sampled OHLCV series for an asset over a caller-defined date range, down-sampled to a requested number of points.

**Endpoint:** GET /assets/{asset_id}/chart_custom

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| asset_id | integer | Path variable identifying the asset |
| start_date | datetime | Query parameter for the range start; defaults to 30 days ago |
| end_date | datetime | Query parameter for the range end; defaults to the current time |
| data_points | integer | Query parameter for the number of points to return; between 1 and 500, default 20 |
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:** a list of data point objects.

| Name | Type | Description |
|------|------|-------------|
| time | datetime | Timestamp of the data point |
| open | float | Opening price at the data point |
| high | float | Highest price at the data point |
| low | float | Lowest price at the data point |
| close | float | Closing price at the data point |
| volume | float | Volume at the data point |

**Usage / Interaction Rules:**
- Send a GET request to /assets/{asset_id}/chart_custom with the desired range and resolution
- Caller must be authenticated
- Returns 200 OK with the sampled series
- Returns 422 Unprocessable Entity if data_points is outside the permitted range

---

### Get Predefined Interval Chart Service

**Description:** Retrieves an OHLCV series for an asset over a predefined interval.

**Endpoint:** GET /assets/{asset_id}/chart_predef

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| asset_id | integer | Path variable identifying the asset |
| interval | Interval (enum) | Query parameter, one of `1d`, `1w`, `1m`, `6m`, `1y`; default `1d` |
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:** a list of data point objects.

| Name | Type | Description |
|------|------|-------------|
| time | datetime | Timestamp of the data point |
| open | float | Opening price at the data point |
| high | float | Highest price at the data point |
| low | float | Lowest price at the data point |
| close | float | Closing price at the data point |
| volume | float | Volume at the data point |

**Usage / Interaction Rules:**
- Send a GET request to /assets/{asset_id}/chart_predef?interval={interval}
- Caller must be authenticated
- Returns 200 OK with the series
- Returns 422 Unprocessable Entity if the interval is not one of the permitted values

---

## 3.2.4.6 Real-Time Data Services

### Get Real-Time Ticks Service

**Description:** Retrieves the recorded real-time tick series for a symbol.

**Endpoint:** GET /real_time/points/{symbol}

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| symbol | string | Path variable identifying the asset |

**Outputs:** a list of tick objects under `points`.

| Name | Type | Description |
|------|------|-------------|
| timestamp | datetime | When the tick was recorded |
| price | Decimal | Traded price at the tick |
| volume | Decimal | Volume at the tick |

**Usage / Interaction Rules:**
- Send a GET request to /real_time/points/{symbol}
- Ticks are written by a background polling service; clients poll this endpoint to refresh live views
- Returns 200 OK with the tick series

---

## 3.2.4.7 Greeks Services

### Get Greeks By Symbol Service

**Description:** Retrieves the most recently calculated option Greeks for a symbol.

**Endpoint:** GET /greeks/{symbol}

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| symbol | string | Path variable identifying the asset; case-insensitive |
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| delta | float | Change in option price per 1 unit move in the underlying |
| gamma | float | Change in delta per 1 unit move in the underlying |
| theta | float | Change in option price per year of time decay |
| vega | float | Change in option price per 1.00 change in volatility |
| rho | float | Change in option price per 1.00 change in the risk-free rate |

**Usage / Interaction Rules:**
- Send a GET request to /greeks/{symbol}
- Caller must be authenticated
- Values are computed with the Black-Scholes model from the underlying price, strike price, time to expiry, risk-free rate, and volatility
- Theta is returned per year; divide by 365 for a per-day figure. Vega and rho are returned per 1.00 (100 percentage points); divide by 100 for a per-point figure
- The most recent stored record for the symbol is returned
- Returns 200 OK with the Greek values
- Returns 404 Not Found if no Greeks have been calculated for the symbol

---

### Get Greeks Price History Service

**Description:** Retrieves the historical price series underlying a symbol's Greeks over a chosen period.

**Endpoint:** GET /greeks/{symbol}/history

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| symbol | string | Path variable identifying the asset; case-insensitive |
| period | TimePeriod (enum) | Query parameter, one of `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `5y` |
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:** the symbol and a list of price records under `history`.

| Name | Type | Description |
|------|------|-------------|
| symbol | string | Symbol the history belongs to |
| asset_id | integer | Identifier of the asset |
| open_price | Decimal | Opening price for the record |
| high_price | Decimal | Highest price for the record |
| low_price | Decimal | Lowest price for the record |
| official_close | Decimal | Official closing price for the record |
| volume | Decimal | Volume for the record |
| timestamp | datetime | Timestamp of the record |

**Usage / Interaction Rules:**
- Send a GET request to /greeks/{symbol}/history?period={period}
- Caller must be authenticated
- Records are returned in ascending timestamp order
- Returns 200 OK with the history
- Returns 404 Not Found if no price history exists for the symbol in the requested period

---

### Get Market Condition Service

**Description:** Retrieves the prevailing market condition, used to contextualise strategy performance.

**Endpoint:** GET /greeks/market-condition

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| market_condition | string | One of `BULL`, `BEAR`, or `RANGING` |

**Usage / Interaction Rules:**
- Send a GET request to /greeks/market-condition - no request body required
- Caller must be authenticated
- The most recently stored classification is returned when one exists
- When no classification is stored, the condition is inferred from the average price change across all assets over the preceding 30 days: at or above +2% is `BULL`, at or below -2% is `BEAR`, otherwise `RANGING`. The inferred value is persisted for reuse
- Returns 200 OK with the market condition
- Returns 404 Not Found if there is insufficient price history to classify the market

---

## 3.2.4.8 Simulation Services

### Get Strategy List Service

**Description:** Retrieves the catalogue of trading strategies available in the learning centre.

**Endpoint:** GET /simulation/strategies

**Inputs:** None

**Outputs:** a list of strategy summaries under `strategies`.

| Name | Type | Description |
|------|------|-------------|
| id | integer | Unique strategy identifier |
| name | string | Name of the strategy |
| level | string | Difficulty level of the strategy |
| category | string | Category the strategy belongs to |
| description | string | Short description of the strategy |

**Usage / Interaction Rules:**
- Send a GET request to /simulation/strategies - no authentication required
- Returns 200 OK with the strategy list

---

### Get Strategy Detail Service

**Description:** Retrieves the full detail of a single trading strategy, including how to execute it and its trade-offs.

**Endpoint:** GET /simulation/strategies/{strategy_id}

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| strategy_id | integer | Path variable identifying the strategy |
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| id | integer | Unique strategy identifier |
| name | string | Name of the strategy |
| level | string | Difficulty level of the strategy |
| category | string | Category the strategy belongs to |
| description | string | Description of the strategy |
| steps | List\<string\> | Ordered steps for executing the strategy |
| pros | List\<string\> | Advantages of the strategy |
| cons | List\<string\> | Disadvantages and risks of the strategy |

**Usage / Interaction Rules:**
- Send a GET request to /simulation/strategies/{strategy_id}
- Caller must be authenticated
- Returns 200 OK with the strategy detail
- Returns 404 Not Found if no strategy exists with the given ID

---

### Create Practice Simulation Service

**Description:** Starts a historical practice simulation over a chosen date range, seeding opening positions from the requested allocations.

**Endpoint:** POST /simulation/practice/simulate

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| user_id | integer | Extracted automatically from the JWT bearer token |
| symbols | List\<string\> | Symbols to include in the simulation; maximum 20 |
| allocations | Map\<string, Decimal\> | Optional fraction of the starting balance to allocate to each symbol; values must sum to between 0 and 1 |
| start_date | date | First date of the simulation period |
| end_date | date | Last date of the simulation period; at most 5 years after start_date |
| initial_balance | Decimal | Starting balance for the simulation; defaults to 10000 |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| simulation_id | integer | Unique identifier of the created simulation |
| status | string | Lifecycle status of the simulation; `in_progress` on creation |
| positions | Map\<string, Decimal\> | Opening quantity held per symbol |
| nav | Decimal | Net asset value of the simulation at the start |

**Usage / Interaction Rules:**
- Send a POST request to /simulation/practice/simulate with the simulation configuration in JSON format
- Caller must be authenticated
- Any allocation is converted into an opening position at the closing price of the first bar in the range; the remainder is held as cash
- Symbols with no historical data in the range open with a zero position rather than failing the request
- Simulation balances and positions are entirely separate from live practice accounts
- Returns 200 OK with the created simulation session
- Returns 401 Unauthorized if the caller is not authenticated
- Returns 422 Unprocessable Entity if the symbol count or date range exceeds the permitted limits, or the allocations do not sum to a valid fraction

---

### Append Simulation Actions Service

**Description:** Records one or more buy or sell actions taken at a point in a running simulation and returns the updated session state.

**Endpoint:** POST /simulation/practice/simulate/actions

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| user_id | integer | Extracted automatically from the JWT bearer token |
| simulation_id | integer | Identifier of the simulation to append to |
| actions | List\<SimulationAction\> | The actions to record |

Each `SimulationAction` contains:

| Name | Type | Description |
|------|------|-------------|
| type | string | `buy` or `sell` |
| symbol | string | Symbol the action applies to |
| qty | Decimal | Quantity traded; must be greater than zero |
| price | Decimal | Optional explicit price; the historical price for the date is used when omitted |
| timestamp | datetime | Point in the simulation at which the action occurs |
| meta | Map\<string, any\> | Optional caller-supplied metadata attached to the action |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| simulation_id | integer | Identifier of the simulation |
| status | string | Lifecycle status of the simulation |
| positions | Map\<string, Decimal\> | Updated quantity held per symbol |
| nav | Decimal | Net asset value after the actions were applied |

**Usage / Interaction Rules:**
- Send a POST request to /simulation/practice/simulate/actions with the simulation_id and the action list in JSON format
- Caller must be authenticated
- Actions are valued at the historical bar for the action's date, so a client cannot trade on a price it could not have seen at that point in the replay
- Actions are appended to the simulation's action log; the log is the record of the user's decisions
- Returns 200 OK with the updated session state
- Returns 401 Unauthorized if the caller is not authenticated
- Returns 403 Forbidden if the simulation belongs to another user
- Returns 422 Unprocessable Entity if a quantity is not positive, a timestamp falls outside the simulation date range, or no historical bar exists for the action's date

---

### Finalise Practice Simulation Service

**Description:** Closes a running simulation and returns its performance summary.

**Endpoint:** POST /simulation/practice/simulate/{simulation_id}/finish

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| simulation_id | integer | Path variable identifying the simulation to finalise |
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| simulation_id | integer | Identifier of the simulation |
| status | string | Lifecycle status after finalisation |
| start_date | date | First date of the simulation period |
| end_date | date | Last date of the simulation period |
| initial_balance | Decimal | Balance the simulation started with |
| summary | SimulationSummary | Performance summary of the simulation |
| errors | List\<string\> | Any non-fatal problems encountered while finalising |

The `summary` object contains:

| Name | Type | Description |
|------|------|-------------|
| final_balance | Decimal | Net asset value at the end of the simulation |
| returns_pct | Decimal | Percentage return over the simulation |
| max_drawdown | Decimal | Largest peak-to-trough decline, as a percentage |
| trades_count | integer | Number of actions recorded during the simulation |
| per_symbol_results | Map\<string, PerSymbolResult\> | Final value and percentage return per symbol |

**Usage / Interaction Rules:**
- Send a POST request to /simulation/practice/simulate/{simulation_id}/finish - no request body required
- Caller must be authenticated
- Finalisation marks the simulation complete and persists its summary; further actions should not be appended
- Returns 200 OK with the finalised simulation and its summary
- Returns 401 Unauthorized if the caller is not authenticated
- Returns 403 Forbidden if the simulation belongs to another user

---

## 3.2.4.9 Reporting Services

### Generate Report Service

**Description:** Generates a new market performance report for the authenticated user over a daily or weekly period.

**Endpoint:** POST /reports/

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| user_id | integer | Extracted automatically from the JWT bearer token |
| period | string | `daily` or `weekly` |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| id | integer | Unique identifier of the report section |
| report_id | integer | Identifier of the parent report |
| ticker | string | Symbol the section covers |
| open_price | Decimal | Opening price at the start of the period |
| close_price | Decimal | Closing price at the end of the period |
| pct_change | float | Percentage change over the period |
| period_high | Decimal | Highest price during the period |
| period_low | Decimal | Lowest price during the period |

**Usage / Interaction Rules:**
- Send a POST request to /reports/ with `{"period": "daily"}` or `{"period": "weekly"}` in JSON format
- A daily report is built from the last 2 daily bars; a weekly report is built from the last 7
- The report row is created first, then its sections are computed from historical OHLCV data
- Returns 200 OK with the generated report section
- Returns 400 Bad Request if no valid market data is available for any tracked symbol
- Returns 401 Unauthorized if the caller is not authenticated
- Returns 422 Unprocessable Entity if the period is not `daily` or `weekly`

---

### Get Report History Service

**Description:** Retrieves every report section generated for the authenticated user.

**Endpoint:** GET /reports/

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:** a list of report section objects.

| Name | Type | Description |
|------|------|-------------|
| id | integer | Unique identifier of the report section |
| report_id | integer | Identifier of the parent report |
| ticker | string | Symbol the section covers |
| open_price | Decimal | Opening price at the start of the period |
| close_price | Decimal | Closing price at the end of the period |
| pct_change | float | Percentage change over the period |
| period_high | Decimal | Highest price during the period |
| period_low | Decimal | Lowest price during the period |

**Usage / Interaction Rules:**
- Send a GET request to /reports/ - no request body required
- Sections are joined to their parent report and filtered to the caller's own reports
- Sections are grouped by their `report_id` by the caller for display
- Returns 200 OK with the report sections
- Returns 401 Unauthorized if the caller is not authenticated

---

## 3.2.4.10 System Services

### Health Check Service

**Description:** Reports that the API is running and able to serve requests.

**Endpoint:** GET /health

**Inputs:** None

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| status | string | Health status of the API |

**Usage / Interaction Rules:**
- Send a GET request to /health - no authentication required
- Used by container orchestration and CI pipelines to determine readiness
- Returns 200 OK

---

### Epic Status Service

**Description:** Reports the health of an individual service area. Each epic exposes its own status endpoint under its route prefix.

**Endpoints:**

| Endpoint | Epic |
|----------|------|
| GET /auth/status | Authorisation |
| GET /accounts/status | International Accounts |
| GET /portfolio/status | Portfolio |
| GET /market-data/status | Market Data |
| GET /assets/status | Charts |
| GET /real_time/status | Real Time Data |
| GET /greeks/status | Greeks |
| GET /simulation/status | Simulation |
| GET /ui/status | UI |

**Inputs:** None

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| epic | string | Name of the service area |
| status | string | Health status of that service area |

**Usage / Interaction Rules:**
- Send a GET request to the relevant status endpoint - no authentication required
- Returns 200 OK with the epic's status
