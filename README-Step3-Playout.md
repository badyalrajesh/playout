# Playout – Project 3: Persistent Media Storage (Kubernetes)

## 1. Project Overview

In Project 2, we deployed an Nginx web server inside Kubernetes. In Project 3, we add persistent storage so media files (such as video clips) can be stored separately from a Pod's temporary filesystem.

**Goal:** Create and test Kubernetes persistent storage for the `playout` project.

We will use Minikube's local storage capabilities for this learning environment. This is not a production broadcast storage design.

## 2. What We Will Learn

| Component | Simple explanation |
|---|---|
| Persistent Volume (PV) | Storage resource available to Kubernetes |
| Persistent Volume Claim (PVC) | A request for storage by an application |
| Pod volume mount | The path inside a container where storage is made available |
| Persistence test | Check that files survive a Pod replacement |

## 3. Project Structure

From the root of your GitHub repository, `~/playout`, create:

```text
playout/
└── project-3-storage/
    ├── README.md
    └── kubernetes/
        ├── pvc.yaml
        └── deployment.yaml
```

## 4. Check the Kubernetes Environment

Confirm Minikube is running:

```bash
minikube status
kubectl get nodes
```

Confirm the Project 2 namespace and deployment are present:

```bash
kubectl get namespace playout
kubectl get deployment -n playout
kubectl get service -n playout
```

If Project 2 has not been deployed yet, complete it first.

## 5. Create the Project 3 Folder

```bash
cd ~/playout
mkdir -p project-3-storage/kubernetes
```

## 6. Create the Persistent Volume Claim (PVC)

Create the file:

```bash
nano project-3-storage/kubernetes/pvc.yaml
```

Paste:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: playout-media-pvc
  namespace: playout
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
```

Save in Nano: `Ctrl+O`, Enter, then `Ctrl+X`.

### Explanation

- `playout-media-pvc`: name of our storage request.
- `ReadWriteOnce`: allows the volume to be mounted read-write by a single node at a time (this is not a guarantee of exclusive Pod access on that node).
- `5Gi`: requests 5 GiB of storage.
- The PVC asks Kubernetes for storage. Minikube's configured storage provisioner should create/bind a volume for this claim.

Apply the PVC:

```bash
kubectl apply -f project-3-storage/kubernetes/pvc.yaml
```

Check:

```bash
kubectl get pvc -n playout
kubectl get pv
```

Expected: the claim `playout-media-pvc` should show `Bound`. If it remains `Pending`, investigate the storage provisioner before continuing.

## 7. Update the Nginx Deployment to Mount Storage

We will mount the claim into Nginx at `/usr/share/nginx/html/media`. This directory will hold sample media files for our project.

Edit the deployment file:

```bash
nano project-3-storage/kubernetes/deployment.yaml
```

Paste the complete deployment definition below:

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
          volumeMounts:
            - name: media-storage
              mountPath: /usr/share/nginx/html/media
      volumes:
        - name: media-storage
          persistentVolumeClaim:
            claimName: playout-media-pvc
```

This file is a complete replacement for the Project 2 Deployment manifest. It retains the same Deployment and labels and adds the PVC mount.

Apply the updated Deployment:

```bash
kubectl apply -f project-3-storage/kubernetes/deployment.yaml
```

Wait for it to become ready:

```bash
kubectl rollout status deployment/playout-web -n playout
kubectl get pods -n playout
```

## 8. Test Storage by Creating a Sample File

Create a file inside the mounted storage directory:

```bash
kubectl exec -n playout deployment/playout-web -- sh -c 'echo "Persistent media storage test" > /usr/share/nginx/html/media/storage-test.txt'
```

Read the file:

```bash
kubectl exec -n playout deployment/playout-web -- cat /usr/share/nginx/html/media/storage-test.txt
```

Expected output:

```text
Persistent media storage test
```

## 9. Test Through the Web Server

If you already have port-forward running from Project 2, keep it running. Otherwise, open a terminal and run:

```bash
kubectl port-forward -n playout service/playout-web-service 8080:80
```

Open in your browser:

```text
http://localhost:8080/media/storage-test.txt
```

Expected: the text `Persistent media storage test` appears in your browser.

## 10. Test Persistence Across Pod Replacement

Delete the current Pod. The Deployment will create a replacement Pod.

```bash
kubectl delete pod -n playout -l app=playout-web
```

Wait for the replacement:

```bash
kubectl get pods -n playout
```

Read the file again:

```bash
kubectl exec -n playout deployment/playout-web -- cat /usr/share/nginx/html/media/storage-test.txt
```

Expected output:

```text
Persistent media storage test
```

**If the file is still present, the test confirms the media data survived Pod replacement.** The PVC remains in place while Kubernetes recreates the Pod.

## 11. Useful Troubleshooting Commands

Check the claim:

```bash
kubectl describe pvc playout-media-pvc -n playout
```

Check Pods:

```bash
kubectl get pods -n playout
kubectl describe pod -n playout <pod-name>
```

Check Deployment:

```bash
kubectl describe deployment playout-web -n playout
```

Check events:

```bash
kubectl get events -n playout --sort-by=.metadata.creationTimestamp
```

Check the file:

```bash
kubectl exec -n playout deployment/playout-web -- ls -l /usr/share/nginx/html/media
```

## 12. Save Project 3 to GitHub

From your repository root:

```bash
cd ~/playout
git add project-3-storage/
git commit -m "Add persistent media storage for playout"
git push
```

## 13. Completion Checklist

- [ ] PVC created successfully.
- [ ] PVC status is `Bound`.
- [ ] Nginx Deployment updated with a volume mount.
- [ ] Pod is running.
- [ ] Sample file created in mounted directory.
- [ ] File accessible through Nginx.
- [ ] File survived Pod replacement.
- [ ] Project 3 files pushed to GitHub.

## 14. Project 3 Result

At the end of this project, the `playout` Kubernetes application has persistent media storage mounted inside its web server Pod.

```text
Browser
   |
   v
Kubernetes Service
   |
   v
Nginx Pod
   |
   v
Mounted PVC
   |
   v
Persistent storage
   |
   +-- storage-test.txt
   +-- (future media files)
```

## 15. What Comes Next?

**Project 4 – Playlist Management**

We will begin creating a way to list, organize and manage video files for the playout system. The persistent storage created in Project 3 will be the foundation for storing our media files.
