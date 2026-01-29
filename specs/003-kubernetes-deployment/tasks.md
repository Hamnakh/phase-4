# Phase IV Tasks

**Cloud Native Todo Chatbot - Local Kubernetes Deployment**

**Tasks Version**: 1.0.0
**Status**: Ready for Implementation
**Created**: 2026-01-23
**Parent Plan**: plan.md v1.0.0
**Parent Specification**: spec.md v1.0.0

---

## Task Overview

This document defines the actionable, dependency-ordered tasks for implementing Phase IV of the Cloud Native Todo Chatbot project. Each task maps directly to the execution plan and must be completed using the designated AI agents per the Project Constitution.

**Total Tasks**: 27
**Phases**: 6

---

## Phase 1: Pre-Deployment Validation

### Task 1.1: Verify Docker Desktop Installation

- **ID**: `TASK-1.1`
- **Description**: Confirm Docker Desktop is installed and the Docker daemon is running
- **Actor**: Human
- **Agent**: None
- **Dependencies**: None
- **Acceptance Criteria**:
  - [ ] `docker --version` returns version information
  - [ ] `docker info` returns daemon information without errors
- **Spec Reference**: spec.md §8.1 Assumptions (A-001)

---

### Task 1.2: Verify Minikube Installation and Status

- **ID**: `TASK-1.2`
- **Description**: Confirm Minikube is installed and start the cluster with Docker driver
- **Actor**: Human
- **Agent**: None
- **Dependencies**: TASK-1.1
- **Acceptance Criteria**:
  - [ ] `minikube version` returns version information
  - [ ] `minikube status` shows host, kubelet, apiserver as Running
  - [ ] If not running, `minikube start --driver=docker` succeeds
- **Spec Reference**: spec.md §8.1 Assumptions (A-002)

---

### Task 1.3: Verify AI Tooling Installation

- **ID**: `TASK-1.3`
- **Description**: Confirm all required AI tools are installed and accessible
- **Actor**: Human
- **Agent**: None
- **Dependencies**: TASK-1.1, TASK-1.2
- **Acceptance Criteria**:
  - [ ] Gordon (Docker AI): `docker ai --version` returns version
  - [ ] kubectl-ai: `kubectl-ai --version` returns version
  - [ ] Kagent: `kagent --version` returns version
  - [ ] Claude Code with Spec-Kit Plus is operational
- **Spec Reference**: spec.md §8.1 Assumptions (A-003, A-004, A-005)

---

### Task 1.4: Verify Project Structure

- **ID**: `TASK-1.4`
- **Description**: Confirm project structure matches constitutional requirements and Phase III code exists
- **Actor**: Human (with Claude Code)
- **Agent**: Claude Code
- **Dependencies**: None
- **Acceptance Criteria**:
  - [ ] `frontend/` directory exists with `package.json` and `src/`
  - [ ] `backend/` directory exists with `requirements.txt` and `app/`
  - [ ] `specs/003-kubernetes-deployment/` directory exists with spec.md, plan.md, tasks.md
  - [ ] `infrastructure/` directory created (or will be created)
- **Spec Reference**: Constitution §V Monorepo Required

---

## Phase 2: Containerization

### Task 2.1: Generate Frontend Dockerfile

- **ID**: `TASK-2.1`
- **Description**: Use Gordon to generate a production Dockerfile for the Next.js frontend application
- **Actor**: Human (prompting)
- **Agent**: Gordon (Docker AI Agent)
- **Dependencies**: TASK-1.4
- **Prompt Template**:
  ```
  Generate a production Dockerfile for a Next.js 16 application.
  Requirements:
  - Base image: node:20-alpine
  - Multi-stage build for minimal image size
  - Working directory: /app
  - Expose port 3000
  - Build command: npm run build
  - Start command: npm start
  - Include generation marker comment at top of file
  ```
