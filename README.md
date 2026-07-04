# Multi-Cloud GitOps Platform

A Terraform-driven, multi-cloud GitOps platform that provisions Kubernetes environments on AWS and Azure, installs ArgoCD, and demonstrates automated application delivery using GitOps principles.
Built to showcase end-to-end infrastructure provisioning, cross-cloud consistency, and automated deployment workflows.

#### Why This Project Was Built:
To demonstrate a scalable, cloud-agnostic approach to infrastructure and application management using GitOps. It highlights how organizations can:

- Maintain consistent deployment practices across cloud providers

- Use infrastructure as code for full environment reproducibility

- Leverage Git as the single source of truth for both infrastructure and applications

- Automate the entire software delivery lifecycle from code commit to production deployment

#### 1. Bootstrap
AWS: Creates an S3 bucket with versioning and encryption for Terraform state storage.
Azure: Creates a Storage Account and Blob Container with HTTPS enforcement for state management.
Both use local state for the bootstrap itself.

#### 2. Environment
AWS: Provisions a complete EKS cluster with VPC, managed node groups, IAM roles, and an ECR repository. Uses a reusable module and S3 remote state.
Azure: Provisions a complete AKS cluster with Virtual Network, managed identity, and an ACR repository. Uses a reusable module and Azure Storage remote state.

#### 3. ArgoCD
Deploys ArgoCD onto the Kubernetes clusters using Terraform and Helm.
Provides a ready-to-use GitOps controller with external access and automated sync capabilities for managing applications from Git repositories. Retrieves the initial admin password and stores it locally.

#### 4. Hello World GitOps Configuration
Contains Kubernetes manifests (deployment.yaml, service.yaml) and ArgoCD Application definitions for both AWS and Azure clusters. ArgoCD continuously monitors this repository and automatically syncs changes when image tags are updated.

#### 5. CI Pipeline & Application Code
GitHub Actions Workflow: Builds and pushes Docker images to both ECR and ACR, then updates the image tags in the GitOps repository's deployment.yaml files.
Docker Image: A simple "Hello World" Flask application used to test the full CI/CD pipeline.

#### Summary

This project ties together infrastructure provisioning, container platforms, CI/CD, and GitOps into a unified multi-cloud system. It demonstrates how to move from infrastructure setup to fully automated application delivery using consistent, repeatable workflows.