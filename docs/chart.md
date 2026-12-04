# Helm Chart & Subchart Usage

The Helm chart under [`deploy/helm/`](../deploy/helm/) deploys the rootless `ghcr.io/joeckr/mysql` container image with Kubernetes Pod Security Standards (`restricted`) defaults, including `readOnlyRootFilesystem: true`, persistent storage, optional schema initialization, and external secret wiring. It is published as an OCI Helm artifact to GitHub Container Registry at `oci://ghcr.io/joeckr/charts/mysql`.

---

## Consuming as a Subchart in `lab-*` Repositories

`lab-*` repositories consume this chart as a Helm dependency in their own `deploy/helm/Chart.yaml`:

```yaml
apiVersion: v2
name: lab-example
version: 0.1.0
dependencies:
  - name: mysql
    version: "0.x.x"
    repository: "oci://ghcr.io/joeckr/charts"
```

Build the chart dependencies:

```bash
helm dependency build deploy/helm/
```

Configure the `mysql` subchart in the parent chart's `values.yaml`:

```yaml
mysql:
  app:
    name: mysql
    db: appdb
    user: appuser
    storageSize: 5Gi
    storageClass: ""
  initSchema:
    enabled: false
  secret:
    create: false
    existingSecret: lab-example-db-secret
    keys:
      password: MYSQL_PASSWORD  # betterleaks:allow
      rootPassword: MYSQL_ROOT_PASSWORD  # betterleaks:allow
```

---

## Secret Management & `existingSecret` Wiring

By default (`secret.create: true` and `secret.existingSecret: ""`), the chart creates an `Opaque` Kubernetes `Secret` named `<app.name>-secret` populated from `secret.data` and injects a `checksum/secret` pod annotation so secret updates trigger a rollout.

For production or GitOps deployments (for example with **External Secrets Operator** or Sealed Secrets), disable chart-managed secret creation and point to an externally managed `Secret`:

```yaml
secret:
  create: false
  existingSecret: my-external-mysql-secret
  keys:
    password: MYSQL_PASSWORD  # betterleaks:allow
    rootPassword: MYSQL_ROOT_PASSWORD  # betterleaks:allow
```

The `Deployment` maps both `MYSQL_PASSWORD` and `MYSQL_ROOT_PASSWORD` via `secretKeyRef` using `secret.existingSecret` (when set) and the key names configured in `secret.keys.password` and `secret.keys.rootPassword`.

---

## Schema Initialization (`initSchema` / `schema.sql`)

MySQL executes scripts found in `/docker-entrypoint-initdb.d/` on first startup when `/var/lib/mysql` is empty:

- **Local Compose:** [`compose.yml`](../compose.yml) bind-mounts [`schema.sql`](../schema.sql) into `/docker-entrypoint-initdb.d/schema.sql:z`.
- **Helm Chart:** Enabled by default (`initSchema.enabled: true`). The chart creates a `ConfigMap` (`mysql-schema`) from [`deploy/helm/config/schema.sql`](../deploy/helm/config/schema.sql) and mounts it at `/docker-entrypoint-initdb.d/schema.sql` using `subPath: schema.sql`. Disable it with `--set initSchema.enabled=false` if no bootstrap schema is needed.

---

## Storage, Persistence & Read-Only Root Filesystem

The chart provisions a `PersistentVolumeClaim` (`mysql-pvc`) and mounts writable runtime paths cleanly so the container runs with `readOnlyRootFilesystem: true`:

