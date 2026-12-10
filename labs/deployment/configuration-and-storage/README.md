# Configuration and Storage

Confirm that `kubectl config current-context` points to your local practice cluster. The exercise needs a default StorageClass that can provision a volume. Check with `kubectl get storageclass`.

From the repository root, create a namespace, a ConfigMap, and a Secret with a practice-only value. Apply the [PVC and Deployment manifest](app.yaml):

```bash
kubectl create namespace ckad-config
kubectl -n ckad-config create configmap app-config --from-literal=APP_MODE=training --from-file=labs/deployment/configuration-and-storage/config.js
kubectl -n ckad-config create secret generic app-secret --from-literal=APP_TOKEN=practice-only
kubectl -n ckad-config apply -f labs/deployment/configuration-and-storage/app.yaml
kubectl -n ckad-config rollout status deployment/app --timeout=120s
kubectl -n ckad-config get pvc
kubectl -n ckad-config exec deployment/app -- sh -c 'echo "$APP_MODE"; test -n "$APP_TOKEN" && echo "Token is set"'
```

The PVC should show `Bound`. The app should print `training` and confirm that the token variable is set.

## Read configuration and Secrets as files

The `app-config` ConfigMap contains the literal `APP_MODE` and the content of [config.js](config.js). The Deployment uses `configMapKeyRef` for the environment variable and mounts only the `config.js` key under `/etc/demo-config`:

```bash
kubectl -n ckad-config exec deployment/app -- cat /etc/demo-config/config.js
```

The Deployment also mounts `app-secret` at `/run/demo-secret`. Each Secret key becomes a filename, so the `APP_TOKEN` key appears at `/run/demo-secret/APP_TOKEN`. Check that the file is nonempty:

```bash
kubectl -n ckad-config exec deployment/app -- sh -c 'test -s /run/demo-secret/APP_TOKEN && echo "Token file is present"'
```

Write a file to the mounted volume, replace the Pod through a rollout, then read the file back:

```bash
kubectl -n ckad-config exec deployment/app -- sh -c 'echo "Persistent data" > /data/example.txt'
kubectl -n ckad-config rollout restart deployment/app
kubectl -n ckad-config rollout status deployment/app --timeout=120s
kubectl -n ckad-config exec deployment/app -- cat /data/example.txt
```

The replacement Pod should print `Persistent data`. This lab's Deployment uses the `Recreate` strategy so it replaces the old Pod before starting the new one.

## Compare with an emptyDir volume

Apply [scratch-pod.yaml](scratch-pod.yaml). The kubelet prepares a temporary, node-backed volume and makes it available at `/scratch`.

```bash
kubectl -n ckad-config apply -f labs/deployment/configuration-and-storage/scratch-pod.yaml
kubectl -n ckad-config wait --for=condition=Ready pod/busybox --timeout=90s
kubectl -n ckad-config exec busybox -- sh -c 'echo "Temporary data" > /scratch/example.txt'
kubectl -n ckad-config delete pod busybox
kubectl -n ckad-config apply -f labs/deployment/configuration-and-storage/scratch-pod.yaml
kubectl -n ckad-config wait --for=condition=Ready pod/busybox --timeout=90s
kubectl -n ckad-config exec busybox -- ls -la /scratch
```

The new Pod has an empty volume, even though its name is still `busybox`. A container restart inside the original Pod would have preserved the file.

## Mount one volume in two containers

Apply [shared-scratch-pod.yaml](shared-scratch-pod.yaml). Both containers mount `sharevol`, each at a different path.

```bash
kubectl -n ckad-config apply -f labs/deployment/configuration-and-storage/shared-scratch-pod.yaml
kubectl -n ckad-config wait --for=condition=Ready pod/example-a --timeout=90s
kubectl -n ckad-config exec example-a -c betacont -- touch /betadir/foobar
kubectl -n ckad-config exec example-a -c alphacont -- ls -l /alphadir/foobar
```

Both paths refer to the same file. Both mounts are writable, so either container can overwrite or delete it. Assign a single writer, mount the reader's volume with `readOnly: true`, or coordinate writes in the application if both must write.

An `emptyDir` belongs to the Pod. A `hostPath` instead mounts a path from the node's filesystem and ties the data to that particular node.

## Clean up

Delete the practice namespace with `kubectl delete namespace ckad-config`. This also deletes the lab's PVC.
