# MVP: Kubernetes Dev Sandbox on k3d

## Goal

The goal of this MVP is to test the concept of a development sandbox in Kubernetes locally:

- one sandbox runs in its own namespace,
- PostgreSQL runs as a separate `StatefulSet` in the same namespace,
- the preview application runs in the `app` container,
- an interactive shell with Codex CLI preinstalled runs in the `shell` container,
- the editor runs in the `code-server` container,
- all three containers share a single `/workspace` volume,
- the React/Vite application runs from the shared directory,
- local testing is done through `kubectl port-forward`,
- without Ingress, cert-manager, domains, or production automation.

This is not a production runtime yet. It is a POC to verify whether the `Pod + shared PVC + app + shell + code-server` model works correctly.

---

## Target MVP Model

```txt
k3d cluster
  └── namespace: sandbox-demo
        ├── PVC: sandbox-workspace
        ├── ConfigMap: bootstrap script
        ├── Pod: sandbox
        │     ├── container: app
        │     │     └── runs the Vite dev server at /workspace/app
        │     ├── container: shell
        │     │     └── keeps an interactive runtime for `kubectl exec`
        │     └── container: code-server
        │           └── exposes VS Code in the browser
        └── Services
              ├── app-service
              └── code-server-service
```

---

## Assumptions

To start, we create one manual sandbox:

```txt
namespace: sandbox-demo
workspace path: /workspace/app
app port: 5173
code-server port: 8080
```

Local access:

```bash
kubectl -n sandbox-demo port-forward svc/app-service 5173:5173
kubectl -n sandbox-demo port-forward svc/code-server-service 8080:8080
```

Then:

```txt
React preview: http://localhost:5173
code-server:   http://localhost:8080
```

---

## Local Requirements

Installed:

```bash
docker
kubectl
k3d
```

Optional:

```bash
k9s
```

### Additional Local Image for the `shell` Sidecar

The `shell` container uses its own Docker image so that `codex` is available immediately after entering the container.

Build the image:

```bash
docker build -t sandbox-shell:dev -f images/shell/Dockerfile .
```

Import it into the k3d cluster:

```bash
k3d image import sandbox-shell:dev -c sandbox-dev
```

Inside the image, Codex CLI is installed from the official npm package:

```bash
npm install -g @openai/codex
```

---

## Step 1: Create a Local k3d Cluster

```bash
k3d cluster create sandbox-dev \
  --agents 1 \
  --servers 1
```

Verify:

```bash
kubectl cluster-info
kubectl get nodes
```

---

## Step 2: Repository Directory Structure

Proposed structure:

```txt
sandbox-mvp/
  images/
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

---

## Step 3: Kubernetes Manifests

### `k8s/namespace.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: sandbox-demo
  labels:
    app.kubernetes.io/name: sandbox-demo
    sandbox.openmercato.dev/type: dev
```

---

### `k8s/pvc.yaml`

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: sandbox-workspace
  namespace: sandbox-demo
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
```

---

### `k8s/configmap-bootstrap.yaml`

This ConfigMap contains a simple startup script for the `app` container.

The script:

1. checks whether `/workspace/app/package.json` exists,
2. if it does not exist, creates a simple Vite + React app,
3. installs dependencies,
4. starts the dev server on `0.0.0.0:5173`.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: sandbox-bootstrap
  namespace: sandbox-demo
data:
  start-app.sh: |
    #!/bin/sh
    set -eu

    WORKSPACE_DIR="/workspace/app"

    echo "[sandbox] Preparing workspace at ${WORKSPACE_DIR}"
    mkdir -p "${WORKSPACE_DIR}"
    cd "${WORKSPACE_DIR}"

    if [ ! -f package.json ]; then
      echo "[sandbox] package.json not found. Creating minimal Vite React app..."

      cat > package.json <<'EOF'
    {
      "scripts": {
        "dev": "vite --host 0.0.0.0"
      },
      "dependencies": {
        "@vitejs/plugin-react": "latest",
        "vite": "latest",
        "react": "latest",
        "react-dom": "latest",
        "lucide-react": "latest"
      },
      "devDependencies": {}
    }
    EOF

      cat > index.html <<'EOF'
    <!doctype html>
    <html lang="en">
      <head>
        <meta charset="UTF-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1.0" />
        <title>Sandbox Preview</title>
      </head>
      <body>
        <div id="root"></div>
        <script type="module" src="/src/App.jsx"></script>
      </body>
    </html>
    EOF

      mkdir -p src

      cat > src/App.jsx <<'EOF'
    import React from "react";
    import { createRoot } from "react-dom/client";

    function App() {
      return (
        <main style={{
          minHeight: "100vh",
          display: "flex",
          alignItems: "center",
          justifyContent: "center",
          fontFamily: "system-ui, sans-serif",
          background: "#0f172a",
          color: "white"
        }}>
          <section style={{
            maxWidth: 720,
            padding: 32,
            borderRadius: 24,
            background: "#111827",
            boxShadow: "0 20px 60px rgba(0,0,0,0.35)"
          }}>
            <p style={{ color: "#38bdf8", fontWeight: 700 }}>
              OpenMercato Sandbox MVP
            </p>
            <h1 style={{ fontSize: 42, margin: "12px 0" }}>
              React preview runs from a Kubernetes Pod.
            </h1>
            <p style={{ fontSize: 18, lineHeight: 1.6, color: "#cbd5e1" }}>
              This view is served from the app container. The application code lives
              on the shared volume and can be edited through code-server.
            </p>
          </section>
        </main>
      );
    }

    createRoot(document.getElementById("root")).render(<App />);
    EOF
    fi

    echo "[sandbox] Installing dependencies..."
    npm install

    echo "[sandbox] Starting Vite dev server..."
    npm run dev
