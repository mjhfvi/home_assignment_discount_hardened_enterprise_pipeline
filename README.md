# DevSecOps Technical Assignment: Hardened Enterprise Pipeline - Bank Discount

The goal is to build a Git repository from scratch that implements a secure, automated CI/CD pipeline for an internal banking service.

## Assignment Details in [ASSIGNMENT.md](./documents/ASSIGNMENT.md)

## Answers Details in [ASSIGNMENT.md](./DECISIONS.md)

**Deliverable**: A link to a Git repository (GitHub, GitLab, or Bitbucket) containing your application stub, IaC templates, pipeline configuration, and a DECISIONS.md file.

## Tools I used in this Project

- Github Actions
  - Linux Runners [Setup:](./documents/GITHUB_ACTIONS.md)
- Pre-commit
  - multiple security tools
  - multiple lint tools
- Python
- Dockerfile
- Kubernetes
  - helm
  - helmfile

## Create Python Application

kubectl create namespace custom
kubectl --namespace custom -f ./manifests/custom/generic/configurations/database-setup.yaml apply
kubectl --namespace custom -f ./manifests/custom/generic/configurations/database-credentials.yaml apply
helm --namespace custom install python-app oci://ghcr.io/helmforgedev/helm/generic -f ./manifests/custom/generic/values.yaml
