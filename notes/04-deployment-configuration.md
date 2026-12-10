# Lesson 4 — Deployment Configuration

A Deployment declares how many replicas an application should run and what each Pod should look like. The Deployment controller manages ReplicaSets, which create the Pods. Updating the Pod template starts a rollout. Changing only the replica count scales the existing workload.

## Read a Deployment manifest

| Field | What it controls |
| --- | --- |
| `spec.replicas` | Desired number of Pods. Zero is valid. |
| `spec.selector.matchLabels` | Labels the Deployment uses to identify its Pods. They must match the Pod template's labels. The selector is immutable after creation. |
| `spec.template` | Template for each Pod, including labels, images, environment variables, and probes. |
| `spec.strategy` | How the Deployment replaces Pods during an update. The default is `RollingUpdate`. |

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
```

## Inspect and verify a rollout

After you create the Deployment in the [rolling update lab](../labs/deployment/rolling-update/README.md), use these commands to see its Pods, watch the rollout, and inspect its revision history:

```bash
kubectl -n ckad-rollout get deploy,rs,pods -l app=web
kubectl -n ckad-rollout rollout status deploy/web --timeout=90s
kubectl -n ckad-rollout rollout history deploy/web
```

For a Deployment created from other YAML, use the labels and namespace in that manifest. During a rolling update, readiness probes help Kubernetes determine when the new Pods can receive traffic.

### Scaling and rolling updates

`kubectl scale deployment/web --replicas=4` changes the desired replica count without changing the Pod template. Scaling to zero keeps the Deployment and its ReplicaSets while removing the active Pods. Deleting the Deployment removes the object and normally garbage-collects its owned ReplicaSets and Pods.

A change under `spec.template`, such as updating the container image with `kubectl edit deployment/web` or `kubectl set image deployment/web nginx=nginx:1.28-alpine`, triggers a rollout. The Deployment retains its creation time while replacement Pods have newer creation times. For Deployments managed from files, update the source manifest to preserve the intended image on the next apply.

### Read rollout status

The Deployment controller writes `status` as it reconciles the object. `kubectl get` retrieves the latest stored status, which can lag behind a change you just submitted.

| Field | What it tells you |
| --- | --- |
| `spec.replicas` | Desired number of Pods |
| `status.replicas` | Non-terminating Pods the Deployment currently counts |
| `status.updatedReplicas` | Non-terminating Pods using the desired Pod template |
| `status.readyReplicas` | Pods that are Ready |
| `status.availableReplicas` | Pods that have been Ready for at least `minReadySeconds`, which defaults to zero |
| `status.observedGeneration` | The Deployment generation the controller has observed. Compare it with `metadata.generation` to see whether the controller has caught up. Use rollout history for revisions. |

If four Pods are updated and one is available, all four counted Pods use the desired template and one meets the availability requirement so far. The `Available` condition reflects minimum availability for the strategy. Inspect readiness and events with `kubectl get pods` and `kubectl describe pod <name>`.

### Roll back a Deployment

The Deployment controller keeps previous Pod templates in old ReplicaSets, subject to `revisionHistoryLimit`. Use `kubectl rollout history deployment/web` to find available revisions. Use `kubectl rollout undo deployment/web` for the previous revision or add `--to-revision=N` to choose a retained revision. The controller restores that Pod template and reconciles the ReplicaSets. The current replica count stays in effect.

Use `kubectl rollout pause deployment/web` to batch template changes and `kubectl rollout resume deployment/web` to start reconciliation of those changes. Resume a paused Deployment before rolling it back. If you want a human-readable change description, manage a `kubernetes.io/change-cause` annotation. The historical `--record` examples are unnecessary for rolling back.

## Configuration and persistent storage

| Resource | What it provides | Example |
| --- | --- | --- |
| ConfigMap | Non-sensitive configuration that a Pod can read as environment variables or mounted files | An application mode or an NGINX config file |
| Secret | Sensitive values that a Pod can read as environment variables or mounted files | A password or API token |
| PersistentVolumeClaim (PVC) | A namespaced request for storage that a Pod can mount | Request 1 GiB for application data |
| PersistentVolume (PV) | The cluster-scoped volume that satisfies a claim | Storage dynamically provisioned for a 1 GiB claim |

Kubernetes can bind a PVC to a suitable existing PV. If the PVC uses a StorageClass with dynamic provisioning, the provisioner can create a PV for it. The Pod references the **PVC name** in its own namespace. A replacement Pod can mount the same claim and read the existing files. What happens when the **claim** is deleted depends on the PV's reclaim policy.

ConfigMaps and Secrets keep configuration separate from the container image. For environment variables, recreate the Pods to pick up changes. Secret values in the `data` field are base64-encoded. Protect them with access controls and encryption at rest where configured.

Try the [configuration and storage lab](../labs/deployment/configuration-and-storage/README.md) to inject a ConfigMap and Secret and read back a file after a Pod replacement.

### Secrets in Pods

Create and inspect a practice Secret in the lab namespace:

```bash
kubectl -n ckad-config create secret generic demo-db --from-literal=password=practice-only
kubectl -n ckad-config get secret demo-db
```

`kubectl create secret` stores the value in the Secret's `data` field as base64. Base64 is reversible. If you write a manifest by hand, `data` takes base64 and `stringData` takes plaintext, which the API converts to `data`. Use practice values in checked-in examples.

A container can read a Secret key as an environment variable through `env[].valueFrom.secretKeyRef`, or as a file through a Secret volume. Environment variables are set when the container starts. Roll out new Pods to pick up a changed value. Mounted Secret files are updated eventually, except for mounts using `subPath`. The app must reread the file to pick up the change. The same update distinction applies to ConfigMaps.

This container configuration reads the `password` key of the `demo-db` Secret and gives it to the process as `MYSQL_ROOT_PASSWORD`:

```yaml
env:
  - name: MYSQL_ROOT_PASSWORD
    valueFrom:
      secretKeyRef:
        name: demo-db
        key: password