- **Output**: `infrastructure/docker/frontend/Dockerfile`
- **Acceptance Criteria**:
  - [ ] Dockerfile created at specified location
  - [ ] Contains Gordon generation marker comment
  - [ ] Uses `node:20-alpine` base image
  - [ ] Implements multi-stage build
  - [ ] Exposes port 3000
- **Spec Reference**: spec.md §2.2 Frontend Container Specification

---

### Task 2.2: Review Frontend Dockerfile

- **ID**: `TASK-2.2`
- **Description**: Human review of Gordon-generated frontend Dockerfile
- **Actor**: Human
- **Agent**: None
- **Dependencies**: TASK-2.1
- **Acceptance Criteria**:
  - [ ] Generation marker present
  - [ ] Base image correct (`node:20-alpine`)
  - [ ] Multi-stage build implemented
  - [ ] Port 3000 exposed
  - [ ] Build and start commands correct
- **Failure Action**: Re-prompt Gordon with corrections (NO manual edits)
- **Spec Reference**: spec.md §2.4 Gordon Responsibilities

---

### Task 2.3: Build Frontend Container Image

- **ID**: `TASK-2.3`
- **Description**: Use Gordon to build the frontend container image
- **Actor**: Human (prompting)
- **Agent**: Gordon (Docker AI Agent)
- **Dependencies**: TASK-2.2
- **Prompt Template**:
  ```
  Build the frontend Docker image using the generated Dockerfile.
  Tag: todo-chatbot-frontend:local
  Context: ./frontend
  ```
- **Output**: `todo-chatbot-frontend:local` image
- **Acceptance Criteria**:
  - [ ] Build completes with exit code 0
  - [ ] Image visible in `docker images` output
  - [ ] Image tagged as `todo-chatbot-frontend:local`
- **Spec Reference**: spec.md §2.5 Image Naming Convention

---

### Task 2.4: Generate Backend Dockerfile

- **ID**: `TASK-2.4`
- **Description**: Use Gordon to generate a production Dockerfile for the FastAPI backend application
- **Actor**: Human (prompting)
- **Agent**: Gordon (Docker AI Agent)
- **Dependencies**: TASK-1.4
- **Prompt Template**:
  ```
  Generate a production Dockerfile for a FastAPI Python application.
  Requirements:
  - Base image: python:3.11-slim
  - Virtual environment for dependencies
  - Working directory: /app
  - Expose port 8000
  - Install from requirements.txt
  - Start command: uvicorn app.main:app --host 0.0.0.0 --port 8000
  - Include generation marker comment at top of file
  ```
- **Output**: `infrastructure/docker/backend/Dockerfile`
- **Acceptance Criteria**:
  - [ ] Dockerfile created at specified location
  - [ ] Contains Gordon generation marker comment
  - [ ] Uses `python:3.11-slim` base image
  - [ ] Virtual environment configured
  - [ ] Exposes port 8000
- **Spec Reference**: spec.md §2.3 Backend Container Specification

---

### Task 2.5: Review Backend Dockerfile

- **ID**: `TASK-2.5`
- **Description**: Human review of Gordon-generated backend Dockerfile
- **Actor**: Human
- **Agent**: None
- **Dependencies**: TASK-2.4
- **Acceptance Criteria**:
  - [ ] Generation marker present
  - [ ] Base image correct (`python:3.11-slim`)
  - [ ] Virtual environment configured
  - [ ] Port 8000 exposed
  - [ ] Uvicorn start command correct
- **Failure Action**: Re-prompt Gordon with corrections (NO manual edits)
- **Spec Reference**: spec.md §2.4 Gordon Responsibilities

---

### Task 2.6: Build Backend Container Image

- **ID**: `TASK-2.6`
- **Description**: Use Gordon to build the backend container image
- **Actor**: Human (prompting)
- **Agent**: Gordon (Docker AI Agent)
- **Dependencies**: TASK-2.5
- **Prompt Template**:
  ```
  Build the backend Docker image using the generated Dockerfile.
  Tag: todo-chatbot-backend:local
  Context: ./backend
  ```
