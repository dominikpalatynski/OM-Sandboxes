# Kubernetes Dev Sandbox MVP on k3d

This repository contains a local POC for a Kubernetes-based development sandbox running on `k3d`.

The MVP uses:

- one namespace: `sandbox-demo`,
- one shared PVC mounted into three containers,
- one PostgreSQL instance running as a separate `StatefulSet`,
- one `initContainer` that copies a prebuilt Open Mercato workspace seed into the PVC,
- one `app` container running Open Mercato from `/workspace/app`,
- one `shell` container with Codex CLI kept alive for interactive `kubectl exec` sessions,
- one `code-server` container exposing VS Code in the browser,
- local access via `kubectl port-forward`.

This is intentionally a local-only setup. It does not include Ingress, TLS, domains, or production automation.

## Prerequisites

Required tools:

- `docker`
- `kubectl`
- `k3d`

Optional:

- `k9s`

## Build Images

The sandbox uses two local images:

- `sandbox-shell:dev` for the `shell` sidecar with Codex CLI preinstalled,
- `sandbox-open-mercato-seed:dev` as a prebuilt Open Mercato workspace seed.

Build it from the repository root:

```bash
docker build -t sandbox-shell:dev -f images/shell/Dockerfile .
docker build -t sandbox-open-mercato-seed:dev -f images/open-mercato-seed/Dockerfile .
```

If you are using the `sandbox-dev` k3d cluster from this README, import the image into the cluster:

```bash
k3d image import sandbox-shell:dev -c sandbox-dev
k3d image import sandbox-open-mercato-seed:dev -c sandbox-dev
```

The image installs Codex CLI with the official npm package:

```bash
npm install -g @openai/codex
```

## Cluster Setup

Create a local cluster:

```bash
k3d cluster create sandbox-dev \
  --agents 1 \
  --servers 1
```

Verify the cluster:

```bash
kubectl cluster-info
kubectl get nodes
```

## Deploy

Apply the manifests from the repository root:

```bash
kubectl apply -k k8s
```

Check the resources:

```bash
kubectl -n sandbox-demo get all
kubectl -n sandbox-demo get pvc
kubectl -n sandbox-demo get secret postgres-credentials
kubectl -n sandbox-demo logs pod/sandbox -c seed-workspace
kubectl -n sandbox-demo logs pod/sandbox -c app -f
kubectl -n sandbox-demo logs statefulset/postgres
```

The default seed source is a prebuilt image containing the `open-mercato` repository, installed dependencies, built workspace packages, and generated artifacts. The init container copies that workspace into the PVC only on first start or when the seed signature changes. Later pod restarts reuse the same PVC contents instead of resetting your workspace.

This speeds up pod startup substantially. The sandbox runtime now starts from `mercato server dev`, so it can reuse prebuilt packages and generated artifacts instead of paying the full `yarn dev` wrapper cost on every pod start.

## Runtime Mode Toggle

The runtime mode is selected in [k8s/configmap-bootstrap.yaml](k8s/configmap-bootstrap.yaml):

```yaml
data:
  app-runtime-mode: dev
```

Supported values:

- `dev` starts Open Mercato with `mercato server dev`
- `prod` runs `yarn build:app` during bootstrap and then starts Open Mercato with `mercato server start`

After changing the mode, recreate the pod so the `bootstrap-open-mercato` init container picks up the new value:

```bash
kubectl apply -k k8s
kubectl -n sandbox-demo delete pod sandbox
kubectl apply -k k8s
```

## POC Status

As of May 9, 2026, direct `yarn dev` is not a stable runtime mode for this sandbox POC.

Observed behavior:

- `yarn dev` repeatedly drives the pod to the memory limit and gets the `app` container killed by Kubernetes
- the latest reproduced failure happened with a memory limit of `8Gi`
- the container ended with `Reason: OOMKilled` and `Exit Code: 137`
- one observed crash window was `Started: Sat, 09 May 2026 09:06:32 +0200` and `Finished: Sat, 09 May 2026 09:08:19 +0200`