```

The Secret must be in the same namespace as the Pod. If a required Secret or key is missing, the container cannot start until it is available. Kubernetes limits each Secret to **1 MiB**. On Linux, Secret **volume mounts** use memory-backed `tmpfs`. The environment-variable method passes the value to the container process without mounting a file.

To mount a Secret as files, declare a volume with `secret.secretName`, then reference that volume's name in the container's `volumeMounts`. By default, each key becomes a file under the mount path, with the decoded value as its contents. The [mounted Secret exercise](../labs/deployment/configuration-and-storage/README.md#read-a-secret-as-a-file) uses the same Secret as both an environment variable and a mounted file.

Encryption at rest is a separate API server setting. With a configured encryption provider, supported resources are encrypted when written to the data store. Existing resources must be rewritten to apply a new encryption configuration or key. Read permissions still determine who can retrieve Secret values through the API. [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) · [Encrypting confidential data at rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/)

### ConfigMaps in Pods

A ConfigMap lets you use the same container image with different non-sensitive settings. Create one from literal key-value pairs, files, or a directory. The Pod normally references a ConfigMap in its own namespace. Set `optional: true` on a reference only when the application can start without it.

Try the [ConfigMap colors lab](../labs/deployment/configmap-colors/README.md) to create one ConfigMap from all three input sources.

```yaml
env:
  - name: APP_MODE
    valueFrom:
      configMapKeyRef:
        name: app-config
        key: APP_MODE
```

For file-based configuration, use a `configMap` volume with `name: app-config` and mount it into the container. Each key becomes a filename by default. Use `items` to choose or rename files and `defaultMode` or per-item `mode` to set permissions. The [lab](../labs/deployment/configuration-and-storage/README.md#read-configuration-and-secrets-as-files) shows both an environment variable and a mounted file from the same ConfigMap. If a command or argument needs an environment variable, Kubernetes can expand it with `$(APP_MODE)`.

### How PVs and PVCs bind

A PVC belongs to a namespace and declares the storage an application needs, including size, access mode, and optionally a StorageClass. A PV is cluster-scoped and represents a specific storage volume. It records the volume's capacity, access modes, storage class, and reclaim policy. The Pod references the claim by name in its own namespace.

1. **Request.** A PVC such as `ckad-config/app-data` requests `1Gi` with `ReadWriteOnce`.
2. **Provision and bind.** Kubernetes can bind the claim to an available compatible PV or have the StorageClass provisioner create one. Capacity, access modes, storage class, and volume mode affect compatibility. A bound PV is reserved for its claim. With `WaitForFirstConsumer`, provisioning or binding can wait for a Pod so Kubernetes can account for storage topology.
3. **Mount.** A Pod references `app-data` under `spec.volumes` and exposes it at `/data` through `volumeMounts`. A replacement Pod can mount the same claim.
4. **Reclaim.** Deleting the Pod leaves the claim and data in place. After the claim is deleted, the PV reclaim policy governs what happens to the backing storage. `Retain` preserves it for manual recovery or reuse. `Delete` asks the provisioner to remove it when supported.

Use `kubectl -n ckad-config get pvc` to see the claim and its bound PV in the `VOLUME` column. Use `kubectl get pv` to see the corresponding cluster-scoped volume, claim, and reclaim policy. If the claim is `Pending`, inspect `kubectl -n ckad-config describe pvc app-data` for binding or provisioning events.

### Dynamic provisioning and StorageClasses

With dynamic provisioning, the storage provisioner creates a volume on demand for a PVC. An administrator configures the provisioner and a StorageClass. The application owner creates a PVC that selects the class, and the provisioner creates the backing storage and a PV for the claim. The Pod mounts the storage by referencing that PVC.

A StorageClass specifies a provisioner, provider settings, a reclaim policy, and a volume binding mode. For example, a class named `fast` could use the GCE Persistent Disk CSI provisioner `pd.csi.storage.gke.io` with `type: pd-ssd`. A PVC selects it using `storageClassName: fast`. A PVC that omits the field can use the cluster's default class. A PVC with `storageClassName: ""` requests storage without a class and does not use a default dynamic provisioner.

Our configuration and storage lab omits `storageClassName` in the `app-data` PVC. Check `kubectl get storageclass` for the default and `kubectl -n ckad-config get pvc app-data` for the resulting binding. A compatible cluster can also use storage managed by Rook with Ceph or by Longhorn, depending on the installed provisioners.

### Static provisioning with a hostPath PV

On a single-node practice cluster, an administrator can create a PV backed by a directory on the node. This example advertises `10Gi` for binding and uses `Retain` to preserve the directory after release.

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: 10gpv01
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: ""
  hostPath:
    path: /somepath/data01
    type: DirectoryOrCreate
```