- **Output**: `todo-chatbot-backend:local` image
- **Acceptance Criteria**:
  - [ ] Build completes with exit code 0
  - [ ] Image visible in `docker images` output
  - [ ] Image tagged as `todo-chatbot-backend:local`
- **Spec Reference**: spec.md §2.5 Image Naming Convention

---

### Task 2.7: Load Images into Minikube

- **ID**: `TASK-2.7`
- **Description**: Use kubectl-ai to load both container images into Minikube's image cache
- **Actor**: Human (prompting)
- **Agent**: kubectl-ai
- **Dependencies**: TASK-2.3, TASK-2.6
- **Prompt Template**:
  ```
  Load the following Docker images into Minikube:
  - todo-chatbot-frontend:local
  - todo-chatbot-backend:local
  ```
- **Acceptance Criteria**:
  - [ ] Both images listed in `minikube image ls` output
  - [ ] No image pull errors when deploying
- **Spec Reference**: spec.md §2.6 Minikube Image Loading

---

## Phase 3: Kubernetes Packaging

### Task 3.1: Generate Helm Chart Structure

- **ID**: `TASK-3.1`
- **Description**: Use kubectl-ai to generate the base Helm chart structure
- **Actor**: Human (prompting)
- **Agent**: kubectl-ai
- **Dependencies**: TASK-2.7
- **Prompt Template**:
  ```
  Create a Helm chart for the todo-chatbot application with:
  - Chart name: todo-chatbot
  - Chart version: 1.0.0
  - App version: 1.0.0
  - Namespace: todo-chatbot
  - Components: frontend deployment, backend deployment
  - Include: Chart.yaml, values.yaml, templates directory
  - Output to: infrastructure/helm/todo-chatbot/
  ```
- **Output**: `infrastructure/helm/todo-chatbot/` directory structure
- **Acceptance Criteria**:
  - [ ] `Chart.yaml` created with correct metadata
  - [ ] `values.yaml` created with configuration schema
  - [ ] `templates/` directory created
  - [ ] Generation markers in files
- **Spec Reference**: spec.md §4.1 Chart Structure

---

### Task 3.2: Generate Deployment Templates

- **ID**: `TASK-3.2`
- **Description**: Use kubectl-ai to generate Kubernetes deployment templates for frontend and backend
- **Actor**: Human (prompting)
- **Agent**: kubectl-ai
- **Dependencies**: TASK-3.1
- **Prompt Template**:
  ```
  Generate Kubernetes deployment templates for the Helm chart:

  Frontend Deployment:
  - Name: frontend
  - Image: todo-chatbot-frontend:local
  - Replicas: 1
  - Port: 3000
  - imagePullPolicy: Never
  - Resource requests: CPU 100m, Memory 128Mi
  - Resource limits: CPU 500m, Memory 512Mi
  - Liveness probe: HTTP GET / port 3000
  - Readiness probe: HTTP GET / port 3000

  Backend Deployment:
  - Name: backend
  - Image: todo-chatbot-backend:local
  - Replicas: 1
  - Port: 8000
  - imagePullPolicy: Never
  - Resource requests: CPU 100m, Memory 128Mi
  - Resource limits: CPU 500m, Memory 512Mi
  - Liveness probe: HTTP GET /health port 8000
  - Readiness probe: HTTP GET /health port 8000

  Output to: infrastructure/helm/todo-chatbot/templates/
  ```
- **Output**: `frontend-deployment.yaml`, `backend-deployment.yaml`
- **Acceptance Criteria**:
  - [ ] Both deployment templates created
  - [ ] Helm templating syntax used for configurable values
  - [ ] Resource limits and requests match spec
  - [ ] Probes configured correctly
  - [ ] `imagePullPolicy: Never` set
- **Spec Reference**: spec.md §3.3 Workload Specifications

---

### Task 3.3: Generate Service Templates

