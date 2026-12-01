 Playout — Step 2: Deploy the Nginx Web Server in Kubernetes

**Project:** Playout  
**Step:** 2 — Deploy and access the web server  
**Environment:** Ubuntu VM on VirtualBox  
**Kubernetes:** Minikube  
**Container Runtime:** containerd  
**Minikube Driver:** Docker  
**Web Server:** Nginx  

---

## 1. Objective

Deploy a basic Nginx web server inside the Kubernetes cluster created in Step 1.

In this step, we will:
- Confirm that Minikube is running.
- Create a Kubernetes namespace for Playout.
- Deploy Nginx using a Kubernetes Deployment.
- Expose Nginx using a Kubernetes Service.
- Access the web server from the Ubuntu browser.
- Verify the deployment and service.
- Document and push configuration files to GitHub.

**Scope:** This step deploys only the web server. Persistent media storage and the playlist will be introduced in later steps.

## 2. Architecture

```text
Ubuntu VM
   |
   | Browser: http://localhost:8080
   |
kubectl port-forward
   |
Kubernetes Service (ClusterIP)
   |
Nginx Pod
   |
Nginx Web Server
```

## 3. Why These Kubernetes Resources?

| Resource | Purpose |
|---|---|
| Namespace | Organizes Playout resources |
| Deployment | Manages the Nginx Pod and replaces it if it fails |
| Pod | Runs the Nginx container |
| Service | Provides a stable endpoint to reach the Pod |
| Port forwarding | Makes the service accessible from our Ubuntu browser for this lab |

## 4. Verify Kubernetes Is Running

Open a terminal in Ubuntu.

```bash
minikube status
```

If the cluster is stopped, start it:

```bash
minikube start
```

Check the node:

```bash
kubectl get nodes
```

The node should show `Ready`.

## 5. Create the Project Directory

If the repository was created in Step 1:

```bash
cd ~/playout
```

Create the folders for Step 2:

```bash
mkdir -p project-2-webserver/kubernetes
```

Directory structure:

```text
playout/
└── project-2-webserver/
    ├── README.md
    └── kubernetes/
        ├── namespace.yaml
        ├── deployment.yaml
        └── service.yaml
```

## 6. Create a Kubernetes Namespace

A namespace provides logical separation for our Playout application.

Create:

```bash
nano project-2-webserver/kubernetes/namespace.yaml
```

Add:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: playout
```

Apply:

```
kubectl apply -f project-2-webserver/kubernetes/namespace.yaml

```

Verify:

```bash
kubectl get namespaces
```

## 7. Deploy Nginx

A Kubernetes Deployment manages our application Pod. If the Pod is deleted or fails, Kubernetes will attempt to replace it.

Create:

```bash
nano project-2-webserver/kubernetes/deployment.yaml
```

Add:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: playout-web
  namespace: playout
spec:
  replicas: 1
  selector:
    matchLabels:
      app: playout-web
  template:
    metadata:
      labels:
        app: playout-web
    spec:
      containers:
        - name: nginx
          image: nginx:stable
          ports:
            - containerPort: 80
```

### Configuration explanation

| Configuration | Purpose |
|---|---|
| `kind: Deployment` | Creates a Deployment resource |
| `name: playout-web` | Names the Deployment |
| `namespace: playout` | Deploys into our project namespace |
| `replicas: 1` | Runs one Pod initially |
| `image: nginx:stable` | Uses the Nginx stable image |
| `containerPort: 80` | Nginx listens on port 80 inside the container |

Apply:

```bash
kubectl apply -f project-2-webserver/kubernetes/deployment.yaml
```

Check:

```bash
kubectl get deployments -n playout
kubectl get pods -n playout
```

Wait for readiness:

```bash
kubectl rollout status deployment/playout-web -n playout
```

Expected Pod status: `Running` and `1/1` Ready.

## 8. Create a Kubernetes Service

A Pod's IP address may change when it is recreated. A Kubernetes Service provides a stable endpoint to access the application.

Create:

```bash
nano project-2-webserver/kubernetes/service.yaml
```

Add:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: playout-web-service
  namespace: playout