The PV has no namespace. A compatible PVC lives in the Pod's namespace and can specify `storageClassName: ""` to request a PV with no class. `/somepath/data01` is on the Minikube node, and the declared capacity does not limit that directory's disk usage. With static provisioning of an existing cloud disk or Ceph volume, the PV still needs configuration that identifies the backend volume to its storage driver.

`volumeMode: Filesystem` is the default and exposes a mounted directory in the container. `volumeMode: Block`, stable since Kubernetes v1.18, exposes a raw device through `volumeDevices` when the storage driver supports it. The PV and PVC must use compatible volume modes. The `hostPath` example above uses filesystem mode. [Kubernetes Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)

### Persistent storage state machine

```mermaid
stateDiagram-v2
    state "Bound" as Bound
    state "Released" as Released
    state "Deleted (object gone)" as Deleted
    [*] --> Available: PV provisioned
    Available --> Bound: Compatible PVC binds
    Bound --> Bound: Pods mount or unmount the volume
    Bound --> Released: PVC deleted
    Released --> Deleted: Delete policy and backend cleanup succeeds
    Released --> Released: Retain preserves volume and data
    Released --> Failed: Automatic reclamation fails
    Deleted --> [*]
```

`Available`, `Bound`, `Released`, and `Failed` are PV phases. Provisioning and mounting are operations. A dynamically provisioned PV can bind quickly enough that you never observe it as `Available`. A retained volume requires an administrator to prepare it for reuse. A PVC that is still in use by a Pod is protected from immediate deletion, so the PV can remain `Bound` while the PVC is terminating.

### Volume lifetimes and mounts

A Pod declares volumes under `spec.volumes`. Each container can expose a volume at its own path through `volumeMounts`. For example, the configuration and storage lab declares a volume backed by the `app-data` claim and mounts it at `/data`.

```yaml
spec:
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: app-data
  containers:
    - name: writer
      image: nginx
      volumeMounts:
        - name: data
          mountPath: /data
    - name: reader
      image: nginx
      volumeMounts:
        - name: data
          mountPath: /shared
          readOnly: true
```

The mount's `name` refers to the Pod volume, and `claimName` refers to an existing PVC in that namespace. In this example, a file written to `/data/report.txt` in the writer is available at `/shared/report.txt` in the reader. For temporary file exchange inside one Pod, an `emptyDir` volume works too. Choose a PVC when the files must survive replacement of the Pod.

| Where the data is written | Container recreated in the same Pod | Pod replaced |
| --- | --- | --- |
| Container's writable filesystem | Data is lost | Data is lost |
| `emptyDir` volume | Data remains | The replacement Pod starts with an empty volume |
| PVC-backed volume | Data remains | Data remains when the replacement mounts the same claim |

