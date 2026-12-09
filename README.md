# Kronos

A production-grade Kubernetes platform built with **Infrastructure-as-Code**, targeting **Azure Kubernetes Service (AKS)**, **Amazon Elastic Kubernetes Service (EKS)**, and **Google Kubernetes Engine (GKE)** with containerized deployment and **automated CI/CD**.

## Overview

Kronos is an end-to-end Kubernetes deployment solution featuring:

- **Infrastructure**: Multi-cloud Terraform configurations (Azure AKS ready; AWS EKS in progress in `terraform/aws/`; GCP GKE deployment guide included with Terraform planned)
- **Application**: Python Flask app containerized with Docker, deployed to Kubernetes
- **Automation**: Azure DevOps pipeline (`azure-pipelines.yml`) for build, test, and deploy to AKS
- **Production-Ready**: Health checks, resource limits, security context, pod anti-affinity

### Cloud Provider Support

| Cloud | Kubernetes Service | Container Registry | Terraform Path | Status |
|-------|-------------------|-------------------|----------------|--------|
| **Azure** | Azure Kubernetes Service (AKS) | Azure Container Registry (ACR) | [terraform/azure/](terraform/azure/) | Production-ready |
| **AWS** | Amazon EKS (`eks-ue-vervea-cluster`) | Amazon ECR | [terraform/aws/](terraform/aws/) | Work in progress (`cluster.tf` commented out; VPC & IAM defined) |
| **GCP** | Google Kubernetes Engine (GKE) | Artifact Registry | — | Manual `gcloud` setup (Terraform configs not yet implemented) |

## Architecture

### Azure (AKS)

```
┌─────────────────────────────────────────────────────────────┐
│                    Azure Subscription                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────────┐    ┌──────────────────┐              │
│  │  Resource Groups │    │   Container      │              │
│  ├──────────────────┤    │   Registry (ACR) │              │
│  │ • Kronos         │    │ • kronos:latest  │              │
│  │ • Network        │    │ • kronos:buildID │              │
│  │ • Cluster        │    └──────────────────┘              │
│  └──────────────────┘              │                        │
│         │                           │                        │
│  ┌──────▼──────────────────────────▼──────┐               │
│  │         AKS Cluster                     │               │
│  ├─────────────────────────────────────────┤               │
│  │  VNet: 10.0.0.0/16                     │               │
│  │  ┌──────────────────────────────────┐  │               │
│  │  │  Subnet: 10.0.2.0/24 (Nodes)     │  │               │
│  │  │  ┌────────────────────────────┐  │  │               │
│  │  │  │ Kronos Namespace           │  │  │               │
│  │  │  │ ┌──────────────────────┐   │  │  │               │
│  │  │  │ │ Deployment (2 pods)  │   │  │  │               │
│  │  │  │ │ • Pod 1: Flask App   │   │  │  │               │
│  │  │  │ │ • Pod 2: Flask App   │   │  │  │               │
│  │  │  │ └──────────────────────┘   │  │  │               │
│  │  │  │ ┌──────────────────────┐   │  │  │               │
│  │  │  │ │ Service: LoadBalancer│   │  │  │               │
│  │  │  │ │ Port 80 → :5000      │   │  │  │               │
│  │  │  │ └──────────────────────┘   │  │  │               │
│  │  │  └────────────────────────────┘  │  │               │
│  │  └──────────────────────────────────┘  │               │
│  └─────────────────────────────────────────┘               │
│                       │                                     │
│                       ▼                                     │
│              LoadBalancer (Public IP)                      │
│                    http://[IP]                             │
└─────────────────────────────────────────────────────────────┘
```

### AWS (EKS)

```
┌─────────────────────────────────────────────────────────────┐
│                     AWS Account (us-east-1)                  │
├─────────────────────────────────────────────────────────────┤
│  IAM Role: role-eks-vervea        Container Registry (ECR)  │
│  VPC: vpc-ue-vervea (10.0.0.0/16) • <account>.dkr.ecr...    │
│  ├── Subnet A: 10.0.1.0/24 (AZ 0)                           │
│  ├── Subnet B: 10.0.2.0/24 (AZ 1)                           │
│  └── Subnet C: 10.0.3.0/24 (AZ 2)                           │
│         │                                                   │
│         ▼                                                   │
│  EKS Cluster: eks-ue-vervea-cluster (Kubernetes 1.35)       │
│  └── Kronos Namespace (2 Flask pods + LoadBalancer Service) │
└─────────────────────────────────────────────────────────────┘
```

### GCP (GKE)

```
┌─────────────────────────────────────────────────────────────┐
│                        GCP Project                           │
├─────────────────────────────────────────────────────────────┤
│  VPC Network + Subnets             Artifact Registry        │
│         │                          • <region>-docker.pkg.dev│
│         ▼                                    │              │
│  GKE Cluster ◄───────────────────────────────┘              │
│  └── Kronos Namespace (2 Flask pods + LoadBalancer Service) │
└─────────────────────────────────────────────────────────────┘
```

