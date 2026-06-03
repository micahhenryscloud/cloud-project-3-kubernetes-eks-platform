# Troubleshooting Notes

This document records real issues encountered while learning Kubernetes locally and deploying the application to Amazon EKS.

## Issue 1: Minikube was not installed

### Problem

Running:

```powershell
minikube version
```

returned that Minikube was not recognised.

### Investigation

`kubectl` was already installed, but there was no local Kubernetes cluster available.

### Root Cause

Minikube had not yet been installed on the Windows machine.

### Fix

I installed Minikube, restarted PowerShell so the PATH updated correctly, and verified the installation with:

```powershell
minikube version
```

### Lesson Learned

`kubectl` is only the client tool. A Kubernetes cluster is still required, whether local through Minikube or managed through EKS.

---

## Issue 2: Minikube could not start because Docker was not running

### Problem

Minikube failed to start with an error showing that it could not connect to the Docker API.

### Investigation

The error referenced the Docker Desktop Linux engine pipe and said the daemon was not running.

### Root Cause

Docker Desktop was not running, so Minikube could not use Docker as the driver.

### Fix

I opened Docker Desktop, waited for Docker to start, verified it with:

```powershell
docker ps
```

Then started Minikube again:

```powershell
minikube start --driver=docker
```

### Lesson Learned

When using the Docker driver, Minikube depends on Docker Desktop. Docker must be running before the local Kubernetes cluster can start.

---

## Issue 3: Pod failed with ErrImagePull and ImagePullBackOff

### Problem

The Kubernetes Pod failed with:

```text
ErrImagePull
ImagePullBackOff
```

### Investigation

I inspected the Pod events using:

```powershell
kubectl describe pod POD_NAME
```

The events showed:

```text
no basic auth credentials
```

### Root Cause

The local Minikube cluster was trying to pull an image from a private Amazon ECR repository, but Minikube did not have credentials to authenticate with ECR.

### Fix

For the local Kubernetes learning exercise, I switched the deployment image to the public `nginx:latest` image.

```powershell
kubectl set image deployment/micah-docker-app micah-docker-app=nginx:latest
```

### Lesson Learned

Private registries require image pull credentials. Local Kubernetes clusters do not automatically inherit local AWS/ECR authentication.

---

## Issue 4: Old Pod remained in ImagePullBackOff while new Pod was creating

### Problem

After changing the image to `nginx:latest`, one Pod still showed `ImagePullBackOff` while another showed `ContainerCreating`.

### Investigation

I watched the Pods using:

```powershell
kubectl get pods -w
```

### Root Cause

Kubernetes was replacing the failed Pod with a new Pod using the updated image.

The old failed Pod remained visible temporarily while the new Pod was being created.

### Fix

I waited for the new Pod to reach:

```text
Running
```

### Lesson Learned

Kubernetes changes may take a short time to roll out. `kubectl get pods -w` is useful for watching live state changes.

---

## Issue 5: Terminal appeared stuck after running kubectl get pods -w

### Problem

After running:

```powershell
kubectl get pods -w
```

the terminal did not appear to accept new commands.

### Investigation

The `-w` flag means watch mode, so the command continues running and streams changes.

### Root Cause

The terminal was still inside the watch process.

### Fix

I exited watch mode with:

```text
Ctrl + C
```

### Lesson Learned

Some Kubernetes commands continue running until stopped manually. Watch mode is useful, but it must be exited before running new commands.

---

## Issue 6: kubectl command not found inside the container

### Problem

After using:

```powershell
kubectl exec -it POD_NAME -- /bin/bash
```

I tried to run `kubectl` inside the container and received:

```text
kubectl: command not found
```

### Investigation

The shell had changed from the local PowerShell environment into the running container.

### Root Cause

`kubectl` is installed on the client machine, not inside the Nginx container.

### Fix

I exited the container shell and ran `kubectl` commands from the local terminal instead.

### Lesson Learned

`kubectl` controls Kubernetes from outside the container. `kubectl exec` is used to inspect the container environment, not to manage the cluster from inside the container.

---

## Issue 7: kubectl logs showed Nginx startup logs

### Problem

After running:

```powershell
kubectl logs POD_NAME
```

the output showed Nginx startup messages.

### Investigation

The logs showed Nginx configuring itself and starting worker processes.

### Root Cause

This was normal application log output from inside the container.

### Fix

No fix was required. The logs confirmed that the container application started successfully.

### Lesson Learned

`kubectl logs` shows what the application inside the container is outputting. It helps distinguish between Kubernetes-level health and application-level behaviour.

---

## Issue 8: EKS LoadBalancer external endpoint took time to appear

### Problem

After exposing the EKS deployment with a LoadBalancer service, the external endpoint was not immediately available.

### Investigation

I checked the service with:

```powershell
kubectl get services
```

At first, the external IP/hostname was not ready.

### Root Cause

AWS needed time to provision the external load balancer behind the Kubernetes LoadBalancer service.

### Fix

I waited and re-ran:

```powershell
kubectl get services
```

The AWS load balancer hostname appeared after provisioning completed.

### Lesson Learned

Kubernetes LoadBalancer services on EKS trigger AWS infrastructure creation. External endpoints may take a few minutes to appear.

---

## Issue 9: EKS cluster needed to be destroyed after testing

### Problem

EKS resources can continue generating costs if left running.

### Investigation

After testing the EKS deployment, I checked whether the cluster still existed.

### Root Cause

EKS control planes, worker nodes and load balancers are billable resources.

### Fix

I destroyed the EKS cluster after validation.

### Lesson Learned

Cloud engineers need to manage resource cleanup and cost control. Expensive learning resources should be destroyed when they are no longer needed.

---

## Summary

The main troubleshooting themes in this project were:

- Understanding the difference between kubectl and the Kubernetes cluster
- Starting Minikube correctly with Docker
- Diagnosing image pull failures
- Understanding private registry authentication
- Watching Kubernetes rollout behaviour
- Using logs and exec correctly
- Waiting for AWS LoadBalancer provisioning
- Cleaning up EKS resources after testing

These issues helped develop a practical understanding of Kubernetes and EKS troubleshooting.