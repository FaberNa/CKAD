# Deployment Basics

Use your local Minikube cluster. Run `kubectl config current-context` first and confirm that it points to your local practice cluster.

## Create and inspect a Deployment

```bash
kubectl create namespace ckad-basics
kubectl -n ckad-basics create deploy deploy1 --image=httpd
kubectl -n ckad-basics rollout status deploy/deploy1 --timeout=90s
kubectl -n ckad-basics get deploy,rs,pod
kubectl -n ckad-basics get pod -o wide
```

Find the Deployment, its ReplicaSet, and the Pod. The `-o wide` output includes the Pod's **IP** and the **NODE** where it is running.

## Scale to zero and back

```bash
kubectl -n ckad-basics scale deploy/deploy1 --replicas=0
kubectl -n ckad-basics get deploy,rs,pod
kubectl -n ckad-basics get pod -o wide
```

Once the Pod terminates, the Deployment and ReplicaSet still exist. They now have zero replicas. Scale the Deployment back to one replica and check for the new Pod.

```bash
kubectl -n ckad-basics scale deploy/deploy1 --replicas=1
kubectl -n ckad-basics rollout status deploy/deploy1 --timeout=90s
kubectl -n ckad-basics get pod -o wide
```

## Try a standalone Pod

```bash
kubectl -n ckad-basics run standalone --image=httpd
kubectl -n ckad-basics get pod -o wide
```

Which Pod has a ReplicaSet owner? Use `kubectl -n ckad-basics describe pod <pod-name>` and look for the `Controlled By` field.

## Create a standalone Pod from a YAML file

Open [basicpod.yaml](basicpod.yaml). It declares a Pod named `basicpod` with one container named `webcont` that runs the `nginx` image. From the repository root, apply the file and inspect the Pod:

```bash
kubectl -n ckad-basics apply -f labs/deployment/deployment-basics/basicpod.yaml
kubectl -n ckad-basics get pod basicpod -o wide
```

The `-f` flag tells `kubectl` which manifest file to read. Run the same `apply` command again and check that there is still only one Pod named `basicpod` in the namespace.

## Run a command inside the container

Wait for `basicpod` to be ready and use `kubectl exec` to check the NGINX version inside its `webcont` container:

```bash
kubectl -n ckad-basics wait --for=condition=Ready pod/basicpod --timeout=90s
kubectl -n ckad-basics exec basicpod -c webcont -- nginx -v
```

For an interactive shell, use `-it` to keep stdin open and allocate a terminal:

```bash
kubectl -n ckad-basics exec -it basicpod -c webcont -- /bin/sh
```

Use `/bin/bash` in place of `/bin/sh` when Bash is installed in the image. The `--` separates the `kubectl` options from the command to run inside the container. Type `exit` to close the shell.

## Inspect startup, readiness, and liveness probes

The `basicpod.yaml` manifest configures three HTTP probes for NGINX. Each checks `/` on port `80`. Startup gives NGINX time to start before the other checks begin. Readiness controls whether the Pod normally receives Service traffic. Repeated liveness failures cause the kubelet to restart the container inside the same Pod under its default `Always` restart policy.

```bash
kubectl -n ckad-basics describe pod basicpod
kubectl -n ckad-basics get pod basicpod
```

In `describe`, look for the three probes and the Pod's events. In `get`, compare `READY` with `RESTARTS`.

## Share a volume between two containers

Apply [shared-page.yaml](shared-page.yaml) from the repository root. The helper writes a timestamp to an `emptyDir` volume, and NGINX serves it from a read-only mount of the same volume.

```bash
kubectl -n ckad-basics apply -f labs/deployment/deployment-basics/shared-page.yaml
kubectl -n ckad-basics wait --for=condition=Ready pod/shared-page --timeout=90s
kubectl -n ckad-basics exec shared-page -c page-writer -- wget -qO- http://127.0.0.1/
```

Run the last command again after a few seconds. The helper reaches NGINX over `localhost` and should see a newer timestamp. Both containers belong to the same Pod. The `emptyDir` volume is removed when the Pod is deleted.

## Clean up

Delete the namespace created for this exercise and record your result in [PROGRESS.md](../../../PROGRESS.md).

```bash
kubectl delete namespace ckad-basics
```