Because of that, the default sandbox flow should use:

- `dev` mode for `mercato server dev`
- `prod` mode for production-style startup after `yarn build:app`

## Access

Preview app:

```bash
kubectl -n sandbox-demo port-forward svc/app-service 3000:3000
```

Open [http://localhost:3000](http://localhost:3000).

Code server:

```bash
kubectl -n sandbox-demo port-forward svc/code-server-service 8080:8080
```

Open [http://localhost:8080](http://localhost:8080).

The editor should open the shared workspace at `/workspace/app`. Changes in the Open Mercato app should hot-reload through the dev runtime.

`code-server` runs with `--auth none` in this MVP. Keep it local-only.

Shell sidecar:

```bash
kubectl -n sandbox-demo exec -it pod/sandbox -c shell -- bash
```

The shell container mounts the same `/workspace/app` directory as `app` and `code-server`, so you can run `npm`, `git`, and other CLI commands against the same files without entering the preview container.

Codex stores its config under `HOME=/workspace/.home/shell`, so the CLI configuration and login state can survive pod restarts as long as the PVC stays attached.

Check that Codex is available:

```bash
kubectl -n sandbox-demo exec -it pod/sandbox -c shell -- codex --version
```

Check that the app and shell received the database connection string:

```bash
kubectl -n sandbox-demo exec -it pod/sandbox -c shell -- printenv DATABASE_URL
kubectl -n sandbox-demo exec -it pod/sandbox -c app -- printenv DATABASE_URL
```

PostgreSQL:

```bash
kubectl -n sandbox-demo exec -it postgres-0 -- sh
psql -U sandbox -d sandbox
```

The default developer credentials are stored in the `postgres-credentials` Secret. For this MVP, `DATABASE_URL` is injected into both `app` and `shell`.

## Shared Volume Check

From the `app` container:

```bash
kubectl -n sandbox-demo exec -it pod/sandbox -c app -- sh
ls -la /workspace/app
```

From the `code-server` container:

```bash
kubectl -n sandbox-demo exec -it pod/sandbox -c code-server -- sh
ls -la /workspace/app
```

From the `shell` container:

```bash
kubectl -n sandbox-demo exec -it pod/sandbox -c shell -- bash
ls -la /workspace/app
```

All three containers should see the same files.

## Database Test Flow

Use the Postgres container itself for database checks:

```bash
kubectl -n sandbox-demo exec -it postgres-0 -- psql -U sandbox -d sandbox
```

Inside `psql`, create a simple table and row:

```sql
create table if not exists healthcheck (
  id serial primary key,
  note text not null
);
insert into healthcheck (note) values ('sandbox works');
select * from healthcheck;
```

Then verify persistence:

```bash
kubectl -n sandbox-demo delete pod sandbox
kubectl apply -f k8s/pod.yaml
kubectl -n sandbox-demo exec -it postgres-0 -- psql -U sandbox -d sandbox -c "select * from healthcheck;"
```

The `sandbox` Pod can restart independently, while the Postgres `StatefulSet` keeps its own data on a separate PVC.

## Stop And Resume

For this MVP the runtime is a plain `Pod`, so there is no `scale to 0`.

To stop it without deleting the PVC:

```bash
kubectl -n sandbox-demo delete pod sandbox
```

To start it again:

```bash
kubectl apply -f k8s/pod.yaml
```

The workspace data stored on the PVC should remain intact.

To force a fresh seed from the seed image, delete the PVC or remove `/workspace/app` and `/workspace/.seed-source` from the volume before recreating the pod.

## Repository Layout

```txt
sandbox-mvp/
  images/
    open-mercato-seed/
      Dockerfile
    shell/
      Dockerfile
  k8s/
    namespace.yaml
    pvc.yaml
    configmap-bootstrap.yaml
    postgres-secret.yaml
    postgres-service.yaml
    postgres-statefulset.yaml
    pod.yaml
    services.yaml
    kustomization.yaml
  README.md
```
