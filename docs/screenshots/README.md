# Screenshot Capture Checklist

No genuine project screenshots were found in the inspected project tree. This
folder contains capture instructions only; it does not contain fabricated
screenshots or image placeholders. Capture your own images after performing the
corresponding workflow, then save them here with these exact names:

| Filename | What the genuine screenshot should show | Capture guidance |
| --- | --- | --- |
| `application-running.png` | The CloudOps Platform page rendered in a browser. | Open `app/index.html` directly or use the local Docker URL. Show the page title and content; do not imply the static “Running” label is a health check. |
| `docker-container.png` | The project image/container in Docker Desktop or a terminal listing. | Build `cloudops-platform:v1` and run it locally first. Show the image/container name and port mapping; avoid exposing unrelated containers. |
| `kubernetes-pods.png` | The two `cloudops-app` Pods and their actual status. | After applying the manifests to your local Minikube cluster, capture `kubectl get pods -l app=cloudops-app -o wide`. Do not edit the displayed status. |
| `kubernetes-service.png` | The `cloudops-service` NodePort configuration. | Capture `kubectl get service cloudops-service` showing port 80 and NodePort 30080. |
| `terraform-vpc-output.png` | A genuine AWS VPC detail/list view with the project Name tag and CIDR. | Capture only after an authorized apply and actual AWS verification. Review/redact account identifiers and unrelated resources before sharing. |
| `terraform-outputs.png` | Actual `vpc_id` and `vpc_cidr` output from Terraform. | Capture `terraform output` only when the current state contains those outputs. Never capture or publish the state file itself. Redact values if required by your organization's policy. |
| `github-actions-success.png` | A genuine successful run of this repository's `ci-cd.yml` workflow. | Capture the run summary and relevant steps from GitHub Actions after a real run. Do not fabricate a green check or imply that deployment occurred. |

## Safe Capture Notes

- Keep screenshots unaltered with respect to the displayed result; cropping for
  readability is fine, but do not synthesize or change status indicators.
- Remove credentials, tokens, account identifiers, unrelated personal data, and
  Terraform state/plan contents from the capture.
- Do not upload screenshots until they have been reviewed for sensitive
  information.
- No screenshot is evidence of a live AWS/Kubernetes resource unless the
  captured source and current status are genuine and clear.
