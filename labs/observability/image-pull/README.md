# Diagnose and fix an image pull failure

Confirm that `kubectl config current-context` points to your local practice cluster. The exercise needs access to the public NGINX image.

```bash
kubectl create namespace ckad-debug
kubectl -n ckad-debug create deployment debug-web --image=nginx:ckad-intentionally-invalid
kubectl -n ckad-debug get pods -o wide
kubectl -n ckad-debug describe pod -l app=debug-web
kubectl -n ckad-debug get events --sort-by=.metadata.creationTimestamp
```

Repeat the Pod check if it is still starting. Look for an image pull error in the events and `ErrImagePull` or `ImagePullBackOff` in the Pod status. Fix the image and verify that the replacement starts:

```bash
kubectl -n ckad-debug set image deployment/debug-web nginx=nginx:1.28-alpine
kubectl -n ckad-debug rollout status deployment/debug-web --timeout=120s
kubectl -n ckad-debug exec deployment/debug-web -- nginx -v
```

The last command should print the NGINX version from the running container. Clean up with `kubectl delete namespace ckad-debug`.
