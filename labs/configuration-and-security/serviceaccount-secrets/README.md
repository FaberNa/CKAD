# Lab 6.3 — Working with a ServiceAccount

Use your local Minikube context with permission to manage RBAC and impersonate a ServiceAccount. Run from the repository root.

```bash
kubectl config current-context
kubectl create namespace ckad-security --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f labs/configuration-and-security/serviceaccount-secrets/
```

The ServiceAccount supplies the workload identity. The ClusterRole defines `get` and `list` permissions on core API Secrets. The RoleBinding grants those permissions only in `ckad-security`. These permissions allow reading Secret values, so use a practice namespace containing only lab data.

Check the permissions as the ServiceAccount:

```bash
lab_identity=system:serviceaccount:ckad-security:secret-access-sa
kubectl auth can-i get secrets -n ckad-security --as="$lab_identity"
kubectl auth can-i list secrets -n ckad-security --as="$lab_identity"
kubectl auth can-i create secrets -n ckad-security --as="$lab_identity"
kubectl auth can-i list secrets -n default --as="$lab_identity"
```

Expect `yes`, `yes`, `no`, and `no` on a practice cluster without broader grants. In an actual Pod, set `spec.serviceAccountName: secret-access-sa` in the same namespace to use this identity.

Remove the lab's ServiceAccount, RoleBinding, and cluster-scoped ClusterRole:

```bash
kubectl delete -f labs/configuration-and-security/serviceaccount-secrets/
```

The shared `ckad-security` namespace can be kept for the other security exercises.