With `emptyDir: {}`, the kubelet prepares temporary storage backed by the node's disk and mounts it into the container. The mount is separate from the container's writable filesystem. Use the [scratch Pod exercise](../labs/deployment/configuration-and-storage/README.md#compare-with-an-emptydir-volume) to compare a fresh `emptyDir` with a reused PVC.

The BusyBox Pod links the temporary volume to `/scratch` by using the name `scratch-volume` in both places:

```yaml
spec:
  containers:
    - name: busy
      image: busybox:1.37
      command: ["sleep", "3600"]
      volumeMounts:
        - name: scratch-volume
          mountPath: /scratch
  volumes:
    - name: scratch-volume
      emptyDir: {}
```

The empty object `{}` selects the default settings. A replacement container in the same Pod can read the existing files. A replacement Pod gets a fresh volume.

A volume can use node-local storage, a network file share such as NFS, or a disk provided by a storage service. The storage driver and access mode determine how Pods can share a PVC-backed volume. `ReadWriteOnce` allows read-write mounts from one node at a time, potentially by multiple Pods on that node. `ReadWriteMany` allows read-write mounts from multiple nodes when the driver supports it. Applications still need to coordinate concurrent writes.

### Volume types and storage backends

| Volume or backend | What it provides |
| --- | --- |
| `emptyDir` | Scratch storage shared by containers in one Pod and discarded with that Pod. |
| `hostPath` | Direct access to a path on the assigned node. The same path on another node can contain different files. |
| NFS | A network file share that can support mounts from several nodes, depending on the export and driver. |
| iSCSI | Block storage presented over a network. Safe concurrent access depends on the storage and filesystem. |
| Google Persistent Disk and AWS EBS | Cloud block storage. Use the provider's CSI driver and a suitable StorageClass. |
| Ceph RBD and CephFS | Ceph block storage and a shared filesystem, respectively. Use Ceph CSI. |
| GlusterFS | A distributed filesystem mentioned in older Kubernetes material. Its built-in Kubernetes volume driver was removed. |

The old built-in `gcePersistentDisk` and `awsElasticBlockStore` drivers were removed and their operations were redirected to the matching CSI drivers. The old built-in `rbd` and `cephfs` volume types were also removed. In application manifests, a PVC lets the workload reference storage while the StorageClass and driver handle backend details. Other volume sources, such as ConfigMap and Secret, project data into a container as files. [Kubernetes volume types](https://kubernetes.io/docs/reference/storage/volume-types/)

### Volume access modes

A PVC requests access modes through `spec.accessModes`. For an existing PV to match, it must advertise all the requested modes. A PV can advertise additional modes. `ReadWriteMany` and `ReadWriteOnce` are distinct values, so a PV advertising only `ReadWriteMany` does not match a claim asking for `ReadWriteOnce`.

| PVC access mode | Meaning |
| --- | --- |
| `ReadWriteOnce` (RWO) | Read-write mount from one node at a time. Multiple Pods on that node can potentially share it. |
| `ReadOnlyMany` (ROX) | Read-only mounts from multiple nodes. |
| `ReadWriteMany` (RWX) | Read-write mounts from multiple nodes. |
| `ReadWriteOncePod` (RWOP) | Read-write access for a single Pod in the cluster, with a compatible CSI driver. |

Use `volumeMounts[].readOnly: true` to make an individual container's mount read-only. For example, a writer can mount a volume read-write while a second container mounts the same volume read-only. When multiple writers share storage, use coordination appropriate to the application, such as separate files or application-level locking.

### Declared storage and CSI capacity tracking

A PVC's storage request is what it asks for. A PV's declared capacity is what it advertises for claim binding. For example, a PVC requesting `10Gi` needs a compatible PV that advertises at least that much. The filesystem, storage backend, or quota determines how much the application can actually write. A PV capacity field alone does not enforce a write limit.

**CSI storage capacity tracking** has been stable since Kubernetes v1.24. A supporting CSI driver publishes available capacity by StorageClass and storage topology in `CSIStorageCapacity` objects. For a volume that still needs to be provisioned, the scheduler uses that information when the StorageClass uses `WaitForFirstConsumer` and the CSI driver enables capacity tracking. For example, if a claim requests `10Gi` and the driver reports only `5Gi` accessible from a node, the scheduler can rule that node out. Capacity can change between scheduling and provisioning, so the provisioner still has to confirm that the volume can be created. [Kubernetes storage capacity documentation](https://kubernetes.io/docs/concepts/storage/storage-capacity/)

## Review

1. What happens when you change `spec.replicas` from two to zero?
2. Which part of the Deployment changes when you update its container image?
3. Why must the selector match the Pod template's labels?
4. Which resource does a Pod reference to mount persistent storage? What binds to that resource?
5. Where would you store an application mode and where would you store an API token?
6. If a replacement Pod needs to read a file written by its predecessor, what kind of volume would you use, and what must the replacement mount?
7. Does a PV advertising `10Gi` enforce a write quota? When can reported CSI capacity affect where a Pod is scheduled?
8. If two containers mount the same volume at different paths, how can the reader access a file created by the writer? What would you change if both containers needed to modify the same file?
9. Which access mode would you request for two Pods on different nodes that both need to write? Which mode restricts write access to one Pod?
