# TradedByDesign Kustomize manifests

The repository is organised service-first: all nine workloads are visible immediately at the repository root. Each service owns its base manifests and its development, staging, and production overlays. The root `overlays/` directory composes the matching overlay from each service into one deployable environment.

## Repository layout

```text
kustomize/
├── macro-service/
│   ├── base/{deployment.yaml,service.yaml,kustomization.yaml}
│   └── overlays/{development,staging,production}/kustomization.yaml
├── centralbank-service/   # same structure
├── cot-service/           # same structure
├── gemini-service/        # same structure
├── scoring-service/       # same structure
├── events-service/        # same structure
├── journal-service/       # same structure
├── identity-service/      # same structure
├── frontend/              # same structure; no Dapr sidecar
├── overlays/
│   ├── development/kustomization.yaml
│   ├── staging/kustomization.yaml
│   └── production/kustomization.yaml
└── kustomization.yaml
```

## How composition works

- Each `<service>/base` contains only that service's Deployment and Service.
- Each `<service>/overlays/<environment>` points to its own base and applies the environment namespace, image tag, and replica count.
- The root `overlays/<environment>` combines all nine service overlays for that environment.
- The root `kustomization.yaml` defaults to development.

## Dapr sidecars

All eight backend Deployment pod templates retain Dapr injection annotations under `spec.template.metadata.annotations`, including `dapr.io/enabled`, the matching `dapr.io/app-id`, `dapr.io/app-port`, and logging/tracing configuration. The frontend is not Dapr-enabled.

## Build and apply

Run from the repository root (the directory containing this `kustomize/` folder):

```bash
kubectl kustomize kustomize
kubectl kustomize kustomize/overlays/development
kubectl kustomize kustomize/overlays/staging
kubectl kustomize kustomize/overlays/production
```

Apply exactly one environment at a time:

```bash
kubectl apply -k kustomize/overlays/development
```

Change the final path to `staging` or `production` as appropriate. The root build is an alias for development.

## Runtime prerequisites

The cluster must already have the Dapr runtime installed for backend sidecar injection. The referenced ConfigMap (`tbd-runtime-config`) and Secret (`tbd-service-secrets`) must exist in the target environment namespace with the keys required by the respective Deployments. This repository does not create credentials, databases, or cluster-level controllers.

## Initial environment values

| Environment | Namespace | Image tag | Replicas per service |
|---|---|---|---:|
| Development | `tradedbydesign-dev` | `dev` | 1 |
| Staging | `tradedbydesign-staging` | `staging` | 2 |
| Production | `tradedbydesign-production` | `production` | 3 |

These replica counts and image tags are starting defaults; adjust them to match the registry and capacity policy before deployment.