| Mount Path | Volume Type | Purpose |
|---|---|---|
| `/var/lib/mysql` | `PersistentVolumeClaim` (`mysql-pvc`) | Persistent MySQL data directory (`MYSQL_DATA_DIR`). |
| `/var/run/mysqld` | `emptyDir` (`mysql-run`) | Runtime directory (`MYSQL_RUN_DIR`) for `mysqld.sock`, `mysqlx.sock`, and `mysqld.pid`. |
| `/var/log/mysql` | `emptyDir` (`mysql-log`) | Runtime log directory (`MYSQL_LOG_DIR`). |
| `/var/lib/mysql-files` | `emptyDir` (`mysql-files`) | Secure file import/export directory (`secure-file-priv` / `MYSQL_FILES_DIR`). |
| `/tmp` | `emptyDir` (`mysql-tmp`) | Temporary files (`mktemp` binlog index during init and internal temp tables). |
| `/docker-entrypoint-initdb.d/schema.sql` | `ConfigMap` (`mysql-schema`, optional) | Mounted read-only when `initSchema.enabled: true`. |

Configure `app.storageClass` if your cluster requires a specific CSI storage provisioner (e.g., `local-path`, `mayastor`, `ceph-block`), or leave it as `""` to use the cluster default `StorageClass`. `app.podSecurityContext.fsGroup: 1031` ensures mounted CSI volumes are writable by the non-root user.

---

## Standalone Installation

Install directly from this repository:

```bash
helm upgrade --install mysql ./deploy/helm \
  --namespace mysql \
  --create-namespace \
  --set secret.data.MYSQL_ROOT_PASSWORD="<your-strong-root-password>" \
  --set secret.data.MYSQL_PASSWORD="<your-strong-user-password>"
```

Or install from GHCR OCI:

```bash
helm upgrade --install mysql oci://ghcr.io/joeckr/charts/mysql \
  --set secret.create=false \
  --set secret.existingSecret=my-mysql-secret
```

---

## Configuration Reference (`deploy/helm/values.yaml`)

| Parameter | Description | Default |
|---|---|---|
| `app.name` | Deployment, container, and Service name | `mysql` |
| `app.replicaCount` | Number of replicas | `1` |
| `app.resources` | Container resource requests and limits | `{ limits: { cpu: 100m, memory: 200Mi } }` |
| `app.image` | Container image repository | `ghcr.io/joeckr/mysql` |
| `app.tag` | Image tag override (defaults to `Chart.appVersion`) | `""` |
| `app.pullPolicy` | Image pull policy | `IfNotPresent` |
| `app.port` | MySQL service and container port | `3306` |
| `app.db` | Default database name (`MYSQL_DATABASE`) | `mysql` |
| `app.user` | Database user account (`MYSQL_USER`) | `mysql` |
| `app.podAnnotations` | Extra annotations merged onto pod template | `{}` |
| `app.storageAccessMode` | PVC access mode | `ReadWriteOnce` |
| `app.storageSize` | PVC storage request | `1Gi` |
| `app.storageClass` | StorageClass name (`""` uses cluster default) | `""` |
| `app.podSecurityContext` | Pod security context (`runAsNonRoot`, `seccompProfile`, `fsGroup`) | `runAsNonRoot: true`, `RuntimeDefault`, `fsGroup: 1031` |
| `app.securityContext` | Container security context (`allowPrivilegeEscalation`, `readOnlyRootFilesystem`, `capabilities`) | `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `drop: [ALL]` |
| `initSchema.enabled` | Mount and execute `schema.sql` on first boot | `true` |
| `secret.create` | Create a Kubernetes `Secret` when `existingSecret` is empty | `true` |
| `secret.existingSecret` | Existing Kubernetes `Secret` name to reference instead of creating one | `""` |
| `secret.keys.password` | Key inside the `Secret` holding `MYSQL_PASSWORD` | `MYSQL_PASSWORD` |
| `secret.keys.rootPassword` | Key inside the `Secret` holding `MYSQL_ROOT_PASSWORD` | `MYSQL_ROOT_PASSWORD` |
| `secret.data.MYSQL_PASSWORD` | User password stored when `secret.create: true` | `changeme` |
| `secret.data.MYSQL_ROOT_PASSWORD` | Root password stored when `secret.create: true` | `really_replaceme` |