## Prerequisites

### Local Development (All Clouds)

- **Terraform** >= 1.5.0: [Install Terraform](https://www.terraform.io/downloads)
- **kubectl** >= 1.26: [Install kubectl](https://kubernetes.io/docs/tasks/tools/)
- **Docker** (optional, for local testing & image builds): [Install Docker](https://www.docker.com/products/docker-desktop)

### Cloud-Specific CLIs & Accounts

- **Azure**:
  - **Azure CLI**: [Install Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)
  - **Azure subscription** with Contributor or Owner role
- **AWS**:
  - **AWS CLI v2**: [Install AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
  - **AWS account** with IAM permissions for VPC, IAM, EKS, and ECR
  - **HCP Terraform / Terraform Cloud** access (`Vervea` organization, `state-kronos-aws` workspace)
- **GCP**:
  - **Google Cloud CLI (`gcloud`)**: [Install gcloud CLI](https://cloud.google.com/sdk/docs/install)
  - **`gke-gcloud-auth-plugin`**: `gcloud components install gke-gcloud-auth-plugin`
  - **GCP project** with billing enabled and permissions for GKE (`container.googleapis.com`) and Artifact Registry (`artifactregistry.googleapis.com`)

### CI/CD Pipeline (Azure DevOps)

- **Azure DevOps organization** with the project set up
- **Azure Container Registry (ACR)** in your subscription
- **Service connections** in Azure DevOps:
  - Azure Resource Manager connection (for Terraform + kubectl)
  - Docker Registry connection (for ACR push)

## Quick Start

Choose your target cloud provider below to provision the Kubernetes cluster, then follow the shared application deployment steps.

---

### Option A: Azure (AKS)

#### 1. Prepare Azure Prerequisites

```bash
# Login to Azure
az login
az account set --subscription "YOUR_SUBSCRIPTION_ID"

# Create resource group for Terraform remote state
az group create --name rg-terraform-state --location eastasia

# Create storage account for Terraform state
az storage account create \
  --name tfstateaccount \
  --resource-group rg-terraform-state \
  --location eastasia \
  --sku Standard_LRS

# Create storage container
az storage container create \
  --name tfstate \
  --account-name tfstateaccount
```

#### 2. Deploy Azure Infrastructure

```bash
cd terraform/azure

# Initialize Terraform
terraform init

# Review planned changes
terraform plan

# Apply infrastructure
terraform apply
```

**Outputs** (exported for CI/CD):
- `aks_cluster_id`: AKS cluster resource ID
- `kube_config`: Kubernetes configuration
- `resource_group_names`: Created resource groups

#### 3. Get AKS Kubeconfig

```bash
# Download kubeconfig locally
terraform output kube_config > ~/.kube/kronos-config.yaml
export KUBECONFIG=~/.kube/kronos-config.yaml

# Verify cluster access
kubectl get nodes
kubectl get ns
```

---

### Option B: AWS (EKS)

> [!NOTE]
> The AWS configuration in [terraform/aws/](terraform/aws/) currently provisions the VPC (`10.0.0.0/16`), three availability-zone subnets (`10.0.1.0/24`, `10.0.2.0/24`, `10.0.3.0/24`), and the EKS IAM role (`role-eks-vervea`) in `us-east-1`. The `aws_eks_cluster` resource in [terraform/aws/cluster.tf](terraform/aws/cluster.tf) is currently commented out, and compute/node groups (e.g., EKS Auto Mode or managed node groups) must be enabled/added before deploying workloads.

#### 1. Prepare AWS & Terraform Cloud Prerequisites

```bash
# Configure AWS credentials
aws configure
aws sts get-caller-identity

# Authenticate with HCP Terraform / Terraform Cloud (workspace: state-kronos-aws, org: Vervea)
terraform login
```

#### 2. Deploy AWS Infrastructure

1. Review and uncomment the `aws_eks_cluster.eks_ue_vervea_cluster` resource in [terraform/aws/cluster.tf](terraform/aws/cluster.tf) (configured for Kubernetes `1.35` with `API` authentication mode).
2. Run Terraform:

```bash
cd terraform/aws

# Initialize Terraform
terraform init

# Review planned changes
terraform plan

# Apply infrastructure
terraform apply
```

#### 3. Push Image to Amazon ECR & Get EKS Kubeconfig

```bash
# Create ECR repository (once)
aws ecr create-repository --repository-name kronos --region us-east-1

# Authenticate Docker to ECR
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin YOUR_ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com

# Build, tag, and push image
docker build -t YOUR_ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/kronos:latest .
docker push YOUR_ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/kronos:latest

# Update kubeconfig for EKS
aws eks update-kubeconfig --region us-east-1 --name eks-ue-vervea-cluster

# Verify cluster access
kubectl get nodes
```

---

### Option C: GCP (GKE)

> [!NOTE]
> A `terraform/gcp/` directory is not yet included in this repository. Use `gcloud` below to provision GKE and Artifact Registry, then deploy the shared manifests in [k8s/](k8s/).

#### 1. Prepare GCP Prerequisites

```bash
# Authenticate and select project
gcloud auth login
gcloud config set project YOUR_PROJECT_ID
gcloud config set compute/region us-central1

# Enable required APIs
gcloud services enable container.googleapis.com artifactregistry.googleapis.com
```

#### 2. Create GKE Cluster & Artifact Registry

```bash
# Create Artifact Registry repository (once)
gcloud artifacts repositories create kronos-repo \
  --repository-format=docker \
  --location=us-central1 \
  --description="Kronos container images"

# Configure Docker authentication
gcloud auth configure-docker us-central1-docker.pkg.dev

# Build, tag, and push image
docker build -t us-central1-docker.pkg.dev/YOUR_PROJECT_ID/kronos-repo/kronos:latest .
docker push us-central1-docker.pkg.dev/YOUR_PROJECT_ID/kronos-repo/kronos:latest

# Create GKE cluster (Autopilot or Standard)
gcloud container clusters create-auto kronos-gke-cluster \
  --region=us-central1

# Fetch kubeconfig credentials
gcloud container clusters get-credentials kronos-gke-cluster \
  --region=us-central1

# Verify cluster access
kubectl get nodes
```

---

### Deploy Application (All Clouds)

Before applying the Kubernetes manifests, replace `REGISTRY` in [k8s/deployment.yaml](k8s/deployment.yaml) and [k8s/kustomization.yaml](k8s/kustomization.yaml) with your container registry path:
- **Azure (ACR)**: `<your-acr>.azurecr.io`
- **AWS (ECR)**: `<account-id>.dkr.ecr.us-east-1.amazonaws.com`
- **GCP (Artifact Registry)**: `<region>-docker.pkg.dev/<project-id>/<repo>`

```bash
# Option A: Manual deployment with kubectl
kubectl apply -f k8s/

# Option B: Deploy with Kustomize
kubectl apply -k k8s/

# Verify deployment
kubectl get deployment -n kronos
kubectl get svc -n kronos

# Get external IP / hostname (AWS ELB/NLB uses .hostname; AKS/GKE use .ip)
kubectl get svc kronos-app -n kronos -o jsonpath='{.status.loadBalancer.ingress[0]}'
```

### Test the Application

```bash
# Port-forward for local testing
kubectl port-forward svc/kronos-app -n kronos 8080:80

# Visit http://localhost:8080 in your browser
```

## CI/CD Pipeline

### Pipeline Structure

**Triggers**: `main` branch push or pull request

**Stages**:

1. **Build** (parallel)
   - Docker build
   - Push to Azure Container Registry
   
2. **Terraform** (parallel with Build)
   - Terraform plan (all branches)
   - Terraform apply (main only)
   
3. **Deploy** (after Build + Terraform)
   - Get AKS credentials
   - Deploy manifests (namespace, configmap, service, deployment)
   - Verify rollout

### Setting Up Azure DevOps Pipeline

1. **Create service connections** in Azure DevOps:
   ```
   Project Settings → Service Connections → New Service Connection
   ```
   - **Azure Resource Manager** (for Terraform + kubectl)
   - **Docker Registry** (for ACR)

2. **Create pipeline**:
   - New Pipeline → Azure Repos Git
   - Select repository
   - Review and save `azure-pipelines.yml`

3. **Update pipeline variables**:
   - `acrLoginServer`: Your ACR login server (e.g., `myacr.azurecr.io`)
   - `containerRegistry`: Same as above
   - Update service connection names in pipeline YAML

4. **Run pipeline**:
   - Commit to `main` or create a PR
   - Pipeline auto-triggers

## Customization

### Azure

```bash
cd terraform/azure

# Override region variable
terraform plan -var="azure_region=West US 2"
terraform apply -var="azure_region=West US 2"

# Increase node count
terraform plan -var="aks_node_count=3"
terraform apply -var="aks_node_count=3"
```

### AWS

The configuration in [terraform/aws/](terraform/aws/) currently defines parameters directly in the `.tf` files:
- **Region**: `us-east-1` in [terraform/aws/provider.tf](terraform/aws/provider.tf)
- **VPC & Subnets**: `10.0.0.0/16` (`vpc-ue-vervea`) with subnets `10.0.1.0/24`, `10.0.2.0/24`, `10.0.3.0/24` in [terraform/aws/network.tf](terraform/aws/network.tf)
- **EKS Cluster**: `eks-ue-vervea-cluster` (version `1.35`) in [terraform/aws/cluster.tf](terraform/aws/cluster.tf)
- **IAM Role**: `role-eks-vervea` with EKS cluster/compute/storage/networking/load-balancing policies in [terraform/aws/iam.tf](terraform/aws/iam.tf)

### Update App Deployment

Edit [k8s/deployment.yaml](k8s/deployment.yaml):
- Change replica count
- Adjust resource limits
- Modify health check settings

```bash
kubectl apply -f k8s/deployment.yaml
kubectl rollout status deployment/kronos-app -n kronos
```

## Terraform Variables (Azure)

[See variables.tf](terraform/azure/variables.tf) for all customizable Azure parameters:

| Variable | Default | Description |
|----------|---------|-------------|
| `azure_region` | East Asia | Azure region for resources |
| `aks_node_count` | 1 | Number of AKS nodes |
| `aks_vm_size` | Standard_B2ls_v2 | Node VM size |
| `vnet_address_space` | 10.0.0.0/16 | Virtual Network CIDR |

## Monitoring & Debugging

### Check Deployment Status

```bash
# Deployment status
kubectl rollout status deployment/kronos-app -n kronos

# Pod logs
kubectl logs -n kronos -l app=kronos-app -f

# Pod details
kubectl describe pod -n kronos -l app=kronos-app

# Service endpoint
kubectl get svc kronos-app -n kronos
```

### Troubleshooting

**Pods not starting?**
```bash
# Check pod events
kubectl describe pod -n kronos <pod-name>

# Check resource requests vs node capacity
kubectl describe nodes
```

**Service not getting LoadBalancer IP/Hostname?**
```bash
# Cloud LoadBalancers (AKS, EKS, GKE) may take 2-3 minutes to provision
watch kubectl get svc kronos-app -n kronos

# Check service status and events
kubectl describe svc kronos-app -n kronos
```

**Terraform apply fails?**
```bash
# Azure: Check Azure CLI authentication
az account show

# AWS: Check AWS CLI authentication
aws sts get-caller-identity

# Check Terraform state
terraform state list

# Manually refresh state
terraform refresh
```

**GCP kubectl authentication fails?**
```bash
# Verify active project and credentials
gcloud auth list
gcloud config get-value project

# Re-fetch GKE credentials
gcloud container clusters get-credentials kronos-gke-cluster --region=us-central1
```

## Project Structure

```
Kronos/
├── app/                          # Python Flask application
│   ├── app.py                    # Main app entry point
│   ├── requirements.txt          # Python dependencies
│   └── wsgi.py                   # WSGI entry point
├── terraform/
│   ├── aws/                      # AWS infrastructure (EKS - WIP)
│   │   ├── provider.tf           # AWS provider + HCP Terraform state
│   │   ├── network.tf            # VPC + 3 AZ subnets
│   │   ├── iam.tf                # EKS IAM role & policy attachments
│   │   └── cluster.tf            # EKS cluster (currently commented out)
│   └── azure/                    # Azure infrastructure (AKS)
│       ├── provider.tf           # Provider config + HCP Terraform state
│       ├── variables.tf          # Input variables
│       ├── locals.tf             # Local values & naming
│       ├── rg.tf                 # Resource Groups
│       ├── network.tf            # VNet + subnets
│       ├── cluster.tf            # AKS cluster
│       └── outputs.tf            # Exported values
│   # (terraform/gcp/ planned for GKE Terraform automation)
├── k8s/                          # Kubernetes manifests (cloud-agnostic)
│   ├── namespace.yaml            # Kronos namespace
│   ├── configmap.yaml            # App configuration
│   ├── deployment.yaml           # Flask app deployment
│   ├── service.yaml              # LoadBalancer service
│   └── kustomization.yaml        # Kustomize overlay
├── Dockerfile                    # Multi-stage Docker build
├── .dockerignore                 # Docker build exclusions
├── azure-pipelines.yml           # Azure DevOps CI/CD pipeline
└── README.md                     # This file
```

## Clean Up

### Destroy All Resources

```bash
# Remove Kubernetes resources (all clouds)
kubectl delete namespace kronos

# Destroy Azure infrastructure (via Terraform)
cd terraform/azure
terraform destroy

# Destroy AWS infrastructure (via Terraform)
cd terraform/aws
terraform destroy

# Destroy GCP infrastructure (via gcloud)
gcloud container clusters delete kronos-gke-cluster --region=us-central1
gcloud artifacts repositories delete kronos-repo --location=us-central1
```

**Cost**: Destroying the cluster, load balancer, and registry resources prevents ongoing Azure, AWS, and GCP charges.

## Support & Contributing

- **Issues**: Create an issue in the repository
- **Documentation**: Update [README.md](README.md)
- **Testing**: Verify changes on a feature branch before merge

---

**Last Updated**: December 9, 2026
