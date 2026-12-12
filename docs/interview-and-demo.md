# Interview and Project Demo

## Two-Minute Explanation — English

> This is my learning-focused End-to-End CloudOps Platform project. The
> application is a small static HTML and CSS dashboard served by Nginx. I use a
> root Dockerfile to package it into a container image. The GitHub Actions
> workflow runs on pushes and pull requests to `main`, checks that the Dockerfile
> and dashboard exist and that the expected page title is present, then builds
> the image with Docker Buildx. It does not publish the image or deploy it.
>
> I have Kubernetes manifests for a two-replica `cloudops-app` Deployment and a
> NodePort Service on port 30080. They are intended for a local Minikube demo;
> the image needs to be built with the manifest's `cloudops-platform:v1` tag
> and loaded into Minikube. The CI image tag is `cloudops-platform:ci`, so the
> workflow and local cluster are not connected by a registry.
>
> Separately, Terraform declares an AWS VPC in `ap-south-1` with CIDR
> `10.0.0.0/16`, using the `terraform-login` profile and outputs for the VPC ID
> and CIDR. Terraform apply is a manual, operator-controlled step; I do not
> claim that this documentation task created or verified a live VPC.
>
> The project demonstrates how these tools fit together at a basic level. It is
> not a production platform: the dashboard is static, there is no test suite or
> monitoring integration, and CI does not deploy. My next steps would be to add
> automated tests, align image publishing and Kubernetes tags, and improve
> security and observability with reviewed changes.

## Tamil / Tanglish Explanation

> Vanakkam, idhu en learning-focused CloudOps demo project. Oru simple HTML/CSS
> dashboard-ai Nginx container-la serve panren. Root Dockerfile image build
> pannum. GitHub Actions `main` branch push and pull request-la basic file
> checks panni Docker Buildx use panni `cloudops-platform:ci` image build
> pannum; image push-um deployment-um indha workflow-la illa.
>
> Kubernetes manifests-la `cloudops-app` Deployment-ku rendu replicas irukku;
> `cloudops-service` NodePort 30080 use pannudhu. Local Minikube demo panna
> `cloudops-platform:v1` image-ai build panni Minikube-kku load pannanum. CI
> tag-um Kubernetes tag-um different; registry integration innum configure
> pannala.
>
> Terraform config `ap-south-1` region-la `terraform-login` profile use panni
> `10.0.0.0/16` CIDR-oda AWS VPC-ai declare pannudhu. VPC ID, CIDR outputs
> irukku. Apply manual approval-oda dhaan; indha documentation work-la AWS
> resource create pannala, live status-um verify pannala. Idhu production
> platform illa; next step tests, secure image publishing, monitoring, and
> reviewed deployment automation add pannradhu.

## Architecture in Plain Language

1. The developer changes the repository and pushes a branch or opens a pull
   request.
2. GitHub Actions checks a few expected files and builds
   `cloudops-platform:ci`; it does not push or deploy.
3. A separate local workflow can build `cloudops-platform:v1`, load it into
   Minikube, and run the Kubernetes manifests.
4. The Deployment requests two Pods. The Service selects their
   `app: cloudops-app` label and exposes port 80 as NodePort 30080.
5. Terraform is a separate configuration path for one AWS VPC. It is not
   connected to the Kubernetes workflow.

## Why These Technologies Are Used

| Technology | Reason in this project |
| --- | --- |
| HTML/CSS | Keep the sample dashboard small and easy to inspect. |
| Nginx | Serve static files from a lightweight container image. |
| Docker | Package the application and its web server consistently. |
| GitHub Actions | Run repeatable basic checks and build the image on repository events. |
| Docker Buildx | Provide the workflow's Docker builder setup. |
| Kubernetes | Describe replicas and service access declaratively. |
| Minikube | Provide a local cluster option without requiring an AWS Kubernetes cluster. |
| Terraform | Declare the AWS VPC as infrastructure code and expose useful attributes. |
| AWS CLI profile | Let the provider use local profile-based authentication rather than hardcoded keys. |

## Actual Implementation Steps

- The application is at `app/index.html`; the root `Dockerfile` uses
  `nginx:alpine` and copies that file into the Nginx web root.
- The workflow is `.github/workflows/ci-cd.yml`. Its checks and Buildx build
  are configured; a successful GitHub Actions run was not verified while
  preparing these documents.
