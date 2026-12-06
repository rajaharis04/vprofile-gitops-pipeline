# vprofile-gitops-pipeline
End-to-end Kubernetes-native GitOps CI/CD pipeline using Terraform, Amazon EKS, Helm, and Argo CD.

# 🚀 End-to-End GitOps CI/CD Pipeline (VProfile Project)

An automated, Kubernetes-native **GitOps pipeline** implementing **Git as the single source of truth** for cloud infrastructure and multi-tier application deployments on AWS EKS.

## 📂 Project Repositories

This project follows the industry-standard multi-repo GitOps pattern:

1. **[vprofile-infra](https://github.com/rajaharis04/vprofile-infra)** — Infrastructure as Code (Terraform) for provisioning AWS resources and Amazon EKS clusters.
2. **[vprofile-helm](https://github.com/rajaharis04/vprofile-helm)** — Helm charts and Kubernetes manifests continuously synced by Argo CD.
3. **[vprofile-app](https://github.com/rajaharis04/vprofile-app)** — Multi-tier Java application source code with CI pipelines for Docker image builds.

## 🛠️ Tech Stack
`AWS EKS` • `Terraform` • `Argo CD` • `Helm` • `Kubernetes` • `Docker` • `CI/CD`