```

---

### `k8s/pod.yaml`

This Pod has three containers:

- `app` — runs the React/Vite dev server,
- `shell` — keeps a separate sidecar for interactive work through `kubectl exec` and already has Codex CLI installed,
- `code-server` — provides browser-based VS Code with access to `/workspace/app`.

All of them mount the same PVC.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sandbox
  namespace: sandbox-demo
  labels:
    app: sandbox
spec:
  restartPolicy: Always
  securityContext:
    fsGroup: 1000

  volumes:
    - name: workspace
      persistentVolumeClaim:
        claimName: sandbox-workspace

    - name: bootstrap
      configMap:
        name: sandbox-bootstrap
        defaultMode: 0755

  containers:
    - name: app
      image: node:22-alpine
      workingDir: /workspace/app
      command:
        - /bin/sh
        - /bootstrap/start-app.sh
      ports:
        - name: app
          containerPort: 5173
      volumeMounts:
        - name: workspace
          mountPath: /workspace
        - name: bootstrap
          mountPath: /bootstrap
      resources:
        requests:
          cpu: 250m
          memory: 512Mi
        limits:
          cpu: "1"
          memory: 1Gi

    - name: shell
      image: sandbox-shell:dev
      imagePullPolicy: IfNotPresent
      workingDir: /workspace/app
      env:
        - name: HOME
          value: /workspace/.home/shell
        - name: NPM_CONFIG_CACHE
          value: /workspace/.home/shell/.npm
      command:
        - /bin/bash
        - -lc
        - |
          mkdir -p "${HOME}"
          echo "[sandbox] Shell sidecar ready."
          echo "[sandbox] Codex CLI version: $(codex --version)"
          exec sleep infinity
      volumeMounts:
        - name: workspace
          mountPath: /workspace
      resources:
        requests:
          cpu: 50m
          memory: 128Mi
        limits:
          cpu: 500m
          memory: 512Mi

    - name: code-server
      image: codercom/code-server:latest
      args:
        - --bind-addr
        - 0.0.0.0:8080
        - --auth
        - none
        - /workspace/app
      ports:
        - name: code
          containerPort: 8080
      volumeMounts:
        - name: workspace
          mountPath: /workspace
      resources:
        requests:
          cpu: 250m
          memory: 512Mi
        limits:
          cpu: "1"
          memory: 1Gi
```

Note: `--auth none` is only for the local MVP. Do not use this in a public environment.

You can enter the shell sidecar with:

```bash
kubectl -n sandbox-demo exec -it pod/sandbox -c shell -- bash
kubectl -n sandbox-demo exec -it pod/sandbox -c shell -- codex --version
```

---

### `k8s/services.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: app-service
  namespace: sandbox-demo
spec:
  selector:
    app: sandbox
  ports:
    - name: http
      port: 5173
      targetPort: 5173
---
apiVersion: v1
kind: Service
metadata:
  name: code-server-service
  namespace: sandbox-demo
spec:
  selector:
    app: sandbox
  ports:
    - name: http
      port: 8080
      targetPort: 8080
```

---

### `k8s/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - namespace.yaml
  - pvc.yaml
  - configmap-bootstrap.yaml
  - pod.yaml
  - services.yaml