- **ID**: `TASK-3.3`
- **Description**: Use kubectl-ai to generate Kubernetes service templates
- **Actor**: Human (prompting)
- **Agent**: kubectl-ai
- **Dependencies**: TASK-3.1
- **Prompt Template**:
  ```
  Generate Kubernetes service templates for the Helm chart:

  Frontend Service:
  - Name: frontend-svc
  - Type: NodePort
  - Port: 80
  - Target Port: 3000
  - Selector: app=frontend

  Backend Service:
  - Name: backend-svc
  - Type: ClusterIP
  - Port: 80
  - Target Port: 8000
  - Selector: app=backend

  Output to: infrastructure/helm/todo-chatbot/templates/
  ```
- **Output**: `frontend-service.yaml`, `backend-service.yaml`
- **Acceptance Criteria**:
  - [ ] Both service templates created
  - [ ] Frontend service type is NodePort
  - [ ] Backend service type is ClusterIP
  - [ ] Port mappings correct
  - [ ] Selectors match deployment labels
- **Spec Reference**: spec.md §3.4 Service Specifications

---

### Task 3.4: Generate ConfigMap and Secret Templates

- **ID**: `TASK-3.4`
- **Description**: Use kubectl-ai to generate ConfigMap and Secret templates
- **Actor**: Human (prompting)
- **Agent**: kubectl-ai
- **Dependencies**: TASK-3.1
- **Prompt Template**:
  ```
  Generate ConfigMap and Secret templates for the Helm chart:

  ConfigMap (app-config):
  - NEXT_PUBLIC_API_URL: http://backend-svc
  - CORS_ORIGINS: http://localhost:3000
  - NODE_ENV: production

  Secret (app-secrets):
  - DATABASE_URL: (from values)
  - JWT_SECRET: (from values)
  - OPENAI_API_KEY: (from values)
  - BETTER_AUTH_SECRET: (from values)

  Output to: infrastructure/helm/todo-chatbot/templates/
  ```
- **Output**: `configmap.yaml`, `secrets.yaml`
- **Acceptance Criteria**:
  - [ ] ConfigMap template created with environment variables
  - [ ] Secret template created with base64 encoding
  - [ ] Values referenced from values.yaml
  - [ ] No hardcoded secret values
- **Spec Reference**: spec.md §3.5 Configuration Management

---

### Task 3.5: Generate Supporting Templates

- **ID**: `TASK-3.5`
- **Description**: Use kubectl-ai to generate namespace, helpers, and NOTES templates
- **Actor**: Human (prompting)
- **Agent**: kubectl-ai
- **Dependencies**: TASK-3.1
- **Prompt Template**:
  ```
  Generate supporting Helm templates:
  - namespace.yaml: Create todo-chatbot namespace
  - _helpers.tpl: Common template helpers (labels, names)
  - NOTES.txt: Post-install instructions showing how to access the application

  Output to: infrastructure/helm/todo-chatbot/templates/
  ```
- **Output**: `namespace.yaml`, `_helpers.tpl`, `NOTES.txt`
- **Acceptance Criteria**:
  - [ ] Namespace template creates `todo-chatbot` namespace
  - [ ] Helpers include standard label and name functions
  - [ ] NOTES.txt provides clear access instructions
- **Spec Reference**: spec.md §4.1 Chart Structure

---

### Task 3.6: Review Generated Helm Templates

- **ID**: `TASK-3.6`
- **Description**: Human review of all kubectl-ai generated Helm templates
- **Actor**: Human
- **Agent**: None
- **Dependencies**: TASK-3.2, TASK-3.3, TASK-3.4, TASK-3.5
- **Acceptance Criteria**:
  - [ ] All files have kubectl-ai generation markers
  - [ ] Chart.yaml has correct metadata (name, version, appVersion)
  - [ ] values.yaml has complete configuration schema
  - [ ] Deployments match spec §3.3
  - [ ] Services match spec §3.4
  - [ ] ConfigMap/Secret match spec §3.5
  - [ ] Namespace template exists
  - [ ] NOTES.txt provides access instructions
