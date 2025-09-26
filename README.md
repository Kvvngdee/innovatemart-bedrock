# Project Bedrock - InnovateMart EKS Deployment

## Architecture Overview
This project deploys a microservices-based retail application on Amazon EKS with the following components:

- **Infrastructure**: AWS VPC, EKS Cluster, RDS (MySQL/PostgreSQL), DynamoDB
- **Application**: Retail store microservices (UI, Catalog, Orders, Carts)
- **Security**: IAM roles with least privilege, developer read-only access
- **Automation**: GitHub Actions CI/CD pipeline

## Quick Start

### Prerequisites
- AWS CLI configured
- Terraform >= 1.5.0
- kubectl
- Git

### Deployment Steps
1. Clone this repository
2. Navigate to terraform directory: `cd terraform`
3. Initialize Terraform: `terraform init`
4. Deploy infrastructure: `terraform apply`
5. Update kubeconfig: `aws eks update-kubeconfig --name innovatemart-eks`
6. Deploy application: `kubectl apply -f k8s-manifests/`

## Accessing the Application
- Application URL: [LoadBalancer URL from kubectl get svc ui]
- Developer access: See docs/developer-access.md

## Architecture Diagram
[Include a simple architecture diagram here]

## Project Structure
project-bedrock/ ├── terraform/ # Infrastructure as Code ├── k8s-manifests/ # Kubernetes manifests ├── .github/workflows/ # CI/CD pipelines ├── docs/ # Documentation └── README.md # This file

Step F2: Test Everything
# Verify infrastructure
terraform plan

# Check EKS cluster
kubectl get nodes

# Check application
kubectl get pods -A

# Test developer access
# (Follow instructions in docs/developer-access.md)
Step F3: Create Final Repository
Initialize git repository
Add all files
Push to GitHub
Test CI/CD pipeline by creating a PR
Document everything in the submission form
Submission Checklist
[ ] Git repository with all code
[ ] EKS cluster running successfully
[ ] Retail store application deployed
[ ] Developer IAM user with read-only access
[ ] CI/CD pipeline working
[ ] Documentation complete
[ ] Bonus tasks (if attempted)
Common Issues and Troubleshooting
EKS cluster creation fails: Check IAM permissions
Application pods not starting: Check node capacity and resources
CI/CD pipeline fails: Verify GitHub secrets are set correctly