- Kubernetes specifications are in `k8s/deployment.yaml` and
  `k8s/service.yaml`. They describe the expected image and ports; the manifests
  are not proof of a running cluster.
- Terraform configuration is in `terraform/main.tf`, with outputs in
  `terraform/outputs.tf`. It declares a VPC but does not establish that a live
  AWS resource exists.
- A Terraform format check was recorded as passing in project history.
  Terraform apply, Kubernetes deployment, AWS CLI verification, and Docker
  runtime commands are not claimed as executed.

## Suggested Live Demo Sequence

Use only your own authorized environment and confirm the active account and
cluster before changing resources.

1. Open `app/index.html` in a browser and explain that “Running” is static
   display text, not a monitored health check.
2. Show the root Dockerfile. Optionally build and run it:

   ```shell
   docker build -t cloudops-platform:v1 .
   docker run --rm -p 8080:80 cloudops-platform:v1
   ```

3. If Minikube is available, show the image load, manifests, Pods, and Service:

   ```shell
   minikube image load cloudops-platform:v1
   kubectl apply -f k8s/
   kubectl get pods,services
   minikube service cloudops-service --url
   ```

4. Show `.github/workflows/ci-cd.yml` and, only if a genuine run exists, its
   Actions logs. Explain that it builds but does not push or deploy.
5. Show `terraform/main.tf` and `terraform/outputs.tf`. Discuss the manual
   `plan`/`apply` flow without applying infrastructure during an interview
   unless you have explicit authorization and have reviewed the plan.

These are demo suggestions, not commands verified as run for this documentation
work. Do not present an unrun workflow, cluster, or AWS resource as successful.

## Sample Interview Questions

**What does the CI workflow do?**  
It checks that the Dockerfile and dashboard are present, checks the expected
HTML title, and builds `cloudops-platform:ci` with Buildx. It does not push or
deploy.

**Why does the Kubernetes manifest use `cloudops-platform:v1` while CI builds
`cloudops-platform:ci`?**  
The current workflow does not publish an image. The Kubernetes manifest is
intended for a local image loaded into Minikube. The tags must be coordinated
if registry publishing is added later.

**Why use `imagePullPolicy: IfNotPresent`?**  
It allows a node to use the exact image tag already present locally, which is
useful for a Minikube demo. The image still needs to exist on that node or be
available from a registry.

**What does the NodePort do?**  
It exposes the Service on node port 30080. For Minikube, `minikube service
cloudops-service --url` is a convenient way to obtain a local URL.

**What does Terraform create?**  
The configuration declares one VPC with CIDR `10.0.0.0/16` and a Name tag.
Terraform only creates it after an operator reviews and approves `terraform
apply`; I do not infer a live resource from the configuration alone.

**How are AWS credentials handled?**  
The provider selects the local `terraform-login` profile. Credentials are not
stored in the repository; the profile must be configured securely outside the
code.

**How would you investigate `ImagePullBackOff`?**  
Check the image name/tag and Pod Events with `kubectl describe pod`. In
Minikube, confirm the matching image was built and loaded into the cluster.

**Is this production-ready?**  
No. It is a small learning/demo project. It lacks automated application tests,
image publishing, deployment automation, health probes, production networking,
and monitoring integration.

## Challenges and Practical Lessons

- **Different image tags:** CI builds `cloudops-platform:ci`, while Kubernetes
  expects `cloudops-platform:v1`. The local demo must build/load the expected
  tag; a future registry workflow should align versioning deliberately.
- **Configuration is not runtime proof:** Terraform and Kubernetes files
  describe desired resources but do not prove that AWS or a cluster has applied
  them. Verify state and runtime separately.
- **Credentials and state need care:** Use profile-based AWS access and keep
  state, variable files, and credentials out of Git and screenshots.
- **Static display versus monitoring:** The page shows status and CloudWatch
  labels, but real health and monitoring require separate implementations.

## Limitations and Next Steps

Current limitations include a static dashboard, basic CI checks, no image
registry push, no automated deployment, a simple local Kubernetes setup, and
only a VPC in Terraform. Potential next steps are automated tests and config
validation, coordinated image publishing, security-reviewed deployment
automation, health probes and resource controls, and monitoring that is
actually implemented and verified.
