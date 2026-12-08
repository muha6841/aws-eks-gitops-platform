# AWS Infrastructure Fundamentals

## Overview

This document describes the foundational AWS infrastructure concepts and design decisions for the AWS EKS GitOps Platform.

## Region Selection

- Target region: `eu-central-1` (Frankfurt)
- Availability Zones: 2
- Rationale: Geographical proximity to Germany and multi-AZ workload distribution.

## Network Design

| Component | CIDR |
|---|---|
| VPC | 10.0.0.0/16 |
| Public subnet 1 | 10.0.1.0/24 |
| Public subnet 2 | 10.0.2.0/24 |
| Private subnet 1 | 10.0.11.0/24 |
| Private subnet 2 | 10.0.12.0/24 |

## Core AWS Services

- VPC: Network isolation and routing.
- EC2: Compute infrastructure for Kubernetes worker nodes.
- EKS: Managed Kubernetes control plane.
- ECR: Container image registry.
- IAM: Identity and access management.
- S3: Object storage and potential remote Terraform state storage.
- EBS: Persistent block storage.
- Secrets Manager: Application secrets management.
- CloudWatch: Infrastructure monitoring and logging.

## Architecture Principles

- Infrastructure as Code using Terraform.
- Multi-AZ infrastructure design.
- Private worker node placement.
- Least-privilege access management.
- Reusable infrastructure modules.
- Automated infrastructure validation and testing.

## Terraform CIDR Calculations

Subnet address ranges are derived from the parent VPC CIDR using Terraform's `cidrsubnet` function.

```hcl
cidrsubnet("10.0.0.0/16", 8, 1)
cidrsubnet("10.0.0.0/16", 8, 2)
cidrsubnet("10.0.0.0/16", 8, 11)
cidrsubnet("10.0.0.0/16", 8, 12)
```

## Deployment Scope

The AWS infrastructure is a target architecture, not a live cloud deployment.

Infrastructure configurations will be validated and mock-tested locally. Kubernetes workloads will be deployed to the local Kind cluster.

No AWS account or paid cloud resources are required for the current implementation.

## References

- [AWS Regions and Availability Zones](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions-availability-zones.html)
- [Amazon VPC Documentation](https://docs.aws.amazon.com/vpc/)
- [Amazon EKS Documentation](https://docs.aws.amazon.com/eks/)
