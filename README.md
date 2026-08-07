# Local Docker Hub on K8s

This project sets up a **self-hosted Docker Hub-like environment on Kubernetes**. It is designed to illustrate how **container image distribution** works behind the scenes and **the core technologies** that support it.

The goal is to provide hands-on experience with building and running a local image registry on Kubernetes. By working through this project, you will gain a deeper understanding of the **mechanisms and components** that power Docker Hub, including how images are stored, distributed, and managed in a Kubernetes-based environment.

---

## 📌 Features

- **Docker Registry** – self-hosted container image registry
- **Redis** – caching layer for improved performance
- **Retention Script** – simple Golang script to clean up old images based on policy
- **Ingress with TLS** – self-signed certificates for secure access
- **CI/CD** – GitHub Actions for YAML linting and validation

---

## 📂 Repository Structure

```
self-hosted-dockerhub/
├── docker-registry/      # YAML manifests for setting up Docker registry
├── redis/                # YAML manifests for Redis service
├── retention-script/     # Golang cleanup script for old images
├── ingress-certs/        # Self-signed TLS certificates for ingress
└── .github/              # GitHub Actions for linting
```

---

## 🚀 Getting Started

### Prerequisites

- [Docker](https://docs.docker.com/engine/install/)
- [kubectl]()
- [minikube](https://minikube.sigs.k8s.io/docs/start/)

### Setup Instructions

---

## 🧠 Main Tasks

- Write the Kubernetes deployment manifest to run Docker Registry in Kubernetes with at least the following resources deployment, service, persistent volume claim, garbage collect cron job, ingress, secret (if needed).

- Make sure Docker Registry uses Redis for cache and look into the possibility to run 2 replicas of Docker Registry for redundancy.

- Record any issues you encounter. You’re also welcome to list improvement ideas for the service that are outside the scope of this assignment.

**Optional (stretch) task**

- Write a script that implements Docker Registry retention. In the registry, we might have many repositories with different tags
  - serviceA:tag1, serviceA:tag2, serviceA:v7, service:latest
  - serviceB:v3, serviceB:v1
  - etc.

- The retention job/script should be able to work with different retention settings: For example:
  - Retain only the last 5 images of serviceA
  - Retain only the last 3 images of serviceB
  - Retain only the last X images of serviceY

Feel free to choose any language and method to periodically run the retention job.

---

## ✅ To-Do List (Progress: 0/0)

### Core Tasks

- [ ] **Write Kubernetes Deployment Manifest**
  - [ ] Create **Deployment** for Docker Registry
  - [ ] Create **Service** to expose the registry internally
  - [ ] Create **PersistentVolumeClaim (PVC)** for image storage
  - [ ] Configure **Ingress** for external access
  - [ ] Add **Secret** for credentials (if needed)
  - [ ] Configure **Redis** as a cache backend for the registry
  - [ ] Run **2 replicas** of Docker Registry for redundancy and availability

### Maintenance

- [ ] Create a **CronJob** for **garbage collection** to clean up unused images
- [ ] Verify garbage collection runs correctly and does not affect active images

### Testing & Documentation

- [ ] Test pulling/pushing images to the registry
- [ ] Verify Redis caching behavior
- [ ] Confirm both replicas are functioning properly behind the service
- [ ] Record any issues encountered during setup or testing
- [ ] List potential improvement ideas beyond the scope of this assignment

### Optional: Image Retention Script

- [ ] Write a script to implement Docker Registry retention policy
- [ ] Allow custom retention settings per repository
- [ ] Schedule the retention job periodically (e.g., CronJob or external scheduler)
- [ ] Test the script and ensure it safely deletes old images

Choose any suitable language (e.g., Go, Python, Bash)
