# Kubernetes Troubleshooting

## What Is Configured

The current manifests are intended for a simple local Kubernetes/Minikube demo:

- `k8s/deployment.yaml` uses `apps/v1`, Deployment name `cloudops-app`, two
  replicas, selector/Pod label `app: cloudops-app`, container name
  `cloudops-container`, image `cloudops-platform:v1`, and port 80.
- `imagePullPolicy: IfNotPresent` tells Kubernetes to use a matching image
  already available on the node when possible; otherwise it attempts to pull
  the image.
- `k8s/service.yaml` defines `cloudops-service` as a NodePort Service selecting
  `app: cloudops-app`, with service and target port 80 and node port 30080.
- The GitHub Actions workflow builds `cloudops-platform:ci` only. It does not
  publish that image or deploy it. The local Kubernetes image tag is
  `cloudops-platform:v1`.

The commands below are **general troubleshooting examples**, not evidence that
a cluster was started or these commands were executed. Check your current
`kubectl` context before changing a cluster.

## Suggested Local Start

From the project root, a local Minikube demo can follow this sequence:

```shell
minikube start
docker build -t cloudops-platform:v1 .
minikube image load cloudops-platform:v1
kubectl apply -f k8s/
kubectl rollout status deployment/cloudops-app
kubectl get pods -l app=cloudops-app -o wide
kubectl get service cloudops-service
minikube service cloudops-service --url
```

Build and load the exact tag referenced by the Deployment. A CI image build is
not automatically available to Minikube because the workflow uses a different
tag and does not push to a registry.

## Check Pod and Service State

```shell
kubectl get deployment cloudops-app
kubectl get pods -l app=cloudops-app -o wide
kubectl get service cloudops-service
kubectl describe deployment cloudops-app
kubectl describe service cloudops-service
kubectl get events --sort-by=.lastTimestamp
```

The expected steady state is two ready replicas and a Service showing
`80:30080/TCP`. Actual status depends on the cluster, image availability, and
node health.

To access the application, use the URL printed by:

```shell
minikube service cloudops-service --url
```

Alternatively, on setups where the NodePort is reachable from the host, use
`http://<MINIKUBE_IP>:30080`; obtain the node address with `minikube ip`.

## Common Pod Statuses

| Status | What it usually means | Checks and next steps |
| --- | --- | --- |
| `Pending` | The scheduler has not placed the Pod, or a prerequisite is unavailable. | Run `kubectl describe pod <pod-name>` and inspect Events for scheduling, capacity, or volume messages. |
| `ContainerCreating` | The node is preparing the container, network, or storage. | Wait briefly, then inspect `kubectl describe pod <pod-name>` and recent events. |
| `ErrImagePull` | An image pull failed. | Check the exact image name/tag, registry reachability, and whether the image was loaded into the Minikube node. |
| `ImagePullBackOff` | Kubernetes is retrying after image-pull failures. | Resolve the underlying pull error; check `cloudops-platform:v1` and run `minikube image load cloudops-platform:v1` after building it locally. |
| `CrashLoopBackOff` | The container starts and repeatedly exits. | Read current and previous logs, inspect Pod events, and verify the image starts Nginx in the foreground. |

`IfNotPresent` is not a registry-publishing mechanism. It only avoids a pull
when the exact image tag already exists on the selected node. `cloudops-platform:ci`
and `cloudops-platform:v1` are different tags.

## Logs and Targeted Investigation

Get the Pod name first:

```shell
kubectl get pods -l app=cloudops-app
```

Then inspect the Pod and logs:

```shell
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl logs <pod-name> --previous
```

`--previous` is useful when the current container has restarted and its previous
instance's logs are available. Also review Events near the bottom of
`kubectl describe` output.

## Service Access and Rollout

Confirm the selector matches the Pod labels:

```shell
kubectl get pods --show-labels
kubectl describe service cloudops-service
```

If the Service has no endpoints, compare its selector (`app: cloudops-app`)
with the labels on the Deployment's Pods. To restart the Deployment after a
local image update:

```shell
kubectl rollout restart deployment/cloudops-app
kubectl rollout status deployment/cloudops-app
```

Before restarting, rebuild and reload the expected image tag. With
`IfNotPresent`, reusing the same tag may keep an existing node image; for
repeatable demos, consider a new tag and update the manifest in a reviewed
change.

## Practical Troubleshooting Order

1. Confirm the intended cluster/context with `kubectl config current-context`
   and `minikube status`.
2. Check both replicas and recent Events.
3. Compare the Pod image with the actual local image tag:
   `cloudops-platform:v1`.
4. Check the selector and labels (`app: cloudops-app`).
5. Read `describe` output and container logs before changing configuration.
6. Confirm the Service is `NodePort` and exposes `80:30080/TCP`.
7. Use `minikube service cloudops-service --url` for local browser access.

Do not treat a successful manifest apply as proof that Pods are ready or the
application is reachable. The documentation work did not apply these manifests
or change a Kubernetes cluster.
