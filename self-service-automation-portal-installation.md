# Self-Service Automation Portal (SSAP) Installation Guide

Complete guide for installing Red Hat Ansible Automation Platform Self-Service Automation Portal on OpenShift.

## Table of Contents
- [Prerequisites](#prerequisites)
- [AAP Configuration](#aap-configuration)
- [OpenShift/Kubernetes Setup](#openshiftkubernetes-setup)
- [Helm Installation](#helm-installation)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)

---

## Prerequisites

- Red Hat Ansible Automation Platform (AAP) 2.5 instance running and accessible
- OpenShift/Kubernetes cluster with sufficient resources
- Helm 3.x installed
- kubectl/oc CLI configured with cluster admin access
- Self-Service Automation Portal plugins tar.gz file (`self-service-automation-portal-plugins-2.1.1.tar.gz`)

---

## AAP Configuration

### 1. Create OAuth Application in AAP

1. Log in to your AAP instance
2. Navigate to **Access Management** → **Applications**
3. Click **Add application**
4. Configure the application:
   - **Name**: `rhaap-portal` (or any descriptive name)
   - **Organization**: Select your organization (e.g., `Default`)
   - **Authorization grant type**: **Authorization code**
   - **Client type**: **Confidential**
   - **Redirect URIs**:
     ```
     https://<SSAP_ROUTE>/api/auth/rhaap/handler/frame
     ```
     Example: `https://ssap-my-namespace.apps.cluster.example.com/api/auth/rhaap/handler/frame`
5. Click **Save**
6. **Copy and save the following values** (you won't see the secret again):
   - **Client ID** (e.g., `w0y3F3TTYrnlBkwOYdHcmNw1KS5aKlYWqNspxvf6`)
   - **Client Secret** (e.g., `xbpn9KMMcCMQMcO2TVQCxJwTjUN3JBE9RQYOyAN0aII6umL7RxlBt5nKfM7pW1DKznqAoNMnMt0j3DO2Cx48AWuDLinqnMgWuMgGPtlADmOuTNnEuqlfZSK0OymkpJkd`)

### 2. Create Personal Access Token (PAT) in AAP

1. Log in to AAP
2. Navigate to **Access Management** → **Users**
3. Select your user
4. Click on the **Tokens** tab
5. Click **Add token**
6. Configure the token:
   - **Description**: `SSAP Integration Token`
   - **Scope**: **Write** (provides both read and write permissions)
7. Click **Save**
8. **Copy and save the token** (you won't see it again):
   - **Token** (e.g., `pjQvjuOjKXxjaOJdcKKxAVEFvNLoch`)

---

## OpenShift/Kubernetes Setup

### 1. Create Namespace

```bash
kubectl create namespace <NAMESPACE>
```

Example:
```bash
kubectl create namespace my-ssp
```

### 2. Extract Plugin Files

Extract the plugin tar.gz file:

```bash
mkdir -p ssp-plugins
tar -xzf self-service-automation-portal-plugins-2.1.1.tar.gz -C ssp-plugins/
```

This will extract 4 plugin files:
- `ansible-backstage-plugin-auth-backend-module-rhaap-provider-dynamic-2.1.1.tgz`
- `ansible-backstage-plugin-catalog-backend-module-rhaap-dynamic-2.1.1.tgz`
- `ansible-plugin-backstage-self-service-dynamic-2.1.1.tgz`
- `ansible-plugin-scaffolder-backend-module-backstage-rhaap-dynamic-2.1.1.tgz`

### 3. Create PersistentVolumeClaim for Plugins

Create file: `plugin-pvc.yaml`

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: custom-plugins-pvc
  namespace: <NAMESPACE>
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

Apply:
```bash
kubectl apply -f plugin-pvc.yaml
```

### 4. Upload Plugins to PVC

Create file: `plugin-uploader-pod.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: plugin-uploader
  namespace: <NAMESPACE>
spec:
  containers:
  - name: uploader
    image: registry.redhat.io/ubi9/ubi:latest
    command: ["/bin/bash", "-c", "sleep infinity"]
    volumeMounts:
    - name: plugins
      mountPath: /plugins
  volumes:
  - name: plugins
    persistentVolumeClaim:
      claimName: custom-plugins-pvc
```

Apply and upload plugins:
```bash
kubectl apply -f plugin-uploader-pod.yaml
kubectl wait --for=condition=Ready pod/plugin-uploader -n <NAMESPACE> --timeout=60s

# Copy all plugin files
kubectl cp ssp-plugins/ansible-backstage-plugin-auth-backend-module-rhaap-provider-dynamic-2.1.1.tgz <NAMESPACE>/plugin-uploader:/plugins/
kubectl cp ssp-plugins/ansible-backstage-plugin-catalog-backend-module-rhaap-dynamic-2.1.1.tgz <NAMESPACE>/plugin-uploader:/plugins/
kubectl cp ssp-plugins/ansible-plugin-backstage-self-service-dynamic-2.1.1.tgz <NAMESPACE>/plugin-uploader:/plugins/
kubectl cp ssp-plugins/ansible-plugin-scaffolder-backend-module-backstage-rhaap-dynamic-2.1.1.tgz <NAMESPACE>/plugin-uploader:/plugins/

# Verify files
kubectl exec -n <NAMESPACE> plugin-uploader -- ls -lh /plugins/
```

### 5. Create HTTP Server for Plugins

Create file: `plugin-http-server.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: plugin-http-server
  namespace: <NAMESPACE>
  labels:
    app: plugin-http-server
spec:
  containers:
  - name: http-server
    image: registry.redhat.io/ubi9/python-311:latest
    command:
      - python3
      - -m
      - http.server
      - "8080"
    workingDir: /plugins
    ports:
    - containerPort: 8080
      name: http
    volumeMounts:
    - name: plugins
      mountPath: /plugins
  volumes:
  - name: plugins
    persistentVolumeClaim:
      claimName: custom-plugins-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: plugin-registry
  namespace: <NAMESPACE>
spec:
  selector:
    app: plugin-http-server
  ports:
  - port: 8080
    targetPort: 8080
    name: http
```

Apply:
```bash
kubectl apply -f plugin-http-server.yaml
```

### 6. Create Dynamic Plugins ConfigMap

Create file: `dynamic-plugins-rhaap.yaml`

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: dynamic-plugins-rhaap
  namespace: <NAMESPACE>
data:
  dynamic-plugins.yaml: |
    includes:
      - dynamic-plugins.default.yaml
    plugins:
      - package: http://plugin-registry:8080/ansible-backstage-plugin-auth-backend-module-rhaap-provider-dynamic-2.1.1.tgz
        disabled: false
        integrity: sha512-JJP1fCX+z8tStb9WCctuY5vTxWI4kaG2eduEK3wMMg7NXodo2snCVyWd3CH5Kf5kcsTza6q50dpRwwER1Cg8kg==
      - package: http://plugin-registry:8080/ansible-backstage-plugin-catalog-backend-module-rhaap-dynamic-2.1.1.tgz
        disabled: false
        integrity: sha512-JkR79YuPqx+/0wZWFPWdzoUzNzm0hqXR53DNdWNh6so/oBA3+yYqQM7onp9N/StJCpXZXpMoWUGxot7C1cnRJA==
      - package: http://plugin-registry:8080/ansible-plugin-backstage-self-service-dynamic-2.1.1.tgz
        disabled: false
        integrity: sha512-ta8GLVlUsOYyUMccjocom1R308hrCBqjIDUO2oPmjO6GjhIWL6pbgxSQjDder7Al4hbK+mwW/wfFPAGyGaiyUA==
      - package: http://plugin-registry:8080/ansible-plugin-scaffolder-backend-module-backstage-rhaap-dynamic-2.1.1.tgz
        disabled: false
        integrity: sha512-0V3LJ5IFfMmsHUcybP9oA7YU8WheoVyrmE9YTyEiv4MDzg2wXFZODmqKDoPDm6Yp3+OWDbSaAP0obeogg0XVSA==
```

Apply:
```bash
kubectl apply -f dynamic-plugins-rhaap.yaml
```

### 7. Create Secrets

Create file: `secrets-rhaap-portal.yaml`

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: secrets-rhaap-portal
  namespace: <NAMESPACE>
type: Opaque
stringData:
  ANSIBLE_CLIENT_ID: "<AAP_OAUTH_CLIENT_ID>"
  ANSIBLE_CLIENT_SECRET: "<AAP_OAUTH_CLIENT_SECRET>"
  ANSIBLE_TOKEN: "<AAP_API_TOKEN>"
```

**Replace the placeholders:**
- `<AAP_OAUTH_CLIENT_ID>`: OAuth Client ID from AAP (e.g., `w0y3F3TTYrnlBkwOYdHcmNw1KS5aKlYWqNspxvf6`)
- `<AAP_OAUTH_CLIENT_SECRET>`: OAuth Client Secret from AAP
- `<AAP_API_TOKEN>`: Personal Access Token from AAP (e.g., `pjQvjuOjKXxjaOJdcKKxAVEFvNLoch`)

Apply:
```bash
kubectl apply -f secrets-rhaap-portal.yaml
```

Or create directly with kubectl:
```bash
kubectl create secret generic secrets-rhaap-portal -n <NAMESPACE> \
  --from-literal=ANSIBLE_CLIENT_ID=<AAP_OAUTH_CLIENT_ID> \
  --from-literal=ANSIBLE_CLIENT_SECRET=<AAP_OAUTH_CLIENT_SECRET> \
  --from-literal=ANSIBLE_TOKEN=<AAP_API_TOKEN>
```

---

## Helm Installation

### 1. Add Helm Repository

```bash
helm repo add openshift-helm-charts https://charts.openshift.io/
helm repo update
```

### 2. Create Helm Values File

Create file: `ssap-values.yaml`

```yaml
redhat-developer-hub:
  nameOverride: ssap
  global:
    clusterRouterBase: <CLUSTER_ROUTER_BASE>
    imageTagInfo: "2.1"
    pluginMode: tarball
  upstream:
    nameOverride: ssap
    backstage:
      extraEnvVars:
        - name: BACKEND_SECRET
          valueFrom:
            secretKeyRef:
              key: backend-secret
              name: '{{ include "janus-idp.backend-secret-name" $ }}'
        - name: POSTGRESQL_ADMIN_PASSWORD
          valueFrom:
            secretKeyRef:
              key: postgres-password
              name: '{{- include "janus-idp.postgresql.secretName" . }}'
        - name: ENABLE_AUTH_PROVIDER_MODULE_OVERRIDE
          value: 'true'
        - name: ANSIBLE_PLATFORM_URL
          value: "<AAP_URL>"
        - name: ANSIBLE_CLIENT_ID
          valueFrom:
            secretKeyRef:
              name: secrets-rhaap-portal
              key: ANSIBLE_CLIENT_ID
        - name: ANSIBLE_CLIENT_SECRET
          valueFrom:
            secretKeyRef:
              name: secrets-rhaap-portal
              key: ANSIBLE_CLIENT_SECRET
        - name: ANSIBLE_TOKEN
          valueFrom:
            secretKeyRef:
              name: secrets-rhaap-portal
              key: ANSIBLE_TOKEN
        - name: NODE_TLS_REJECT_UNAUTHORIZED
          value: "0"
      appConfig:
        app:
          title: Self-Service Automation Portal
          baseUrl: https://<SSAP_ROUTE>
        backend:
          baseUrl: https://<SSAP_ROUTE>
        ansible:
          platformUrl: ${ANSIBLE_PLATFORM_URL}
          clientId: ${ANSIBLE_CLIENT_ID}
          clientSecret: ${ANSIBLE_CLIENT_SECRET}
          token: ${ANSIBLE_TOKEN}
          rhaap:
            baseUrl: ${ANSIBLE_PLATFORM_URL}
            token: ${ANSIBLE_TOKEN}
            checkSSL: false
        auth:
          environment: production
          providers:
            rhaap:
              production:
                clientId: ${ANSIBLE_CLIENT_ID}
                clientSecret: ${ANSIBLE_CLIENT_SECRET}
                host: ${ANSIBLE_PLATFORM_URL}
                callbackUrl: https://<SSAP_ROUTE>/api/auth/rhaap/handler/frame
                checkSSL: false
```

**Replace the placeholders:**
- `<CLUSTER_ROUTER_BASE>`: Your OpenShift cluster router base (e.g., `apps.cluster.example.com`)
- `<AAP_URL>`: Full URL to your AAP instance (e.g., `https://my-aap.apps.cluster.example.com`)
- `<SSAP_ROUTE>`: The route where SSAP will be accessible (e.g., `ssap-my-namespace.apps.cluster.example.com`)
  - Format: `ssap-<NAMESPACE>.<CLUSTER_ROUTER_BASE>`

**Important Notes:**
- `NODE_TLS_REJECT_UNAUTHORIZED=0` and `checkSSL: false` are set to handle self-signed certificates. For production with valid certificates, these can be removed.
- The `callbackUrl` must exactly match what you configured in the AAP OAuth application.

### 3. Install SSAP with Helm

```bash
helm install ssap openshift-helm-charts/redhat-rhaap-portal \
  -n <NAMESPACE> \
  -f ssap-values.yaml
```

Or to upgrade an existing installation:
```bash
helm upgrade ssap openshift-helm-charts/redhat-rhaap-portal \
  -n <NAMESPACE> \
  -f ssap-values.yaml
```

### 4. Wait for Deployment

```bash
kubectl rollout status deployment/ssap -n <NAMESPACE> --timeout=5m
```

---

## Verification

### 1. Check Pod Status

```bash
kubectl get pods -n <NAMESPACE>
```

Expected output:
```
NAME                    READY   STATUS    RESTARTS   AGE
plugin-http-server      1/1     Running   0          10m
plugin-uploader         1/1     Running   0          10m
ssap-xxxxxxxxxx-xxxxx   2/2     Running   0          5m
ssap-postgresql-0       1/1     Running   0          5m
```

### 2. Check SSAP Route

```bash
kubectl get route ssap -n <NAMESPACE>
```

### 3. Verify Plugin Loading

```bash
# Get the SSAP pod name
SSAP_POD=$(kubectl get pods -n <NAMESPACE> -l app.kubernetes.io/component=backstage -o jsonpath='{.items[0].metadata.name}')

# Check logs for plugin loading
kubectl logs -n <NAMESPACE> $SSAP_POD -c backstage-backend | grep -i "plugin"
```

You should see logs indicating all 4 plugins loaded successfully.

### 4. Test Login

1. Open your browser and navigate to: `https://<SSAP_ROUTE>`
2. Click **Sign In**
3. You should be redirected to AAP for authorization
4. Click **Authorize** to grant permissions
5. You should be redirected back to SSAP and logged in successfully

---

## Troubleshooting

### Issue: OAuth Login Fails with "Mismatching redirect URI"

**Cause**: The redirect URI in AAP OAuth application doesn't match the configured callbackUrl.

**Solution**:
1. Verify the callbackUrl in your `ssap-values.yaml` matches exactly what's in the AAP OAuth application
2. Format should be: `https://<SSAP_ROUTE>/api/auth/rhaap/handler/frame`
3. Update AAP OAuth application if needed
4. Restart SSAP: `kubectl rollout restart deployment/ssap -n <NAMESPACE>`

### Issue: Login Fails with "Failed to send POST request: fetch failed"

**Cause**: SSL certificate verification issues when connecting to AAP.

**Solution**: Ensure these are set in `ssap-values.yaml`:
```yaml
extraEnvVars:
  - name: NODE_TLS_REJECT_UNAUTHORIZED
    value: "0"
appConfig:
  ansible:
    rhaap:
      checkSSL: false
  auth:
    providers:
      rhaap:
        production:
          checkSSL: false
```

### Issue: Login Fails with "Failed to create user" or "Unauthorized"

**Cause**: The ANSIBLE_TOKEN doesn't have sufficient permissions.

**Solution**:
1. Create a new Personal Access Token in AAP with **Write** scope
2. Update the secret:
   ```bash
   kubectl create secret generic secrets-rhaap-portal -n <NAMESPACE> \
     --from-literal=ANSIBLE_CLIENT_ID=<CLIENT_ID> \
     --from-literal=ANSIBLE_CLIENT_SECRET=<CLIENT_SECRET> \
     --from-literal=ANSIBLE_TOKEN=<NEW_TOKEN> \
     --dry-run=client -o yaml | kubectl apply -f -
   ```
3. Restart SSAP: `kubectl rollout restart deployment/ssap -n <NAMESPACE>`

### Issue: Plugins Not Loading

**Cause**: Plugin HTTP server not accessible or ConfigMap not configured correctly.

**Solution**:
1. Verify plugin-http-server is running:
   ```bash
   kubectl get pods -n <NAMESPACE> -l app=plugin-http-server
   ```
2. Test plugin accessibility from SSAP pod:
   ```bash
   SSAP_POD=$(kubectl get pods -n <NAMESPACE> -l app.kubernetes.io/component=backstage -o jsonpath='{.items[0].metadata.name}')
   kubectl exec -n <NAMESPACE> $SSAP_POD -c backstage-backend -- curl -I http://plugin-registry:8080/ansible-backstage-plugin-auth-backend-module-rhaap-provider-dynamic-2.1.1.tgz
   ```
3. Verify ConfigMap:
   ```bash
   kubectl get configmap dynamic-plugins-rhaap -n <NAMESPACE> -o yaml
   ```

### Issue: Cannot Access SSAP Route

**Cause**: Route not created or TLS issues.

**Solution**:
1. Check if route exists:
   ```bash
   kubectl get route -n <NAMESPACE>
   ```
2. Check route configuration:
   ```bash
   kubectl describe route ssap -n <NAMESPACE>
   ```
3. Verify the route host matches your `clusterRouterBase` setting

### View Logs

To view SSAP logs:
```bash
SSAP_POD=$(kubectl get pods -n <NAMESPACE> -l app.kubernetes.io/component=backstage -o jsonpath='{.items[0].metadata.name}')
kubectl logs -n <NAMESPACE> $SSAP_POD -c backstage-backend --tail=100 -f
```

---

## Quick Reference

### Key URLs
- AAP URL: `https://<AAP_HOST>`
- SSAP Portal: `https://<SSAP_ROUTE>`
- OAuth Callback: `https://<SSAP_ROUTE>/api/auth/rhaap/handler/frame`

### Key Resources
- Namespace: `<NAMESPACE>`
- Secret: `secrets-rhaap-portal`
- ConfigMap: `dynamic-plugins-rhaap`
- Deployment: `ssap`
- Service: `plugin-registry`

### Useful Commands
```bash
# Check all resources
kubectl get all -n <NAMESPACE>

# Restart SSAP
kubectl rollout restart deployment/ssap -n <NAMESPACE>

# View logs
kubectl logs -n <NAMESPACE> -l app.kubernetes.io/component=backstage -c backstage-backend --tail=100 -f

# Update secret
kubectl create secret generic secrets-rhaap-portal -n <NAMESPACE> \
  --from-literal=ANSIBLE_CLIENT_ID=<ID> \
  --from-literal=ANSIBLE_CLIENT_SECRET=<SECRET> \
  --from-literal=ANSIBLE_TOKEN=<TOKEN> \
  --dry-run=client -o yaml | kubectl apply -f -

# Upgrade Helm release
helm upgrade ssap openshift-helm-charts/redhat-rhaap-portal -n <NAMESPACE> -f ssap-values.yaml
```

---

## Additional Resources

- [Red Hat Ansible Automation Platform Documentation](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.5)
- [Installing Self-Service Automation Portal](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.5/html-single/installing_self-service_automation_portal/index)
- [Red Hat Developer Hub Documentation](https://docs.redhat.com/en/documentation/red_hat_developer_hub)

---

**Last Updated**: March 2026
**Version**: AAP 2.5 / SSAP 2.1
