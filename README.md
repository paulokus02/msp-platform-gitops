# Spanet MSP-in-a-Box: Multi-Tenant GitOps, AI RAG & DevSecOps Platform

An enterprise-grade, multi-tenant Managed Service Provider (MSP) platform engineered to automate client tenant provisioning, hardened edge routing, AI-powered runbook retrieval (RAG), and unified NOC observability.

## Architecture Overview

```mermaid
flowchart LR
    Git[GitHub Repository\npaulokus02/msp-platform-gitops] -->|GitOps Sync| Argo[Argo CD\nApplicationSet]
    CI[GitHub Actions\nHelm Lint & Validation] --> Git
    TF[Terraform & Ansible\nClient Provisioning & CIS Hardening] --> K8s

    subgraph K8s[Kubernetes Multi-Tenant Cluster]
        Argo -->|Deploys Umbrella Chart| Traefik[Traefik IngressRoute\n+ Security Headers Middleware]
        Traefik --> API[msp-core-api v1.1.0\nNode.js + Prometheus Metrics]
        API -->|Vector Search| PGO[(Crunchy PGO\nPostgreSQL 17 + pgvector)]
        API -->|AI Audit Logs| Mongo[(MongoDB 8)]
        Prom[Prometheus + ServiceMonitor] -->|Scrapes /metrics| API
        Prom --> Grafana[Grafana NOC Dashboard]
    end

    Kali[Kali Linux WSL2] -->|Security Header & Perimeter Audits| Traefik
```

## Core Platform Capabilities
- **Multi-Tenant GitOps Factory:** Declarative Argo CD \ApplicationSet\ automatically provisions isolated Kubernetes namespaces (\	enant-alpha\, \	enant-beta\, \platform\) from lightweight per-tenant Helm value overrides.
- **High-Availability Data & AI Tier:** Automated **Crunchy Postgres Operator (PGO)** clusters with \databaseInitSQL\ enabling \pgvector\ for semantic runbook search (\/api/ingest\ & \/api/ask\), paired with **MongoDB** for immutable AI audit logging.
- **MSSP Edge Hardening:** **Traefik** \IngressRoute\ and \Middleware\ enforcing \X-Frame-Options: DENY\, \X-Content-Type-Options: nosniff\, \Referrer-Policy\, and stripping server fingerprint headers, continuously verified via **Kali Linux**.
- **NOC Observability & Automation:** Auto-discovered **Prometheus** \ServiceMonitor\ metrics feeding **Grafana** dashboards, backed by **GitHub Actions** CI validation, **Terraform** namespace provisioning, and **Ansible** Linux CIS hardening playbooks.

## Repository Structure
- \Chart.yaml\ / \alues.yaml\ — Base Umbrella Helm chart integrating the microservice, Crunchy PGO, MongoDB subchart, Traefik, and Prometheus \ServiceMonitor\.
- \	emplates/\ — Kubernetes and Custom Resource manifests (\PostgresCluster\, \IngressRoute\, \Middleware\, \ServiceMonitor\, \Deployment\).
- \	enants/\ — Per-client configuration overrides (\lpha/\, \eta/\) consumed by Argo CD.
- \msp-applicationset.yaml\ — Argo CD \ApplicationSet\ Git directory generator.
- \.github/workflows/ci-gitops.yml\ — Automated Helm lint and multi-tenant template validation pipeline.