spec:
  type: ClusterIP
  selector:
    app: playout-web
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
```

Apply:

```bash
kubectl apply -f project-2-webserver/kubernetes/service.yaml
```

Verify:

```bash
kubectl get services -n playout
```

## 9. Access the Web Server

Use Kubernetes port forwarding to access Nginx from the Ubuntu browser:

```bash
kubectl port-forward -n playout service/playout-web-service 8080:80
```

Keep this terminal open.

Open the browser inside Ubuntu and visit:

```text
http://localhost:8080
```

You should see the default Nginx welcome page.

Port forwarding maps port 8080 on Ubuntu to port 80 on the Kubernetes Service.

## 10. Test the Web Server

### Check the Pod

```bash
kubectl get pods -n playout
```

### Check the Service

```bash
kubectl get service -n playout
```

### Check the Deployment

```bash
kubectl get deployment -n playout
```

### Test HTTP from the terminal

While port forwarding is running, open another Ubuntu terminal:

```bash
curl -I http://localhost:8080
```

An HTTP response such as `200 OK` indicates that the web server is responding.

## 11. Test Kubernetes Self-Healing

Kubernetes Deployments maintain the desired number of Pods. We will test this by deleting the Nginx Pod.

List Pods:

```bash
kubectl get pods -n playout
```

Delete the Pod (replace `POD_NAME` with the actual name):

```bash
kubectl delete pod POD_NAME -n playout
```

Check Pods again:

```bash
kubectl get pods -n playout
```

The Deployment should create a replacement Pod.

Wait:

```bash
kubectl rollout status deployment/playout-web -n playout
```

Check the browser again:

```text
http://localhost:8080
```

The web server should become accessible after the replacement Pod is ready. The port-forward session may need restarting if it disconnects.

**What we learned:** A Deployment maintains the desired number of Pods and replaces a deleted Pod.

## 12. Useful Kubernetes Commands

| Command | Purpose |
|---|---|
| `kubectl get pods -n playout` | List Playout Pods |
| `kubectl get deployments -n playout` | List Deployments |
| `kubectl get services -n playout` | List Services |
| `kubectl describe pod POD_NAME -n playout` | View Pod details and events |
| `kubectl logs POD_NAME -n playout` | View container logs |
| `kubectl rollout status deployment/playout-web -n playout` | Check rollout status |
| `kubectl delete pod POD_NAME -n playout` | Delete a Pod for testing |
| `kubectl get all -n playout` | View common resources in the namespace |

## 13. Troubleshooting

### Pod is not Running

```bash
kubectl get pods -n playout
kubectl describe pod POD_NAME -n playout
```

Review logs:

```bash
kubectl logs POD_NAME -n playout
```

### Service is not available

```bash
kubectl get service -n playout
kubectl get pods -n playout --show-labels
```

The Service selector must match the Pod label `app=playout-web`.

### Port forwarding fails

Check whether port 8080 is already in use or another port-forward session is active.

Try another local port:

```bash
kubectl port-forward -n playout service/playout-web-service 8081:80
```

Then visit `http://localhost:8081`.

### Browser cannot connect

Confirm:
- Minikube is running.
- The Pod is Ready.
- The Service exists.
- The port-forward command is still running.
- The browser is running inside the Ubuntu VM.

## 14. GitHub Commit

From the repository root:

```bash
cd ~/playout
```

Check changes:

```bash
git status
```

Add Step 2 files:

```bash
git add project-2-webserver/
```

Commit:

```bash
git commit -m "Step 2 - Deploy Nginx web server in Kubernetes"
```

Push:

```bash
git push
```

## 15. Completion Checklist

- [ ] Minikube cluster is running.
- [ ] Playout namespace created.
- [ ] Nginx Deployment created.
- [ ] Nginx Pod is Ready.
- [ ] Kubernetes Service created.
- [ ] Port forwarding configured.
- [ ] Nginx welcome page accessible in browser.
- [ ] HTTP response tested using curl.
- [ ] Pod deletion and replacement tested.
- [ ] Step 2 files committed and pushed to GitHub.

## 16. Next Step

**Step 3 — Configure Persistent Media Storage.**

In the next step, we will create Kubernetes storage resources and mount persistent storage into our application. This will provide the foundation for storing video files for the Playout system.

---

**Project:** Playout  
**Documentation:** Step 2 — Deploy the Nginx Web Server in Kubernetes