- **Failure Action**: Re-prompt kubectl-ai with corrections (NO manual edits)
- **Spec Reference**: spec.md §4 Helm Chart Architecture

---

### Task 3.7: Validate Helm Chart

- **ID**: `TASK-3.7`
- **Description**: Use kubectl-ai to run Helm lint validation
- **Actor**: Human (prompting)
- **Agent**: kubectl-ai
- **Dependencies**: TASK-3.6
- **Prompt Template**:
  ```
  Validate the Helm chart at infrastructure/helm/todo-chatbot/
  Run helm lint and report any issues.
  ```
- **Acceptance Criteria**:
  - [ ] `helm lint` passes with no errors
  - [ ] Any warnings reviewed and addressed if critical
- **Spec Reference**: spec.md §4.4 Helm Operations via AI Agents

---

## Phase 4: Deployment

### Task 4.1: Prepare Secret Values

- **ID**: `TASK-4.1`
- **Description**: Create values-secrets.yaml with environment-specific secrets
- **Actor**: Human (with kubectl-ai assistance)
- **Agent**: kubectl-ai
- **Dependencies**: TASK-3.7
- **Prompt Template**:
  ```
  Create a values-secrets.yaml file for local deployment with placeholders:
  - secrets.databaseUrl: <DATABASE_URL>
  - secrets.jwtSecret: <JWT_SECRET>
  - secrets.openaiApiKey: <OPENAI_API_KEY>
  - secrets.betterAuthSecret: <BETTER_AUTH_SECRET>

  Output to: infrastructure/helm/todo-chatbot/values-secrets.yaml
  Add to .gitignore
  ```
- **Output**: `values-secrets.yaml` (gitignored)
- **Acceptance Criteria**:
  - [ ] File created with placeholder structure
  - [ ] File added to .gitignore
  - [ ] Human replaces placeholders with actual values
- **Spec Reference**: spec.md §3.5.2 Secret: app-secrets

---

### Task 4.2: Install Helm Chart to Minikube

- **ID**: `TASK-4.2`
- **Description**: Use kubectl-ai to deploy the application via Helm install
- **Actor**: Human (prompting)
- **Agent**: kubectl-ai
- **Dependencies**: TASK-4.1
- **Prompt Template**:
  ```
  Install the todo-chatbot Helm chart to Minikube:
  - Release name: todo-chatbot
  - Namespace: todo-chatbot (create if not exists)
  - Values files: values.yaml, values-secrets.yaml
  - Wait for pods to be ready
  ```
- **Acceptance Criteria**:
  - [ ] Helm release created successfully
  - [ ] Namespace `todo-chatbot` created
  - [ ] Release status shows "deployed"
- **Spec Reference**: spec.md §6.1 End-to-End Deployment Sequence

---

### Task 4.3: Verify Pod Status

- **ID**: `TASK-4.3`
- **Description**: Use kubectl-ai to verify all pods are running
- **Actor**: Human (prompting)
- **Agent**: kubectl-ai
- **Dependencies**: TASK-4.2
- **Prompt Template**:
  ```
  Show the status of all pods in the todo-chatbot namespace.
  Wait until all pods are Running and Ready.
  ```
- **Acceptance Criteria**:
  - [ ] Frontend pod status: Running (1/1 Ready)
  - [ ] Backend pod status: Running (1/1 Ready)
  - [ ] No pods in CrashLoopBackOff or Error state
- **Spec Reference**: spec.md §9.1 Functional Acceptance

---

### Task 4.4: Verify Service Exposure

- **ID**: `TASK-4.4`
- **Description**: Use kubectl-ai to get the frontend service URL
- **Actor**: Human (prompting)
- **Agent**: kubectl-ai
- **Dependencies**: TASK-4.3
- **Prompt Template**:
  ```
  Get the Minikube URL for accessing the frontend service.
  Show the command to open it in a browser.
  ```
