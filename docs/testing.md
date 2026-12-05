# Testing & Validation Process

This repository defines a 3-tier validation workflow (plus an upstream baseline comparison and Trivy security scans) to verify container security, manifest generation, and runtime compatibility from local development through live Kubernetes cluster deployment.

```text
┌─────────────────────────┐     ┌─────────────────────────┐     ┌─────────────────────────┐
│ Tier 1: Local Compose   │ ──> │ Tier 2: Podman Play     │ ──> │ Tier 3: K8s Cluster     │
│ Upstream vs. modified   │     │ Validate K8s manifests  │     │ Live Helm verification  │
│ (compose*.yml)          │     │ (podman play kube)      │     │ (helm install)          │
└─────────────────────────┘     └─────────────────────────┘     └─────────────────────────┘
```

---

## Tier 1: Local Compose Validation (`compose.upstream.yml` & `compose.yml`)

### Upstream Baseline Comparison (`compose.upstream.yml`)

The [`compose.upstream.yml`](../compose.upstream.yml) configuration runs the unmodified upstream image (`mysql:9-oracle`) on port `3307`:

```sh
# Start upstream container
podman compose -f compose.upstream.yml up -d

# Stop upstream container
podman compose -f compose.upstream.yml down
```

Running the unmodified image against a hardened Podman environment surfaces typical gaps:
- Processes attempting to run as `root` (UID 0) or fixed user `mysql` without arbitrary UID support.
- Inability to write to `/var/lib/mysql`, `/var/run/mysqld`, or `/var/lib/mysql-files` without group 0 (`root` group) permissions.
- Inability to perform privileged `chown` operations when capabilities are dropped.

### Modified Image Validation (`compose.yml`)

The [`compose.yml`](../compose.yml) configuration builds and runs the hardened [`Dockerfile`](../Dockerfile):

```sh
# Build and start the modified compliant container
mise run compose
# or: podman compose up -d --build

# View container logs
mise run logs
# or: podman compose logs -f

# Stop modified stack
mise run down
# or: podman compose down
```

**What this verifies:**
- Rootless image build and layer assembly without host root privileges.
- Non-root user execution (`USER 1031`) with GID 0 write permissions across `/var/lib/mysql`, `/var/run/mysqld`, `/var/log/mysql`, `/etc/mysql`, `/docker-entrypoint-initdb.d`, and `/var/lib/mysql-files`.
- Persistent volume storage via `mysql_data` mounted at `/var/lib/mysql`.
- Automatic schema initialization via [`schema.sql`](../schema.sql) mounted at `/docker-entrypoint-initdb.d/schema.sql:z`.

**Default Local Credentials (`compose.yml`):**
- **Port:** `3306`
- **Database:** `mysql`
- **User:** `mysql`
- **Password:** `replaceme` (configured in `compose.yml`)
- **Root Password:** `really_replaceme` (configured in `compose.yml`)

---

## Tier 2: Local Kubernetes Manifest Testing (`mise run play`)

Before deploying to a live Kubernetes cluster, test the rendered Helm chart manifests locally with Podman's `play kube`:

```sh
# Render templates and play Kubernetes manifests locally
mise run play

# Teardown the played pod and resources
mise run play-d
```

**How `mise run play` works:**
1. Runs `mise run helm-t`:
   ```sh
   helm dependency build deploy/helm/
   helm template test deploy/helm/ > rendered.yaml
   ```
2. Runs `podman play kube rendered.yaml --publish-all`:
   - Reads the rendered Kubernetes manifests (`Secret`, `ConfigMap`, `PersistentVolumeClaim`, `Service`, `Deployment`).
   - Applies the pod and container `securityContext` (`runAsNonRoot: true`, `readOnlyRootFilesystem: true`, `capabilities.drop: ["ALL"]`, `RuntimeDefault` seccomp).
   - Mounts `/var/lib/mysql` (PVC), `/var/run/mysqld`, `/var/log/mysql`, `/var/lib/mysql-files`, `/tmp` (`emptyDir`), and `/docker-entrypoint-initdb.d/schema.sql` (`ConfigMap`).
   - Exposes port `3306`.

**Inspecting the local play deployment:**

```sh
podman pod ps
podman ps --filter "pod=mysql"
podman logs -f mysql-pod-mysql
```

---

## Tier 3: Live Kubernetes Cluster Validation (`mise run helm-i`)

### 1. Prerequisites & Configuration

```sh
kubectl config current-context
```

Verify that the target namespace enforces the `restricted` Pod Security Standard:

```sh
kubectl get ns default --show-labels
```

If testing a locally built image, build it with:

```sh
mise run build
```

Review [`deploy/helm/values.yaml`](../deploy/helm/values.yaml) for `app.storageClass` (leave `""` for the cluster default) and `app.podSecurityContext.fsGroup: 1031`.

### 2. Lint, Render & Install

```sh
mise run helm-l
mise run helm-t
mise run helm-i
# or: helm install test deploy/helm/
```

### 3. Verify PSS Compliance & Database Health

```sh
kubectl get pods -l app=mysql
kubectl describe pod -l app=mysql
kubectl logs -l app=mysql -f
```

> [!TIP]
> If your namespace enforces the `restricted` Pod Security Standard and any non-compliant setting is introduced, `kubectl describe pod` will show warning events from the `pod-security` admission controller.

Verify persistent storage, socket creation, and database connectivity:

```sh
kubectl exec -it deployment/mysql -- ls -la /var/lib/mysql /var/run/mysqld
kubectl exec -it deployment/mysql -- mysql -u mysql -p -e "SHOW DATABASES;"
kubectl port-forward svc/mysql 3306:3306
```

### 4. Uninstall

```sh
mise run helm-u
# or: helm uninstall test
```

---

## Security & Static Scans

Run repository hooks, IaC misconfiguration checks, and container image vulnerability scans locally:

```sh
# Run all hk checks (hadolint, shellcheck, actionlint, zizmor, yamllint, helm-lint, trivy-config, betterleaks)
mise run hk

# Scan deploy/ manifests for CRITICAL/HIGH misconfigurations
mise run trivy-config

# Build and scan the container image with Trivy
mise run trivy-i

# Scan repository filesystem with Trivy
mise run trivy-fs
```
