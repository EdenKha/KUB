# Kubernetes Cluster Configuration

This repository contains the ArgoCD-managed Kubernetes cluster configuration with Helm charts for multiple services.

## Architecture

```
├── namespaces/          # Namespace definitions
├── nginx/               # Nginx web server Helm chart
├── postgresdb/          # PostgreSQL database Helm chart
├── vault/               # HashiCorp Vault configuration
└── apps/                # ArgoCD Application definitions
```

## Components

### 1. **Nginx** (nginx)
- Helm Chart-based deployment
- LoadBalancer service on port 21000
- CPU/Memory resource limits

### 2. **PostgreSQL** (postgresdb)
- Helm Chart-based deployment
- Version: 16
- Persistent Volume support
- Configured with environment variables

### 3. **Vault** (vault)
- HashiCorp Vault with HA Raft storage
- 3-node cluster
- Nginx Ingress enabled
- Kubernetes service registration

## ArgoCD Sync

All applications are deployed via ArgoCD with automatic sync enabled. Applications defined in `apps/`:

- `namespaces-app.yaml` - Creates all required namespaces
- `nginx-app.yaml` - Deploys Nginx
- `postgresdb-app.yaml` - Deploys PostgreSQL
- `vault-app.yaml` - Deploys Vault

## Prerequisites

1. Kubernetes cluster running
2. ArgoCD installed and configured
3. Nginx Ingress Controller (for Vault)

## Quick Start

1. Apply the ArgoCD applications:
   ```bash
   kubectl apply -f apps/
   ```

2. Sync applications via ArgoCD CLI or UI:
   ```bash
   argocd app sync namespaces
   argocd app sync nginx
   argocd app sync postgresdb
   argocd app sync vault
   ```

## Configuration

- **Namespace-specific config**: Check individual namespace files in `namespaces/`
- **Helm values**: See `values.yaml` in each Helm chart directory
- **PostgreSQL credentials**: Managed via ArgoCD (update values in postgresdb-app.yaml)
- **Vault configuration**: See `vault/values.yaml`

## Security Notes

- PostgreSQL passwords should be managed with Sealed Secrets or external Vault
- Ingress TLS should be configured for production
- Network policies should be implemented between namespaces