- **Output**: Minikube service URL
- **Acceptance Criteria**:
  - [ ] URL returned for frontend-svc
  - [ ] URL is accessible via browser
- **Spec Reference**: spec.md §9.1 Functional Acceptance

---

## Phase 5: Post-Deployment Operations

### Task 5.1: Kagent Cluster Health Analysis

- **ID**: `TASK-5.1`
- **Description**: Use Kagent to analyze overall cluster and deployment health
- **Actor**: Human (prompting)
- **Agent**: Kagent
- **Dependencies**: TASK-4.4
- **Prompt Template**:
  ```
  Analyze the health of the todo-chatbot deployment in Minikube.
  Check:
  - Pod health and restart counts
  - Resource utilization
  - Service connectivity
  - Any misconfigurations or warnings
  ```
- **Output**: Cluster health report
- **Acceptance Criteria**:
  - [ ] Report generated without errors
  - [ ] No critical issues identified
  - [ ] Resource utilization within limits
- **Spec Reference**: spec.md §5.2 Kagent Responsibilities

---

### Task 5.2: Resource Optimization Analysis

- **ID**: `TASK-5.2`
- **Description**: Use Kagent to analyze resource utilization and provide recommendations
- **Actor**: Human (prompting)
- **Agent**: Kagent
- **Dependencies**: TASK-5.1
- **Prompt Template**:
  ```
  Analyze resource utilization for the todo-chatbot deployment.
  Provide recommendations for:
  - CPU and memory right-sizing
  - Replica count optimization
  - Any resource-related warnings
  ```
- **Output**: Resource optimization recommendations
- **Acceptance Criteria**:
  - [ ] Recommendations provided
  - [ ] Recommendations align with local deployment context
- **Spec Reference**: spec.md §5.2 Kagent Responsibilities

---

### Task 5.3: Verify Inter-Service Communication

- **ID**: `TASK-5.3`
- **Description**: Use kubectl-ai to test frontend-to-backend connectivity
- **Actor**: Human (prompting)
- **Agent**: kubectl-ai
- **Dependencies**: TASK-4.3
- **Prompt Template**:
  ```
  Test connectivity between frontend and backend services:
  - Verify frontend pod can resolve backend-svc
  - Verify frontend pod can reach backend on port 80
  - Show any network policy issues
  ```
- **Acceptance Criteria**:
  - [ ] DNS resolution successful
  - [ ] HTTP connectivity verified
  - [ ] No network policy blocks
- **Spec Reference**: spec.md §9.1 Functional Acceptance

---

### Task 5.4: Validate Application Functionality

- **ID**: `TASK-5.4`
- **Description**: Manual end-to-end testing of application functionality
- **Actor**: Human
- **Agent**: None
- **Dependencies**: TASK-5.3
- **Acceptance Criteria**:
  - [ ] Frontend page loads in browser
  - [ ] Login/signup functionality works
  - [ ] Todo CRUD operations work
  - [ ] AI chatbot responds (if enabled)
- **Spec Reference**: spec.md §9.1 Functional Acceptance

---

### Task 5.5: Demonstrate AI-Assisted Scaling

- **ID**: `TASK-5.5`
- **Description**: Use kubectl-ai to scale frontend deployment and demonstrate operational capability
- **Actor**: Human (prompting)
- **Agent**: kubectl-ai
- **Dependencies**: TASK-5.1
- **Prompt Template**:
  ```
  Scale the frontend deployment to 2 replicas.
  Wait for the new pod to be ready.
  Show the updated pod status.
  ```
- **Post-Action**:
  ```
  Scale the frontend deployment back to 1 replica.
  ```
- **Acceptance Criteria**:
  - [ ] Scaling to 2 replicas succeeds
  - [ ] New pod reaches Running state
  - [ ] Scaling back to 1 replica succeeds
- **Spec Reference**: spec.md §5.1 kubectl-ai Responsibilities

