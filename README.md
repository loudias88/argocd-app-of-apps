# ArgoCD App-of-Apps

![ArgoCD](https://img.shields.io/badge/ArgoCD-%3E%3D2.9-orange?logo=argo)
![License](https://img.shields.io/badge/License-MIT-green)
![GitOps](https://img.shields.io/badge/GitOps-Enabled-blue)
![Kubernetes](https://img.shields.io/badge/Kubernetes-%3E%3D1.28-blue)

Complete ArgoCD App-of-Apps pattern implementation for managing infrastructure, platform, and tenant applications. Features progressive sync with waves, ApplicationSets for multi-cluster, automated rollback, and Slack/Teams notifications.

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Application Categories](#application-categories)
- [ApplicationSets](#applicationsets)
- [Sync Strategy](#sync-strategy)
- [Notifications](#notifications)
- [RBAC](#rbac)
- [Contributing](#contributing)
- [License](#license)

## Overview

- **Infrastructure apps** - cert-manager, external-dns, ingress-nginx, monitoring
- **Platform apps** - ArgoCD, Vault, Crossplane, Backstage
- **Tenant apps** - Team-specific applications
- **Progressive sync** with waves for dependency ordering
- **ApplicationSets** for multi-cluster and multi-tenant
- **Automated notifications** for deployment status

## Architecture

```
┌───────────────────────────────────────────────────────────┐
│                     Root Application                       │
│                                                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐      │
│  │Infrastructure│  │  Platform   │  │   Tenants   │      │
│  │  (Wave 1)   │  │  (Wave 2)   │  │  (Wave 3)   │      │
│  │             │  │             │  │             │      │
│  │ cert-manager│  │ argocd      │  │ team-alpha  │      │
│  │ external-dns│  │ vault       │  │ team-beta   │      │
│  │ ingress-nginx│  │ crossplane  │  │             │      │
│  │ prometheus  │  │ backstage   │  │             │      │
│  │ loki        │  │             │  │             │      │
│  └─────────────┘  └─────────────┘  └─────────────┘      │
└───────────────────────────────────────────────────────────┘
```

## Prerequisites

- Kubernetes cluster >= 1.28
- ArgoCD >= 2.9
- kubectl with cluster-admin access
- Sealed Secrets or External Secrets Operator

## Project Structure

```
argocd-app-of-apps/
├── apps/
│   ├── infrastructure/
│   │   ├── cert-manager.yaml
│   │   ├── external-dns.yaml
│   │   ├── ingress-nginx.yaml
│   │   ├── prometheus-stack.yaml
│   │   └── loki-stack.yaml
│   ├── platform/
│   │   ├── argocd.yaml
│   │   ├── vault.yaml
│   │   ├── crossplane.yaml
│   │   └── backstage.yaml
│   └── tenants/
│       ├── team-alpha.yaml
│       └── team-beta.yaml
├── applicationsets/
│   ├── multi-cluster.yaml
│   └── tenant-generator.yaml
├── projects/
│   ├── infrastructure.yaml
│   ├── platform.yaml
│   └── tenants.yaml
├── notifications/
│   ├── configmap.yaml
│   └── templates/
├── rbac/
├── root-app.yaml
└── README.md
```

## Quick Start

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl apply -f root-app.yaml
argocd app list
```

## Application Categories

### Infrastructure (Wave 1)

| Application | Chart | Description |
|-------------|-------|-------------|
| **cert-manager** | jetstack/cert-manager | TLS certificate management |
| **external-dns** | bitnami/external-dns | Automatic DNS records |
| **ingress-nginx** | ingress-nginx | Ingress controller |
| **prometheus-stack** | kube-prometheus-stack | Monitoring and alerting |
| **loki-stack** | grafana/loki-stack | Log aggregation |

### Platform (Wave 2)

| Application | Description |
|-------------|-------------|
| **argocd** | GitOps CD (self-managed) |
| **vault** | Secrets management |
| **crossplane** | Infrastructure self-service |
| **backstage** | Developer portal |

## ApplicationSets

### Multi-Cluster

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: infrastructure
spec:
  generators:
    - clusters:
        selector:
          matchLabels:
            env: production
  template:
    spec:
      source:
        repoURL: https://github.com/org/gitops-repo
        path: 'apps/infrastructure/{{name}}'
      destination:
        server: '{{server}}'
```

## Sync Strategy

| Wave | Category | Description |
|:----:|----------|-------------|
| 1 | Infrastructure | Core cluster services |
| 2 | Platform | Platform tools |
| 3 | Tenants | Application workloads |

```yaml
syncPolicy:
  automated:
    prune: true
    selfHeal: true
  retry:
    limit: 5
    backoff:
      duration: 5s
      factor: 2
      maxDuration: 3m
```

## Notifications

Slack/Teams notifications on sync success/failure via argocd-notifications.

## RBAC

| Role | Scope | Permissions |
|------|-------|-------------|
| **platform-admin** | All projects | Full access |
| **team-admin** | Team project | Sync, override, delete |
| **developer** | Team project | Get, sync |
| **readonly** | All projects | Get only |

## Contributing

1. Fork the repository
2. Add applications or modify sync strategy
3. Test in non-production cluster
4. Submit a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
