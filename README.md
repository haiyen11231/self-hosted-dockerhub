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

- [minikube](https://minikube.sigs.k8s.io/docs/start/)
- [Virtualbox](https://www.virtualbox.org/wiki/Downloads)

### Setup Instructions
