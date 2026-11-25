# Playout — Step 1: Kubernetes Lab Environment Setup

**Project:** Playout  
**Step:** 1 — Prepare Ubuntu and install the local Kubernetes environment  
**Environment:** Ubuntu VM on VirtualBox  
**Kubernetes:** Minikube  
**Container Runtime:** containerd  
**Minikube Driver:** Docker  

---

## 1. Objective

Prepare an Ubuntu virtual machine to run a local Kubernetes cluster for the Playout project.

This step installs and verifies:

- Docker Engine — used as the Minikube driver.
- kubectl — command-line tool for managing Kubernetes.
- Minikube — creates and manages our local Kubernetes cluster.
- containerd — the container runtime used by Kubernetes inside the Minikube node.

**Project scope for this step:** Environment setup only. The web server, media storage and playlist will be added in later steps.

## 2. Lab Architecture

```text
Physical Computer
└── VirtualBox
    └── Ubuntu VM
        └── Docker Engine (Minikube driver)
            └── Minikube Kubernetes node
                └── Kubernetes
                    └── containerd (container runtime)
```

## 3. Why These Tools?

| Tool | Purpose | Why we use it | Alternatives |
|---|---|---|---|
| Ubuntu | Operating system for our lab | Linux environment for Kubernetes commands and services | Other Linux distributions |
| Docker Engine | Runs the Minikube node container | Convenient Minikube driver for this VM-based lab | Podman, VirtualBox, KVM |
| Minikube | Local Kubernetes cluster | Easy way to learn and test Kubernetes on one machine | Kind, K3s, MicroK8s, kubeadm, managed Kubernetes |
| kubectl | Kubernetes command-line interface | Deploy, inspect and manage Kubernetes resources | Kubernetes dashboards and other API clients |
| containerd | Container runtime | Lightweight runtime used by Kubernetes | CRI-O |

### Docker and containerd clarification

Docker Engine is used here as the **Minikube driver**—it hosts the Minikube node container.

Inside the Minikube Kubernetes node, **containerd** is configured as the container runtime for Kubernetes workloads.

Kubernetes does not require Docker specifically. Kubernetes communicates with compatible runtimes through the Container Runtime Interface (CRI).

## 4. VM Requirements

Recommended lab resources:

| Resource | Recommendation |
|---|---|
| Ubuntu | 22.04 LTS or 24.04 LTS |
| CPU | 2 cores minimum |
| RAM | 4 GB minimum; 6–8 GB recommended if available |
| Disk | 25 GB minimum; 40 GB recommended |
| Network | Internet access |

Adjust these values according to the resources available on the host computer.

## 5. Prepare Ubuntu

Open a terminal in Ubuntu.

Update the system:

```bash
sudo apt update
sudo apt upgrade -y
```

Install required packages:

```bashsudo apt install -y curl wget git vim nano ca-certificates conntrack


```

Check Ubuntu version:

```bash
lsb_release -a
```

Check memory:

```bash
free -h
```

Check CPU count:

```bash
nproc
```

Check available disk:

```bash
df -h
```

## 6. Install Docker Engine

Install Docker from Ubuntu's package repository:

```bash
sudo apt install -y docker.io
```

Enable and start Docker:

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

Check Docker status:

```bash
sudo systemctl status docker
```

Add the current user to the Docker group so Docker commands can be run without `sudo`:

```bash
sudo usermod -aG docker "$USER"
```

Apply the group change in the current terminal session:

```bash
newgrp docker
```

Test Docker:

```bash
docker run hello-world
```

A successful test displays a message confirming Docker ran the test container.

> **Security note:** Membership in the Docker group grants privileges comparable to root. Add only trusted users.

## 7. Install kubectl

`kubectl` is the command-line client used to interact with the Kubernetes API.

Download the latest stable release:

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```

Install it:

```bash
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

Verify the client:

```bash
kubectl version --client
```

## 8. Install Minikube

Minikube creates and manages a local Kubernetes cluster.

Download Minikube:

```bash

curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
```

Install it:

```bash
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

Verify:

```bash
minikube version
```

## 9. Start the Kubernetes Cluster

Start Minikube using Docker as the driver and containerd as the Kubernetes runtime:

```bash
minikube start \
  --driver=docker \
  --container-runtime=containerd \
  --cpus=2 \
  --memory=3072 \
  --disk-size=20g
```

If your VM has limited RAM, adjust `--memory` to a value that fits. The VM must retain enough memory for Ubuntu itself.

### Parameter explanation

| Parameter | Meaning |
|---|---|
| `--driver=docker` | Runs the Minikube node using Docker |
| `--container-runtime=containerd` | Uses containerd inside the Kubernetes node |
| `--cpus=2` | Assigns two CPU cores to Minikube |
| `--memory=3072` | Assigns 3072 MB of memory |
| `--disk-size=20g` | Sets the Minikube node disk size |

## 10. Verify Kubernetes

Check Minikube:

```bash

minikube status
```

Check Kubernetes nodes:

```bash
kubectl get nodes
```

Check all cluster Pods:

```bash
kubectl get pods -A
```

Check node details, including the runtime:

```bash
kubectl get nodes -o wide
```

The node should show `Ready`. The runtime details should indicate containerd.

## 11. Basic Kubernetes Commands

| Command | Purpose |
|---|---|
| `kubectl get nodes` | List Kubernetes nodes |
| `kubectl get pods -A` | List Pods across namespaces |
| `kubectl get namespaces` | List namespaces |
| `kubectl get services -A` | List services |
| `minikube status` | Check Minikube components |
| `minikube stop` | Stop the local cluster |
| `minikube start` | Start the cluster again |

Stop the lab when not in use:

```bash
minikube stop
```

Start it again:

```bash
minikube start
```

## 12. GitHub

Create a GitHub repository named:

**`playout`**

For this initial step, keep the repository empty when creating it (do not initialize it with a README if you intend to push this file as the first README).

After downloading or creating this README in your local project directory, initialize Git and push it to GitHub:

```bash
mkdir -p ~/playout
cd ~/playout
git init
git branch -M main
```

Copy this README into the repository directory and name it `README.md`.

Configure Git identity (use your own name and email):

```bash
git config --global user.name "Your Name"
git config --global user.email "YOUR_EMAIL"
```

Commit the README:

```bash
git add README.md
git commit -m "Step 1 - Prepare Kubernetes lab environment"
```

Connect your GitHub repository (replace `YOUR_USERNAME` with your GitHub username):

```bash
git remote add origin https://github.com/YOUR_USERNAME/playout.git
```

Push:

```bash
git push -u origin main
```

GitHub authentication may require a Personal Access Token or SSH key.

## 13. Step 1 Completion Checklist

- [ ] Ubuntu updated.
- [ ] Required packages installed.
- [ ] Docker installed and running.
- [ ] Docker `hello-world` test successful.
- [ ] kubectl installed.
- [ ] Minikube installed.
- [ ] Minikube started using Docker driver and containerd runtime.
- [ ] Kubernetes node shows `Ready`.
- [ ] Kubernetes system Pods checked.
- [ ] Step 1 README committed and pushed to GitHub.

## 14. Next Step

**Step 2 — Deploy the Nginx web server in Kubernetes.**

In the next step, we will create the Playout namespace, deploy Nginx and expose the web server for testing.

---

**Project:** Playout  
**Documentation:** Step 1 — Kubernetes Lab Environment Setup  