---

### Task 5.6: Demonstrate AI-Assisted Troubleshooting

- **ID**: `TASK-5.6`
- **Description**: Use kubectl-ai and Kagent to demonstrate diagnostic capabilities
- **Actor**: Human (prompting)
- **Agent**: kubectl-ai, Kagent
- **Dependencies**: TASK-5.1
- **Prompt Templates**:
  ```
  kubectl-ai: Show the logs for the backend pod. Identify any errors or warnings.
  ```
  ```
  Kagent: Diagnose any potential issues with the todo-chatbot deployment.
  Check for common misconfigurations.
  ```
- **Acceptance Criteria**:
  - [ ] Logs retrieved successfully
  - [ ] Diagnostic analysis provided
  - [ ] No critical issues found (or issues documented)
- **Spec Reference**: spec.md §5.1, §5.2 AI Agent Responsibilities

---

## Phase 6: Validation and Compliance

### Task 6.1: Complete Functional Acceptance Checklist

- **ID**: `TASK-6.1`
- **Description**: Verify all functional acceptance criteria are met
- **Actor**: Human
- **Agent**: None
- **Dependencies**: TASK-5.4
- **Checklist**:
  - [ ] Frontend container builds (Gordon exit code 0)
  - [ ] Backend container builds (Gordon exit code 0)
  - [ ] Images in Minikube (`minikube image ls`)
  - [ ] Helm chart validates (`helm lint` passes)
  - [ ] Deployment succeeds (all pods Running)
  - [ ] Frontend accessible (browser loads page)
  - [ ] Backend responds (`/health` returns 200)
  - [ ] End-to-end works (todo operations succeed)
- **Spec Reference**: spec.md §9.1 Functional Acceptance

---

### Task 6.2: Audit AI Generation Markers

- **ID**: `TASK-6.2`
- **Description**: Verify all infrastructure artifacts have AI generation markers
- **Actor**: Human (with Claude Code assistance)
- **Agent**: Claude Code
- **Dependencies**: TASK-6.1
- **Files to Audit**:
  - [ ] `infrastructure/docker/frontend/Dockerfile` - Gordon marker
  - [ ] `infrastructure/docker/backend/Dockerfile` - Gordon marker
  - [ ] `infrastructure/helm/todo-chatbot/Chart.yaml` - kubectl-ai marker
  - [ ] `infrastructure/helm/todo-chatbot/values.yaml` - kubectl-ai marker
  - [ ] `infrastructure/helm/todo-chatbot/templates/*.yaml` - kubectl-ai markers
- **Acceptance Criteria**:
  - [ ] All files contain appropriate AI generation markers
- **Spec Reference**: spec.md §7.3 Detection and Audit Methods

---

### Task 6.3: Audit Shell History for Prohibited Commands

- **ID**: `TASK-6.3`
- **Description**: Review shell history to confirm no prohibited commands were executed
- **Actor**: Human
- **Agent**: None
- **Dependencies**: TASK-6.1
- **Prohibited Commands**:
  - [ ] No `kubectl apply` commands
  - [ ] No `kubectl create` commands
  - [ ] No `kubectl delete` commands
  - [ ] No `docker build` commands (outside Gordon)
  - [ ] No manual `helm install` commands (outside kubectl-ai)
- **Acceptance Criteria**:
  - [ ] No prohibited commands found in history
- **Spec Reference**: spec.md §7.1 Absolute Prohibitions, Constitution §IV

---

### Task 6.4: Verify Spec-to-Artifact Traceability

