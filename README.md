A local cloud-native DevOps platform demonstrating Infrastructure as Code, Kubernetes, GitOps, CI/CD, security and observability.
Under active development.
This project aims to demonstrate the design and implementation of a production-oriented Kubernetes platform using Terraform, Docker, Kubernetes, Helm, Argo CD and GitHub Actions.

The platform is developed and tested locally using Kind, with infrastructure configurations targeting Amazon Web Services (AWS).
Category	Technologies
Cloud Infrastructure	AWS EKS, VPC, IAM, ECR
Infrastructure as Code	Terraform
Containerization	Docker
Kubernetes	Kind, Amazon EKS (target)
Application	Python, FastAPI
CI/CD	GitHub Actions
GitOps	Argo CD
Package Management	Helm
Security	Trivy, External Secrets Operator
Observability	Prometheus, Grafana
- Develop reusable Terraform modules for AWS infrastructure.
- Build a reproducible local Kubernetes environment.
- Implement automated CI/CD pipelines.
- Deploy applications using GitOps principles.
- Implement container security and secrets management.
- Configure monitoring and observability.
- Document architecture, deployment and operational procedures.
The local environment uses Docker Desktop and Kind to develop and test Kubernetes workloads without incurring cloud infrastructure costs.
Terraform configurations will target AWS VPC, IAM, EKS and ECR infrastructure.

Live AWS deployment is outside the current project scope. AWS configurations will be validated and mock-tested locally.
- Git
- Docker
- Terraform
- kubectl
- Kind
- Helm
- AWS CLI
- Python
- Development environment setup
- Terraform fundamentals
- Repository structure
- Local Kubernetes cluster
- AWS infrastructure modules
- Local AWS service emulation
- Application development
- Helm charts
- CI/CD pipelines
- GitOps with Argo CD
- Security and secrets management
- Monitoring and observability
- Deployment documentation
This is an independent personal portfolio project. It uses original configurations and synthetic application data.
This project is licensed under the MIT License.
