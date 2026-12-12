# Project Architecture

## Diagram

```mermaid
flowchart LR
    Dev["Developer"]
    Repo["GitHub repository"]
    CI["GitHub Actions<br/>file checks + Docker Buildx build"]
    CIImage["cloudops-platform:ci<br/>push: false"]
    LocalBuild["Local Docker build<br/>cloudops-platform:v1"]
    Load["Load image into Minikube"]
    Deploy["Kubernetes Deployment<br/>cloudops-app · 2 replicas"]
    Pods["Application Pods<br/>Nginx · port 80"]
    Service["Service<br/>NodePort 30080"]
    Browser["Browser via Minikube"]

    Dev --> Repo --> CI --> CIImage
    Dev --> LocalBuild --> Load --> Deploy --> Pods --> Service --> Browser

    subgraph AWS["Separate, operator-controlled infrastructure path"]
        TF["Terraform configuration"]
        Apply["Manual Terraform plan/apply"]
        VPC["AWS VPC<br/>ap-south-1 · 10.0.0.0/16"]
        TF --> Apply --> VPC
    end
    Dev -. "runs separately; not CI deployment" .-> TF
```

## Flow and Scope

1. A developer pushes code or opens a pull request targeting `main`.
2. The workflow at `.github/workflows/ci-cd.yml` checks the root Dockerfile and
   dashboard title, sets up Docker Buildx, and builds `cloudops-platform:ci`
   with `push: false`.
3. This workflow does **not** publish the image to Docker Hub or another
   registry. It does **not** deploy to AWS or Kubernetes.
4. For a local Minikube demo, a developer separately builds the
   `cloudops-platform:v1` tag expected by `k8s/deployment.yaml`, loads it into
   Minikube, and applies the Deployment and Service manifests.
5. The Service exposes port 80 through NodePort 30080 for local access.
6. Terraform is a separate, operator-controlled path. `terraform/main.tf`
   declares one AWS VPC in `ap-south-1`; provisioning requires a deliberate
   Terraform apply using the configured `terraform-login` profile.

The diagram shows configuration and intended paths, not verified live
infrastructure. The documentation work did not run Terraform apply or deploy a
Kubernetes workload.

## Main Components

| Component | Current configuration |
| --- | --- |
| Dashboard | Static HTML/CSS at `app/index.html`, served by Nginx. |
| Container image | Root `Dockerfile`; CI tag `cloudops-platform:ci`; Kubernetes manifest tag `cloudops-platform:v1`. |
| CI workflow | Triggers on push and pull request to `main`; validation and image build only. |
| Deployment | `cloudops-app`, two replicas, container port 80, selector `app: cloudops-app`. |
| Service | `cloudops-service`, NodePort, service/target port 80, node port 30080. |
| Terraform | One `aws_vpc.main` declaration, CIDR `10.0.0.0/16`, Name tag `end-to-end-cloudops-vpc`; outputs `vpc_id` and `vpc_cidr`. |

The dashboard's “Application Status: Running” and CloudWatch label are static
page content; neither is backed by a health check or monitoring integration.