- **ID**: `TASK-6.4`
- **Description**: Document traceability from specification to generated artifacts
- **Actor**: Human (with Claude Code assistance)
- **Agent**: Claude Code
- **Dependencies**: TASK-6.2
- **Traceability Matrix**:
  | Spec Section | Artifact | Agent | Verified |
  |--------------|----------|-------|----------|
  | §2.2 Frontend Container | `docker/frontend/Dockerfile` | Gordon | [ ] |
  | §2.3 Backend Container | `docker/backend/Dockerfile` | Gordon | [ ] |
  | §3.3 Workload Specs | `templates/*-deployment.yaml` | kubectl-ai | [ ] |
  | §3.4 Service Specs | `templates/*-service.yaml` | kubectl-ai | [ ] |
  | §3.5 Config Specs | `templates/configmap.yaml` | kubectl-ai | [ ] |
  | §3.5 Secret Specs | `templates/secrets.yaml` | kubectl-ai | [ ] |
  | §4.2 Chart Metadata | `Chart.yaml` | kubectl-ai | [ ] |
  | §4.3 Values Schema | `values.yaml` | kubectl-ai | [ ] |
- **Acceptance Criteria**:
  - [ ] All artifacts traced to specification sections
  - [ ] All artifacts generated by designated agents
- **Spec Reference**: spec.md §6.2 Spec-to-Deployment Traceability

---

### Task 6.5: Document Deployment Completion

- **ID**: `TASK-6.5`
- **Description**: Create final deployment completion report
- **Actor**: Human (with Claude Code assistance)
- **Agent**: Claude Code
- **Dependencies**: TASK-6.1, TASK-6.2, TASK-6.3, TASK-6.4
- **Output**: `specs/003-kubernetes-deployment/deployment-report.md`
- **Report Contents**:
  - [ ] Deployment date and version
  - [ ] All acceptance criteria results
  - [ ] All compliance verification results
  - [ ] Access URLs and credentials reference
  - [ ] Known issues or limitations
  - [ ] Recommendations for future phases
- **Acceptance Criteria**:
  - [ ] Report created with all sections
  - [ ] All checklists completed
  - [ ] Report reviewed and approved
- **Spec Reference**: spec.md §9 Acceptance Criteria

---

## Task Dependency Graph

```text
Phase 1: Pre-Deployment Validation
[1.1] ──► [1.2] ──► [1.3]
                      │
[1.4] ────────────────┘

Phase 2: Containerization
[1.4] ──► [2.1] ──► [2.2] ──► [2.3] ──┐
    │                                 │
    └──► [2.4] ──► [2.5] ──► [2.6] ──┼──► [2.7]
                                     │
                                     ▼
Phase 3: Kubernetes Packaging
[2.7] ──► [3.1] ──┬──► [3.2] ──┐
                  ├──► [3.3] ──┤
                  ├──► [3.4] ──┼──► [3.6] ──► [3.7]
                  └──► [3.5] ──┘

Phase 4: Deployment
[3.7] ──► [4.1] ──► [4.2] ──► [4.3] ──► [4.4]

Phase 5: Post-Deployment Operations
[4.4] ──► [5.1] ──┬──► [5.2]
                  ├──► [5.5]
                  └──► [5.6]
[4.3] ──► [5.3] ──► [5.4]

Phase 6: Validation and Compliance
[5.4] ──► [6.1] ──► [6.2] ──► [6.4] ──┐
                │                      │
                └──► [6.3] ───────────┼──► [6.5]
                                      │
                                      ▼
                              [DEPLOYMENT COMPLETE]
```

---

## Summary Statistics

| Metric | Value |
|--------|-------|
| Total Tasks | 27 |
| Phase 1 Tasks | 4 |
| Phase 2 Tasks | 7 |
| Phase 3 Tasks | 7 |
| Phase 4 Tasks | 4 |
| Phase 5 Tasks | 6 |
| Phase 6 Tasks | 5 |
| Gordon Tasks | 4 |
| kubectl-ai Tasks | 11 |
| Kagent Tasks | 3 |
| Human-only Tasks | 9 |

---

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0 | 2026-01-23 | Claude Code | Initial tasks document |

---

*All tasks MUST be executed using the designated AI agents per the Project Constitution. Manual infrastructure writing is STRICTLY FORBIDDEN.*
