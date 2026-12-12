# End-to-End CloudOps Platform

![HTML5 dashboard](https://img.shields.io/badge/UI-HTML5%20%2F%20CSS-orange?logo=html5&logoColor=white)
![Docker](https://img.shields.io/badge/Container-Docker-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Orchestration-Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Infrastructure-Terraform-7B42BC?logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

A learning-focused CloudOps project that packages a static dashboard in an Nginx
container, defines a local Kubernetes deployment, and describes an AWS VPC with
Terraform. A GitHub Actions workflow performs basic checks and builds an image;
it does not publish the image or deploy the application.

**Repository:** [obuli007/end-to-end-cloudops-platform](https://github.com/obuli007/end-to-end-cloudops-platform)

## Overview

The project brings together a small web application and representative DevOps
configuration:

- A static HTML/CSS dashboard served by Nginx.
- A Dockerfile that packages the dashboard.
- A GitHub Actions workflow for basic validation and a non-publishing image build.
- Kubernetes Deployment and NodePort Service manifests intended for local Minikube use.
- Terraform configuration for one AWS VPC and outputs for its ID and CIDR.

The repository describes these building blocks; it does not, by itself, prove
that a Minikube workload or AWS VPC is currently running. No AWS/Kubernetes
deployment is performed by the CI workflow.

## Objectives

- Keep application, container, CI, Kubernetes, and infrastructure-as-code files
  in a clear project structure.
- Demonstrate a repeatable container build from the root Dockerfile.
- Keep cloud credentials out of source code by using an AWS CLI profile.
- Make local Kubernetes and Terraform workflows understandable and reviewable.
- Distinguish configuration from resources that have actually been deployed.

## Architecture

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

The current GitHub Actions workflow checks project files and builds
`cloudops-platform:ci` with `push: false`. It does **not** push to Docker Hub or
deploy to AWS or Kubernetes. The Kubernetes manifest refers to
`cloudops-platform:v1`; for a local Minikube demo, build and load that tag
separately. Terraform describes a VPC, but the existence of a live VPC has not
been verified as part of this documentation work.

For the standalone diagram, see [docs/architecture.md](docs/architecture.md).

## Technology Stack

| Technology | Use in this project |
| --- | --- |
| HTML and CSS | Render the static CloudOps dashboard. |
| Nginx | Serve `app/index.html` from the container. |
| Docker and Buildx | Build the root Dockerfile into a container image. |
| GitHub Actions | Run file checks and a Docker image build on pushes and pull requests to `main`. |
| Kubernetes | Deployment and NodePort Service manifests for the application. |
| Minikube | Suggested local Kubernetes environment; deployment is not automated by CI. |
| Terraform | Declare an AWS VPC and expose its ID and CIDR as outputs. |
| AWS provider / AWS CLI profile | Configure Terraform for `ap-south-1` using profile `terraform-login`, without embedding keys. |

## Features and Implementation

- **Dashboard:** `app/index.html` is static HTML and CSS. Its “Application
  Status: Running” text is presentation content, not a live health check.
- **Container:** `Dockerfile` uses `nginx:alpine`, copies the dashboard into the
  Nginx web root, and serves it on container port 80.
- **CI:** `.github/workflows/ci-cd.yml` runs on pushes and pull requests to
  `main`, checks the Dockerfile and dashboard title, sets up Buildx, and builds
  `cloudops-platform:ci`. Image publishing and deployment are disabled.
- **Kubernetes:** `k8s/deployment.yaml` declares two replicas of
  `cloudops-platform:v1`; `k8s/service.yaml` selects `app: cloudops-app` and
  exposes port 80 as NodePort 30080.
- **Terraform:** `terraform/main.tf` declares an AWS VPC with CIDR
  `10.0.0.0/16` and Name tag `end-to-end-cloudops-vpc`. The provider uses
  `ap-south-1` and profile `terraform-login`. `terraform/outputs.tf` exposes the
  VPC ID and CIDR. No Terraform apply is performed by CI.
- **Displayed technologies:** The dashboard also lists AWS, GitHub Actions, and
  CloudWatch. CloudWatch is not integrated in the current code.

### Run the Dashboard Locally

Open `app/index.html` directly in a browser. To serve it in the container, from
the project root:

```bash
docker build -t cloudops-platform:v1 .
docker run --rm -p 8080:80 cloudops-platform:v1
```

Then open `http://localhost:8080`. These are usage examples; they are not
reported as commands run during this documentation task.

### Project Structure

```text
end-to-end-cloudops-platform/
├── .github/
│   └── workflows/
│       └── ci-cd.yml
├── app/
│   └── index.html
├── docs/
│   ├── architecture.md
│   ├── interview-and-demo.md
│   ├── kubernetes-troubleshooting.md
│   ├── screenshots/
│   │   └── README.md
│   └── terraform-guide.md
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
├── terraform/
│   ├── .terraform.lock.hcl
│   ├── main.tf
│   └── outputs.tf
├── .gitignore
├── Dockerfile
└── README.md
```

Generated Terraform state and provider-cache files are intentionally omitted
from this source tree. `.gitignore` excludes `.terraform/`, state files, and
variable files; `.terraform.lock.hcl` is not ignored and should remain
version-controlled. Treat state and plan output as sensitive and never publish
their contents.

## Local Application and Kubernetes Access

For a local Minikube walkthrough, build the image using the tag expected by the
manifest, load it into Minikube, and apply the manifests:

```bash
minikube start
docker build -t cloudops-platform:v1 .
minikube image load cloudops-platform:v1
kubectl apply -f k8s/
kubectl get pods,services
minikube service cloudops-service --url
```

Use the URL printed by `minikube service`. These commands are provided as a
local demo sequence; they were not run as part of creating this documentation.
See [docs/kubernetes-troubleshooting.md](docs/kubernetes-troubleshooting.md)
for status checks and common image/startup issues.

## Screenshots

No genuine project screenshots were present in the inspected project tree.
Capture your own screenshots and add them under `docs/screenshots/`; the exact
filenames and capture guidance are in
[docs/screenshots/README.md](docs/screenshots/README.md). No placeholder or
fabricated images are included.

## Terraform Guide

Terraform configuration, safe command order, outputs, and state-file handling
are described in [docs/terraform-guide.md](docs/terraform-guide.md). The AWS
configuration declares a VPC; do not interpret that declaration as proof that
the VPC exists in an AWS account. The documentation task did not inspect state
contents or verify live AWS resources.

## Limitations

- The dashboard is static and has no API, database, authentication, or live
  health endpoint.
- The “Running” status and CloudWatch label are display text; there is no
  CloudWatch integration.
- CI performs only basic file checks and a Docker build. It does not run an
  application test suite, push an image, or deploy.
- The CI tag `cloudops-platform:ci` differs from the Kubernetes image tag
  `cloudops-platform:v1`; local Minikube use requires building/loading the
  latter or a future coordinated tagging/publishing change.
- Kubernetes configuration is for a simple local demo. There are no
  ingress, TLS, resource limits, probes, or production cluster provisioning.
- Terraform currently declares only a VPC and outputs. No subnet, routing,
  Kubernetes cluster, or application deployment is defined in Terraform.
- No live AWS resource status or successful GitHub Actions run was verified
  while preparing these documents.

## Future Improvements

- Add automated HTML/container tests and YAML/Terraform validation to CI.
- Align image tags across CI and Kubernetes; add registry publishing only with
  explicit credentials and release controls.
- Add health/readiness probes, resource requests/limits, and an ingress or
  suitable local access pattern.
- Extend Terraform with reviewed network components and a secure remote state
  backend if the project scope requires them.
- Add monitoring integration only after implementing and verifying it.
- Capture genuine screenshots after each local workflow has been run.

## Additional Documentation

- [Architecture diagram](docs/architecture.md)
- [Terraform guide](docs/terraform-guide.md)
- [Kubernetes troubleshooting](docs/kubernetes-troubleshooting.md)
- [Interview and demo guide](docs/interview-and-demo.md)
- [Screenshot capture checklist](docs/screenshots/README.md)

## Command Reference

**Execution labels:** “Actually executed” reflects available workspace history;
“Configured, execution unconfirmed” means the command is in the workflow but a
successful Actions run was not verified; rows marked “optional example, not
run” have no execution recorded in the available session history and do not
rule out earlier commands run manually by the project owner.

| Tool/Category | Command | Simple Explanation | Purpose/When to Use |
| --- | --- | --- | --- |
| Git — actually attempted | `git -C <project-root> status --short --branch` | Shows changed files and branch. The local inspection reported no Git metadata at that time. | Check local repository state before committing. |
| Git — optional example, not run | `git clone https://github.com/obuli007/end-to-end-cloudops-platform.git` | Clones the supplied repository URL. | Use when you need a fresh checkout. |
| Git — optional example, not run | `git add README.md docs/` | Stages the documentation changes. | Review and stage documentation before committing. |
| Git — optional example, not run | `git commit -m "docs: add project documentation"` | Creates a local commit. | Save reviewed documentation changes in Git history. |
| Git/GitHub — optional example, not run | `git push origin main` | Pushes the local `main` branch to the remote. | Use only if this is your intended branch and repository policy permits it; a push can trigger CI. |
| GitHub Actions — configured, execution unconfirmed | `uses: actions/checkout@v4` | Checks out repository source in the runner. | First workflow step in `ci-cd.yml`. |
| GitHub Actions — configured, execution unconfirmed | `uses: docker/setup-buildx-action@v3` | Sets up Docker Buildx. | Builder setup step in `ci-cd.yml`. |
| GitHub Actions — configured, execution unconfirmed | `uses: docker/build-push-action@v6` with `push: false` | Builds the image without publishing it. | Workflow build step; tag is `cloudops-platform:ci`. |
| GitHub Actions — configured, execution unconfirmed | `test -s Dockerfile` | Checks that the root Dockerfile is non-empty. | First file check in `ci-cd.yml`. |
| GitHub Actions — configured, execution unconfirmed | `test -s app/index.html` | Checks that the dashboard file is non-empty. | File check in `ci-cd.yml`. |
| GitHub Actions — configured, execution unconfirmed | `grep -q "<title>CloudOps Platform</title>" app/index.html` | Checks for the expected HTML title. | Basic dashboard validation in `ci-cd.yml`. |
| GitHub CLI — optional example, not run | `gh run list --workflow ci-cd.yml` | Lists recent runs of this workflow. | Review real Actions runs after the workflow has been triggered. |
| Docker — optional example, not run | `docker build -t cloudops-platform:v1 .` | Builds the root Dockerfile and tags the image for the Kubernetes manifest. | Prepare the local Minikube image. |
| Docker — optional example, not run | `docker run --rm -p 8080:80 cloudops-platform:v1` | Runs the container and maps host port 8080 to container port 80. | Preview the dashboard at `http://localhost:8080`. |
| Docker — optional example, not run | `docker image ls cloudops-platform` | Lists local images matching the project name. | Check whether a local image tag exists. |
| Docker — optional example, not run | `docker ps` | Lists running containers. | Verify a locally started dashboard container. |
| Minikube — optional example, not run | `minikube start` | Starts a local Kubernetes cluster. | Prepare a local cluster for the manifests. |
| Minikube — optional example, not run | `minikube status` | Displays local cluster status. | Confirm Minikube is running before applying resources. |
| Minikube — optional example, not run | `minikube image load cloudops-platform:v1` | Loads the locally built image into Minikube. | Make the manifest's `IfNotPresent` image available to the cluster. |
| Minikube — optional example, not run | `minikube service cloudops-service --url` | Prints a URL for the NodePort Service. | Access the application from a local browser. |
| Minikube — optional example, not run | `minikube ip` | Prints the Minikube node IP. | Use with NodePort 30080 when that address is reachable from the host. |
| Kubernetes — optional example, not run | `kubectl apply -f k8s/` | Applies the Deployment and Service manifests to the current cluster. | Local demo deployment; verify the selected cluster/context first. |
| Kubernetes — optional example, not run | `kubectl get deployment,pods,services` | Lists the Deployment, pods, and Services. | Check rollout and service status. |
| Kubernetes — optional example, not run | `kubectl get pods -l app=cloudops-app -o wide` | Lists selected application pods and node placement. | Confirm both replicas are scheduled and inspect pod status. |
| Kubernetes — optional example, not run | `kubectl config current-context` | Prints the active Kubernetes context. | Confirm the target cluster before changing it. |
| Kubernetes — optional example, not run | `kubectl get pods --show-labels` | Lists Pods with their labels. | Verify the Service selector matches the application Pods. |
| Kubernetes — optional example, not run | `kubectl get events --sort-by=.lastTimestamp` | Lists recent cluster events. | Investigate scheduling and container startup issues. |
| Kubernetes — optional example, not run | `kubectl describe deployment cloudops-app` | Shows Deployment status and events. | Inspect rollout and replica details. |
| Kubernetes — optional example, not run | `kubectl describe service cloudops-service` | Shows Service selector, ports, and endpoints. | Diagnose NodePort or selector issues. |
| Kubernetes — optional example, not run | `kubectl describe pod <pod-name>` | Shows pod events and configuration. | Investigate Pending, image-pull, or startup problems. |
| Kubernetes — optional example, not run | `kubectl logs <pod-name>` | Displays a pod's container logs. | Diagnose application startup or runtime failures. |
| Kubernetes — optional example, not run | `kubectl logs <pod-name> --previous` | Displays logs from the previous container instance when available. | Diagnose a container that has restarted. |
| Kubernetes — optional example, not run | `kubectl rollout status deployment/cloudops-app` | Waits for the Deployment rollout status. | Confirm whether the desired replicas become ready. |
| Kubernetes — optional example, not run | `kubectl rollout restart deployment/cloudops-app` | Restarts the Deployment's pods. | Refresh pods after a local image/configuration update. |
| Terraform — actually executed | `terraform fmt -check main.tf outputs.tf` | Checks formatting without changing files; it passed in the available project history. | Run from the `terraform/` directory to check HCL formatting. |
| Terraform — prior initialization artifacts present; exact run unverified | `terraform init` | Initializes the working directory and provider plugins. | Existing lock/cache artifacts suggest prior initialization; use for a fresh working directory. |
| Terraform — optional example, not run | `terraform validate` | Checks Terraform syntax and internal references. | Validate configuration after initialization. |
| Terraform — optional example, not run | `terraform plan` | Previews proposed infrastructure changes. | Review the plan before any apply. |
| Terraform — optional example, not run | `terraform apply` | Prompts to create/update declared infrastructure. | Only after reviewing the plan and confirming AWS account, profile, and cost/scope. |
| Terraform — optional example, not run | `terraform output` | Displays configured outputs from the current state. | After the VPC is represented in the state. |
| Terraform — optional example, not run | `terraform destroy` | Prompts to remove resources tracked in the current state. | Destructive cleanup only after confirming ownership, dependencies, and state. |
| AWS CLI — optional example, not run | `aws ec2 describe-vpcs --filters Name=tag:Name,Values=end-to-end-cloudops-vpc --region ap-south-1 --profile terraform-login --output table` | Lists VPCs matching the Name tag with the selected region/profile. | Verify a VPC after it has been provisioned; no result is assumed here. |