```

---

## Step 4: Deploy to k3d

From the `sandbox-mvp` directory:

```bash
kubectl apply -k k8s
```

Verify:

```bash
kubectl -n sandbox-demo get all
kubectl -n sandbox-demo get pvc
kubectl -n sandbox-demo logs pod/sandbox -c app -f
```

---

## Step 5: Port-Forward the Preview Application

```bash
kubectl -n sandbox-demo port-forward svc/app-service 5173:5173
```

Open in the browser:

```txt
http://localhost:5173
```

---

## Step 6: Port-Forward code-server

In a second terminal:

```bash
kubectl -n sandbox-demo port-forward svc/code-server-service 8080:8080
```

Open in the browser:

```txt
http://localhost:8080
```

The editor should open with the directory:

```txt
/workspace/app
```

Change the text in `src/App.jsx`.

After saving the file, Vite should hot reload the preview application.

---

## Step 7: Test the Shared Volume

Verify from the `app` container:

```bash
kubectl -n sandbox-demo exec -it pod/sandbox -c app -- sh
ls -la /workspace/app
```

Verify from the `code-server` container:

```bash
kubectl -n sandbox-demo exec -it pod/sandbox -c code-server -- sh
ls -la /workspace/app
```

Both containers should see the same files.

---

## Step 8: Stop the Sandbox Without Deleting Data

For this MVP, we use a Pod, so there is no `scale to 0`.

You can simulate a stop by deleting the Pod:

```bash
kubectl -n sandbox-demo delete pod sandbox
```

Because this is a plain Pod, Kubernetes will not recreate it automatically. The PVC will remain.

To start it again:

```bash
kubectl apply -f k8s/pod.yaml
```

The data on the PVC should still be there.

Verify:

```bash
kubectl -n sandbox-demo get pvc
kubectl -n sandbox-demo logs pod/sandbox -c app -f
```

---

## Better Stop/Start Version: Deployment Instead of Pod

If we want to test real `sleep/resume`, it is worth replacing the Pod with a Deployment in the next step.

Then:

```bash
kubectl -n sandbox-demo scale deployment sandbox --replicas=0
```

means sleep, and:

```bash
kubectl -n sandbox-demo scale deployment sandbox --replicas=1
```

means resume.

For the first MVP, a plain Pod is simpler, but a Deployment reflects the real sandbox lifecycle better.

---

## Step 9: Delete the Sandbox Together With Its Data

The simplest way:

```bash
kubectl delete namespace sandbox-demo
```

This removes:

```txt
Pod
Services
PVC
ConfigMap
Namespace
```

In local k3d, the PVC data should also disappear together with the namespace.

---

## Things Codex Should Implement

### 1. Create the Directory Structure

```txt
sandbox-mvp/
  images/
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

### 2. Add the Manifests From This Document

All manifests should work with:

```bash
kubectl apply -k k8s
```

### 3. Add a README With Startup Instructions

The README should contain:

```bash
k3d cluster create sandbox-dev --agents 1 --servers 1
kubectl apply -k k8s
kubectl -n sandbox-demo port-forward svc/app-service 5173:5173
kubectl -n sandbox-demo port-forward svc/code-server-service 8080:8080
```

### 4. Verify That Hot Reload Works

Test scenario:

```txt
1. Open http://localhost:5173
2. Open http://localhost:8080
3. Change text in src/App.jsx in code-server
4. Save the file
5. Verify that the preview at localhost:5173 updates automatically
```

### 5. Verify That the PVC Works

Test scenario:

```txt
1. Change a file through code-server
2. Delete the Pod
3. Recreate the Pod
4. Verify that the change still exists
```

---

## Next Step After the MVP

After confirming that the MVP works, the next steps are:

1. Replace the `Pod` with a `Deployment`.
2. Add a `runtime-sidecar`.
3. Add a simple backend/control plane that creates namespaces and manifests dynamically.
4. Add a sandbox template for a specific repository.
5. Add code-server authentication.
6. Add users and limits.
7. Add sleep/resume/delete.
8. Add Ingress for real browser access.
9. Add NetworkPolicy and ResourceQuota.
10. Add support for an AI agent/Codex as a separate container or a tool available in the code-server terminal.

---

## Important Security Notes

This MVP is local and intentionally simplified.

It must not be moved 1:1 to a public server, because:

- code-server runs with `--auth none`,
- there is no NetworkPolicy,
- there is no ResourceQuota on the namespace,
- there is no user control,
- there is no HTTP access isolation,
- containers have access to the shared workspace without security policies.

A production version must have at least:

```txt
auth in front of code-server
namespace per sandbox
ResourceQuota
LimitRange
NetworkPolicy
restricted ServiceAccount
TTL cleanup
separate secrets per sandbox
```

---

## Architecture Decision for the MVP

To start, we choose:

```txt
one namespace
one PVC
one Pod
two user-facing interfaces and one runtime sidecar: app + shell + code-server
two Services
no Ingress
local port-forwarding
```

This is the simplest test of the mechanism that answers the question:

> Is it possible to have a dev preview and a browser-based editor working on the same files in Kubernetes?

The answer after this MVP should be binary: yes or no.
