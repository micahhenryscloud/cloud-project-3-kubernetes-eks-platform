# Design Decisions

This document explains the key design choices made in the Kubernetes and Amazon EKS project and the reasoning behind them.

## 1. Learning Kubernetes Locally Before EKS

Before deploying to Amazon EKS, Kubernetes concepts were first tested locally using Minikube.

This made it easier to understand the core Kubernetes objects without adding AWS complexity immediately.

The local learning path was:

```text
Docker Image
   ↓
Pod
   ↓
Deployment
   ↓
Service
```

This helped establish the difference between running a container directly with Docker and running containers through Kubernetes.

## 2. Using Deployments Instead of Standalone Pods

A Kubernetes Deployment was used instead of creating standalone Pods manually.

A standalone Pod can run a container, but if that Pod dies, it is not automatically recreated unless another controller manages it.

A Deployment allows Kubernetes to maintain a desired state.

The model is:

```text
Desired State
   ↓
Deployment
   ↓
ReplicaSet
   ↓
Pods
```

This is similar to how an Auto Scaling Group maintains EC2 capacity in AWS.

## 3. Using Services for Stable Access

A Kubernetes Service was used to expose the application.

Pods are temporary and can be replaced at any time. Their IP addresses can change.

A Service provides a stable access point in front of the Pods.

The model is:

```text
Client
   ↓
Service
   ↓
Pods
```

This separates application access from the lifecycle of individual Pods.

## 4. Testing Scaling

The Deployment was scaled from one Pod to multiple Pods.

This demonstrated how Kubernetes can increase the number of running application replicas using desired state.

The scaling model was:

```text
1 Pod
   ↓
kubectl scale
   ↓
3 Pods
```

This helped demonstrate horizontal scaling at the application orchestration layer.

## 5. Testing Self-Healing

A running Pod was deleted manually.

Kubernetes detected that the actual state no longer matched the desired state and automatically created a replacement Pod.

The recovery model was:

```text
Desired Pods: 3
Actual Pods: 2
   ↓
Kubernetes creates replacement
   ↓
Actual Pods: 3
```

This demonstrated Kubernetes self-healing behaviour.

## 6. Using kubectl for Troubleshooting

Several kubectl commands were used to inspect and troubleshoot the application.

These included:

- `kubectl get pods`
- `kubectl describe pod`
- `kubectl logs`
- `kubectl exec`
- `kubectl get services`

These commands helped inspect application status, diagnose failures, view logs and access containers.

## 7. Using Amazon EKS for Managed Kubernetes

Amazon EKS was used to run Kubernetes in AWS.

Instead of manually managing a Kubernetes control plane, EKS provides a managed Kubernetes control plane.

This allows the focus to be on:

- Deployments
- Services
- Pods
- Worker nodes
- Load balancing
- Application delivery

EKS was used after learning the Kubernetes basics locally.

## 8. Using ECR as the Container Image Source

The application image was stored in Amazon ECR.

ECR was used because it integrates naturally with AWS container services such as ECS and EKS.

The image flow was:

```text
Docker Image
   ↓
Amazon ECR
   ↓
Amazon EKS
   ↓
Kubernetes Deployment
```

## 9. Using a LoadBalancer Service on EKS

A Kubernetes Service of type `LoadBalancer` was used on EKS.

This caused AWS to provision an external load balancer for the Kubernetes application.

The access model was:

```text
User
   ↓
AWS Load Balancer
   ↓
Kubernetes Service
   ↓
Pods
```

This made the application publicly accessible through an AWS-generated load balancer endpoint.

## 10. Destroying the EKS Cluster After Testing

The EKS cluster was destroyed after the deployment was tested.

This was important because EKS control planes and worker nodes can generate ongoing AWS charges.

This reflects an important cloud engineering habit:

```text
Create resources
   ↓
Test and validate
   ↓
Clean up unused infrastructure
```

## Summary

The project was designed around four main principles:

- Understand Kubernetes fundamentals before using managed Kubernetes
- Use Deployments for desired state and self-healing
- Use Services for stable application access
- Use EKS to run Kubernetes workloads on AWS

This project demonstrates the journey from local Kubernetes concepts to running a containerised application on Amazon EKS.