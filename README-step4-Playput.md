# Playout – Level 4: Playlist Management

## 1. Overview

This level adds a basic playlist to the **`playout`** Kubernetes project.

At the end of Level 4, we will have:

- A dedicated PersistentVolumeClaim (PVC) for playlist files.
- A JSON playlist containing video entries and their playback order.
- The existing Nginx web server serving the playlist.
- A way to verify that the playlist remains available after the Nginx Pod is recreated.

**Important:** Level 4 is a simple file-based playlist foundation. It does not yet provide a web-based playlist editor, scheduling, or video playout. Those are later stages.

## 2. How it fits into the project

| Level | What it provides |
|---|---|
| Level 1 | Ubuntu, Docker, Minikube and kubectl environment |
| Level 2 | Nginx web server in Kubernetes |
| Level 3 | Persistent storage for media files |
| **Level 4** | **Persistent playlist file and playlist structure** |
| Level 5 | Scheduling |
| Level 6 | Playout engine |

The Kubernetes namespace remains **`playout`**, and this level builds on the existing Nginx Deployment named **`playout-web`** and Service named **`playout-web-service`**.

## 3. Architecture

```text
Browser
   |
   | http://localhost:8080/playlists/playlist.json
   |
kubectl port-forward
   |
Kubernetes Service: playout-web-service
   |
Deployment: playout-web (Nginx)
   |
   +---- Existing web content
   |
   +---- Playlist PVC mounted at /usr/share/nginx/html/playlists
             |
             +---- playlist.json
```

The playlist PVC is separate from the Level 3 media PVC. This keeps playlist data separate from the video files.

## 4. Prerequisites

Before starting, confirm that:

- Level 1 Minikube and kubectl are working.
- Level 2 Nginx Deployment and Service are available in namespace `playout`.
- Level 3 media storage has been configured and tested.
- You are working in the `playout` GitHub repository.

Check the cluster:

```bash
minikube status
kubectl get nodes
kubectl get namespace playout
kubectl get deployment -n playout
kubectl get service -n playout
kubectl get pvc -n playout
```

If the namespace does not exist, complete Level 2 first. Do not recreate existing resources unnecessarily.

## 5. Repository structure

From the repository root, create this folder:

```bash
cd ~/playout
mkdir -p project-4-playlist-management/kubernetes
```

Expected structure:

```text
playout/
└── project-4-playlist-management/
    ├── README.md
    ├── playlist/
    │   └── playlist.json
    └── kubernetes/
        └── playlist-pvc.yaml
```

Create the playlist folder:

```bash
mkdir -p project-4-playlist-management/playlist
```

## 6. Create persistent storage for playlists

We will create a 1 GiB PVC. Minikube normally provides a default StorageClass that can dynamically provision the storage.

Create this file:

`project-4-playlist-management/kubernetes/playlist-pvc.yaml`

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: playout-playlists-pvc
  namespace: playout
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

Apply it:

```bash
kubectl apply -f project-4-playlist-management/kubernetes/playlist-pvc.yaml
```

Check the PVC:

```bash
kubectl get pvc -n playout
```

Wait until `playout-playlists-pvc` shows `Bound`:

```bash
kubectl wait --for=jsonpath='{.status.phase}'=Bound \
  pvc/playout-playlists-pvc -n playout --timeout=120s
```

If it remains `Pending`, check the StorageClass:

```bash
kubectl get storageclass
kubectl describe pvc playout-playlists-pvc -n playout
```

## 7. Mount the playlist storage into Nginx

The existing Nginx Deployment will mount the new PVC at:

`/usr/share/nginx/html/playlists`

This makes files in the PVC available through the existing Nginx web server.

First, inspect the current Deployment:

```bash
kubectl get deployment playout-web -n playout -o yaml
```

Edit it:

```bash
kubectl edit deployment playout-web -n playout
```

Under `spec.template.spec`, add the following `volumes` entry. If a `volumes` section already exists, add this item to it rather than replacing existing volumes:

```yaml
      volumes:
        - name: playlist-storage
          persistentVolumeClaim:
            claimName: playout-playlists-pvc
```

Under the existing Nginx container in `spec.template.spec.containers`, add this `volumeMounts` entry. Preserve any existing ports, environment variables, and volume mounts:

```yaml
          volumeMounts:
            - name: playlist-storage
              mountPath: /usr/share/nginx/html/playlists
```

Save and exit the editor. Kubernetes will roll out the updated Pod.

Check the rollout:

```bash
kubectl rollout status deployment/playout-web -n playout
kubectl get pods -n playout
```

**Do not remove or replace the Level 3 media volume mount.** If the current Deployment has existing volumes or mounts, keep them and add the playlist volume alongside them.

## 8. Create the first playlist

Create this file locally:

