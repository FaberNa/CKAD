# Authentication, RBAC, and Pod Security

Use a local Minikube context with permission to create namespaces and impersonate a ServiceAccount. Run these commands from the repository root.

## Identify yourself and grant a permission

```bash
kubectl config current-context
kubectl auth whoami
kubectl create namespace ckad-security
kubectl label namespace ckad-security pod-security.kubernetes.io/enforce=restricted
kubectl -n ckad-security create serviceaccount pod-writer
kubectl -n ckad-security create role pod-writer --verb=create --resource=pods
kubectl -n ckad-security create rolebinding pod-writer --role=pod-writer --serviceaccount=ckad-security:pod-writer
```

In the next commands, `--as` lets your authorized lab identity impersonate the ServiceAccount. It exercises the ServiceAccount's permissions without creating a token.

```bash
lab_identity=system:serviceaccount:ckad-security:pod-writer
kubectl -n ckad-security auth can-i create pods --as="$lab_identity"
kubectl -n ckad-security auth can-i delete pods --as="$lab_identity"
```

Expect `yes` for creation and `no` for deletion on a standard practice cluster without broader grants.

## Test admission

Use server-side dry runs so the API server evaluates the requests without persisting the Pods. The first request should pass. The second changes `allowPrivilegeEscalation` to `true` and should be rejected by the Restricted profile, even though the same identity can create Pods.

```bash
kubectl -n ckad-security create --as="$lab_identity" --dry-run=server \
  -f labs/configuration-and-security/api-access/restricted-pod.yaml

sed 's/allowPrivilegeEscalation: false/allowPrivilegeEscalation: true/' \
  labs/configuration-and-security/api-access/restricted-pod.yaml |
  kubectl -n ckad-security create --as="$lab_identity" --dry-run=server -f -
```

## Lab 6.2 — Create and consume a Secret

Use your original lab identity to apply [mounted-secret.yaml](mounted-secret.yaml) in the exercise namespace. The manifest creates the `lfsecret` Secret and mounts it into `secondapp`.

```bash
printf '%s' 'practice-only' | base64
kubectl -n ckad-security apply -f labs/configuration-and-security/api-access/mounted-secret.yaml
kubectl -n ckad-security wait --for=condition=Ready pod/secondapp --timeout=90s
kubectl -n ckad-security exec secondapp -- cat /mysqlpassword/password
```

The last command prints the practice value `practice-only`. The Secret key `password` becomes the filename under the mount path. Use `printf '%s'` to encode the value without including a trailing newline. To try the same check in a shell, run `kubectl -n ckad-security exec -it secondapp -- /bin/sh` and then `cat /mysqlpassword/password`.

Use your original lab identity to delete the exercise namespace with `kubectl delete namespace ckad-security`.
