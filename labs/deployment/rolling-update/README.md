# Rolling Update and Rollback

## Prerequisites

A practice cluster with `kubectl` configured and access to public NGINX images.

## Tasks

Confirm that `kubectl config current-context` points to your local practice cluster, then create and update the Deployment:

```bash
kubectl create namespace ckad-rollout
kubectl -n ckad-rollout create deployment web --image=nginx:1.27-alpine --replicas=2
kubectl -n ckad-rollout rollout status deployment/web --timeout=90s
kubectl -n ckad-rollout set image deployment/web nginx=nginx:1.28-alpine
kubectl -n ckad-rollout rollout status deployment/web --timeout=90s
kubectl -n ckad-rollout rollout history deployment/web
```

In the practice namespace, update to an intentionally invalid image tag and inspect the new Pods. The status command is expected to time out. You may see `ErrImagePull` or `ImagePullBackOff`.

```bash
kubectl -n ckad-rollout set image deployment/web nginx=nginx:ckad-intentionally-invalid
kubectl -n ckad-rollout rollout status deployment/web --timeout=30s
kubectl -n ckad-rollout get deployment,rs,pods
kubectl -n ckad-rollout get events --sort-by=.metadata.creationTimestamp
```

Replace `<failing-pod>` with the name shown in the Pod listing. Check the image and pull errors, preview the rollback, then perform it:

```bash
kubectl -n ckad-rollout describe pod <failing-pod> | grep -E 'Image:|Failed|BackOff'
kubectl -n ckad-rollout rollout undo --dry-run=client deployment/web
kubectl -n ckad-rollout rollout undo deployment/web
kubectl -n ckad-rollout rollout status deployment/web --timeout=90s
```

The client-side dry run reads the revision history and previews the selected rollback without updating the Deployment. The real undo restores the previous Pod template. The Deployment controller scales up the ReplicaSet for that template and scales down the failing one as the rollout proceeds.

## Verification

After each rollout, check that both replicas are available and that the Deployment's Pods use the expected image. When you finish, delete the namespace created for this exercise and record your time and result in [PROGRESS.md](../../../PROGRESS.md).