`project-4-playlist-management/playlist/playlist.json`
adminuser@rajesh-VirtualBox:~/playout/project-4-playlist-management$ mkdir -p playlist && cat << 'EOF' > playlist/playlist.json
```json
{
  "playlist_name": "Main Channel Playlist",
  "channel": "channel-1",
  "description": "Initial test playlist for the Playout project",
  "items": [
    {
      "id": 1,
      "title": "Sample Video 1",
      "file": "/media/sample-video-1.mp4",
      "duration_seconds": 60,
      "order": 1,
      "enabled": true
    },
    {
      "id": 2,
      "title": "Sample Video 2",
      "file": "/media/sample-video-2.mp4",
      "duration_seconds": 90,
      "order": 2,
      "enabled": true
    }
  ]
}
```

The `/media/...` values are example references. They will work as playable URLs only when the corresponding files are placed in Level 3's media storage and exposed by the web server at those paths. Adjust the paths to match the actual Level 3 media mount and URL configuration.

Copy the playlist file into the Nginx Pod's mounted persistent directory:

```bash
kubectl get pods -n playout
```

Use the name of the running Nginx Pod in this command:

```bash
kubectl cp project-4-playlist-management/playlist/playlist.json \
  playout/<NGINX_POD_NAME>:/usr/share/nginx/html/playlists/playlist.json
```

Replace `<NGINX_POD_NAME>` with the actual Pod name returned by `kubectl get pods`. If the Pod has more than one container, add `-c` followed by the Nginx container name.

## 9. Test the playlist

Start port forwarding:

```bash
kubectl port-forward -n playout service/playout-web-service 8080:80
```

Keep this terminal open. In a browser, open:

```text
http://localhost:8080/playlists/playlist.json
```

You should see the JSON playlist.

You can also test from another terminal:

```bash
curl http://localhost:8080/playlists/playlist.json
```

To validate the local JSON file, if `jq` is installed:

```bash
jq . project-4-playlist-management/playlist/playlist.json
```

## 10. Test persistence

This test checks that the playlist survives deletion and recreation of the Nginx Pod.

In another terminal, get the Pod name:

```bash
kubectl get pods -n playout
```

Delete the current Nginx Pod:

```bash
kubectl delete pod <NGINX_POD_NAME> -n playout
```

The Deployment should create a replacement Pod. Wait for it:

```bash
kubectl rollout status deployment/playout-web -n playout
kubectl get pods -n playout
```

Open the playlist URL again:

```text
http://localhost:8080/playlists/playlist.json
```

The playlist should still be present because it is stored on the PVC, not only in the old Pod's writable container layer.

## 11. Useful commands

```bash
# View playlist PVC
kubectl get pvc -n playout

# View the Nginx Deployment
kubectl get deployment playout-web -n playout

# View Pods
kubectl get pods -n playout

# View the playlist directory inside the Pod
kubectl exec -n playout deployment/playout-web -- ls -l /usr/share/nginx/html/playlists

# View the playlist from inside the Pod
kubectl exec -n playout deployment/playout-web -- cat /usr/share/nginx/html/playlists/playlist.json

# View PVC details
kubectl describe pvc playout-playlists-pvc -n playout

# View Deployment events and details
kubectl describe deployment playout-web -n playout
```

## 12. Troubleshooting

### PVC remains Pending

```bash
kubectl get storageclass
kubectl describe pvc playout-playlists-pvc -n playout
```

Check that Minikube is running and that a default StorageClass is available.

### Nginx Pod does not start after adding the mount

```bash
kubectl describe pod -n playout <NGINX_POD_NAME>
kubectl get events -n playout --sort-by=.metadata.creationTimestamp
```

Confirm that the PVC exists in the same namespace (`playout`) and is `Bound`. Also confirm that the volume and volumeMount names match.

### Playlist URL returns 404

Check that the file exists in the mounted directory:

```bash
kubectl exec -n playout deployment/playout-web -- \
  ls -l /usr/share/nginx/html/playlists
```

Check that the Service and port-forward are working:

```bash
kubectl get service playout-web-service -n playout
```

### Playlist disappears after Pod replacement

Confirm that the Deployment mounts `playout-playlists-pvc` at `/usr/share/nginx/html/playlists`, and that the PVC is `Bound`. Make sure the file was copied into that mounted directory.

## 13. GitHub: save Level 4

From the repository root:

```bash
git status
git add project-4-playlist-management/
git commit -m "Add Level 4 playlist management"
git push
```

## 14. Level 4 completion checklist

- [ ] Playlist PVC created and shows `Bound`.
- [ ] Existing Nginx Deployment mounts the playlist PVC.
- [ ] `playlist.json` created with ordered video entries.
- [ ] Playlist is accessible through the Nginx Service.
- [ ] Playlist remains available after the Nginx Pod is recreated.
- [ ] Level 4 files committed and pushed to GitHub.

## 15. What comes next – Level 5

Level 5 will introduce **Scheduling**. We will build on the playlist structure and begin defining when a playlist or programme should run.

At this stage, the playlist is only stored and served as JSON. It is not automatically scheduled or played.

---

**Project:** `playout`  
**Level:** 4 – Playlist Management  
**Namespace:** `playout`  
**Existing web Deployment:** `playout-web`  
**Existing web Service:** `playout-web-service`  
**New playlist PVC:** `playout-playlists-pvc`
