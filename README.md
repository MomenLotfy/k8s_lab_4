# 🚀 Lab 4: Deployment Strategies & Storage Troubleshooting

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![BusyBox](https://img.shields.io/badge/BusyBox-latest-green?style=for-the-badge)
![Namespace](https://img.shields.io/badge/Namespace-staging-orange?style=for-the-badge)

---

## 📋 Table of Contents

- [Lab Summary](#-lab-summary)
- [Architecture Overview](#-architecture-overview)
- [Storage Behavior Explanation](#-storage-behavior-explanation)
- [Project Structure](#-project-structure)
- [Blue-Green Deployment Steps](#-blue-green-deployment-steps)
- [Troubleshooting Section](#-troubleshooting-section)
- [Commands Reference](#-commands-reference)
- [Verification & Results](#-verification--results)

---

## 📝 Lab Summary

This lab covers two core Kubernetes concepts applied in a **staging environment**:

1. **emptyDir Volume Storage** — A stateful logging application that retains logs across container restarts but loses them upon pod recreation.
2. **Blue-Green Deployment Strategy** — A zero-downtime deployment switch from `logger v1` to `logger v2` using Kubernetes labels and services, including intentional bug injection and troubleshooting.

| Component | Detail |
|---|---|
| **Namespace** | `staging` |
| **Storage Type** | `emptyDir` |
| **Deployment Strategy** | Blue-Green |
| **Container Image** | `busybox:latest` |
| **v1 Replicas** | 1 |
| **v2 Replicas** | 2 |

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                   staging namespace                      │
│                                                          │
│   ┌──────────────┐        ┌──────────────────────────┐  │
│   │ logger-svc   │──────▶ │   logger-v1 Pod(s)       │  │
│   │ (ClusterIP)  │  v1    │   /log/output.txt        │  │
│   │  port: 80    │        │   emptyDir volume         │  │
│   └──────────────┘        └──────────────────────────┘  │
│          │                                               │
│          │ (Blue-Green Switch: selector → v2)            │
│          │                                               │
│          ▼                                               │
│   ┌──────────────┐        ┌──────────────────────────┐  │
│   │ logger-svc   │──────▶ │   logger-v2 Pod 1        │  │
│   │ (ClusterIP)  │  v2    │   logger-v2 Pod 2        │  │
│   │  port: 80    │        │   /log/output.txt        │  │
│   └──────────────┘        │   emptyDir volume         │  │
│                           └──────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

---

## 💾 Storage Behavior Explanation

This lab uses `emptyDir` volumes, which have specific lifecycle behavior tied to the **Pod** — not the container.

### Scenario 1: Container Crash & Restart

```
Container crashes (kill PID 1)
        │
        ▼
Kubernetes restarts the container (same Pod)
        │
        ▼
✅ emptyDir data is PRESERVED
   /log/output.txt still exists with all previous logs
```

> **Why?** `emptyDir` is bound to the **Pod's lifecycle**, not the container's. A container restart within the same Pod does not destroy the volume.

---

### Scenario 2: Pod Deletion & Recreation

```
kubectl delete pod <pod-name>
        │
        ▼
Deployment controller creates a NEW Pod
        │
        ▼
❌ emptyDir data is LOST
   /log/output.txt starts empty in the new Pod
```

> **Why?** When a Pod is deleted, all associated `emptyDir` volumes are permanently deleted with it. The new Pod created by the Deployment gets a completely fresh, empty volume.

### Summary Table

| Event | emptyDir Data |
|---|---|
| Container crash → restart | ✅ **Preserved** |
| Pod deleted → recreated | ❌ **Lost** |
| Node reboot | ❌ **Lost** |

---

## 📁 Project Structure

```
k8s-lab-4/
├── README.md
└── manifests/
    ├── v1/
    │   └── logger-deployment.yaml      # v1 Deployment (emptyDir @ /log)
    ├── v2/
    │   └── logger-deployment.yaml      # v2 Deployment (fixed, emptyDir @ /log)
    └── service/
        └── logger-service.yaml         # ClusterIP Service (final: selector v2)
```

---

## 🔵🟢 Blue-Green Deployment Steps

### Step 1 — Deploy Logger v1

```bash
kubectl apply -f manifests/v1/logger-deployment.yaml
kubectl get pods -n staging -l app=logger,version=v1
```

Verify the pod is running and writing logs:
```bash
POD=$(kubectl get pods -n staging -l version=v1 -o jsonpath='{.items[0].metadata.name}')
kubectl exec -it $POD -n staging -- cat /log/output.txt
```

---

### Step 2 — Create the Service (pointing to v1)

```bash
kubectl apply -f manifests/service/logger-service.yaml
kubectl get svc -n staging
kubectl get endpoints logger-service -n staging
```

At this point, `logger-service` routes traffic to **v1 pods** via selector `version: v1`.

---

### Step 3 — Deploy Logger v2 (with intentional bug)

```bash
kubectl apply -f manifests/v2/logger-deployment.yaml   # buggy version
kubectl get pods -n staging -l version=v2
```

> ⚠️ One or more pods enter `CrashLoopBackOff` due to wrong `mountPath`.

---

### Step 4 — Perform the Blue-Green Switch

```bash
kubectl patch svc logger-service -n staging \
  -p '{"spec":{"selector":{"version":"v2"}}}'
```

Verify the service now points to v2:
```bash
kubectl get endpoints logger-service -n staging
```

---

### Step 5 — Troubleshoot, Fix & Verify

Diagnose the crash, fix the `mountPath`, re-apply, and confirm both v2 pods are healthy (see [Troubleshooting Section](#-troubleshooting-section) below).

---

## 🔧 Troubleshooting Section

### The Problem: CrashLoopBackOff in logger-v2

After deploying `logger-v2`, pods entered `CrashLoopBackOff`.

---

### Root Cause

The `emptyDir` volume was mounted at the **wrong path**:

```yaml
# ❌ BUGGY — wrong mountPath
volumeMounts:
  - name: log-volume
    mountPath: /var/log/app     # Path does not exist, causes write failure
```

The shell command tried to write to `/var/log/app/output.txt`, but the directory `/var/log/app` didn't exist inside the BusyBox container, causing the process to exit immediately → Kubernetes kept restarting it → `CrashLoopBackOff`.

---

### Diagnosis Commands

```bash
# 1. Get the failing pod name
kubectl get pods -n staging -l version=v2

# 2. Describe the pod to see Events
kubectl describe pod <pod-name> -n staging

# 3. Check container logs for error output
kubectl logs <pod-name> -n staging

# 4. Or use auto-selection
POD=$(kubectl get pods -n staging -l version=v2 -o jsonpath='{.items[0].metadata.name}')
kubectl logs $POD -n staging
kubectl describe pod $POD -n staging
```

**Key output from `kubectl describe`:**
```
State:          Waiting
  Reason:       CrashLoopBackOff
Last State:     Terminated
  Reason:       Error
  Exit Code:    1
```

---

### The Fix

Corrected the `mountPath` to `/log` — the same path the shell command writes to:

```yaml
# ✅ FIXED
volumeMounts:
  - name: log-volume
    mountPath: /log              # Correct path matching the command
```

```bash
# Re-apply the fixed manifest
kubectl apply -f manifests/v2/logger-deployment.yaml

# Monitor rollout
kubectl rollout status deployment/logger-v2 -n staging

# Verify all pods are Running
kubectl get pods -n staging -l version=v2
```

**Expected output:**
```
NAME                         READY   STATUS    RESTARTS   AGE
logger-v2-xxxxxxxxx-aaaaa    1/1     Running   0          1m
logger-v2-xxxxxxxxx-bbbbb    1/1     Running   0          1m
```

---

## 📟 Commands Reference

### Namespace & Setup
```bash
kubectl create namespace staging
```

### Apply Manifests
```bash
kubectl apply -f manifests/v1/logger-deployment.yaml
kubectl apply -f manifests/service/logger-service.yaml
kubectl apply -f manifests/v2/logger-deployment.yaml
```

### Inspect Pods & Deployments
```bash
kubectl get pods -n staging
kubectl get pods -n staging -l app=logger
kubectl get pods -n staging -l version=v1
kubectl get pods -n staging -l version=v2
kubectl get deployments -n staging
kubectl describe pod <pod-name> -n staging
```

### Storage Behavior Testing
```bash
# Exec into pod
POD=$(kubectl get pods -n staging -l version=v1 -o jsonpath='{.items[0].metadata.name}')
kubectl exec -it $POD -n staging -- sh

# Kill container process (simulate crash)
kill 1

# Check log file after restart
kubectl exec -it $POD -n staging -- cat /log/output.txt

# Delete pod to test recreation behavior
kubectl delete pod $POD -n staging
```

### Blue-Green Switch
```bash
# Switch service to v2
kubectl patch svc logger-service -n staging \
  -p '{"spec":{"selector":{"version":"v2"}}}'

# Verify endpoints
kubectl get endpoints logger-service -n staging
kubectl get svc -n staging
```

### Troubleshooting
```bash
kubectl logs <pod-name> -n staging
kubectl describe pod <pod-name> -n staging
kubectl get events -n staging --sort-by=.metadata.creationTimestamp
kubectl rollout status deployment/logger-v2 -n staging
```

### Verification
```bash
POD=$(kubectl get pods -n staging -l version=v2 -o jsonpath='{.items[0].metadata.name}')
kubectl exec -it $POD -n staging -- cat /log/output.txt
```

---

## ✅ Verification & Results

### emptyDir Behavior Confirmed

| Test | Command | Result |
|---|---|---|
| Container crash | `kill 1` inside pod | ✅ Logs preserved after restart |
| Pod deletion | `kubectl delete pod` | ❌ Logs lost in new pod |

### v2 Deployment Health

```
NAME                         READY   STATUS    RESTARTS   AGE
logger-v2-7bff69fb78-62x4g   1/1     Running   0          5m
logger-v2-7bff69fb78-kjshw   1/1     Running   0          5m
```

### Log Output Sample (v2)

```
Tue Jan 14 12:00:10 UTC 2025 - Host: logger-v2-7bff69fb78-kjshw
Tue Jan 14 12:00:20 UTC 2025 - Host: logger-v2-7bff69fb78-kjshw
Tue Jan 14 12:00:30 UTC 2025 - Host: logger-v2-7bff69fb78-62x4g
```

### Service Endpoints (after Blue-Green switch)

```
NAME             ENDPOINTS                       AGE
logger-service   10.244.x.x:80,10.244.x.x:80    15m
```

> Both v2 pod IPs are registered as active endpoints — Blue-Green switch successful ✅

---

<div align="center">

**Lab 4 Completed Successfully** ✅

*Kubernetes Deployment Strategies & Storage — DevOps Learning Path*

</div>
