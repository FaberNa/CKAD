# Lesson 2 — Container Runtimes

A container runtime pulls images and starts and stops containers on a Kubernetes node. The kubelet talks to runtimes such as **containerd** and **CRI-O** through the **Container Runtime Interface (CRI)**.

```text
kubelet → CRI → containerd or CRI-O → low-level runtime such as runc
```

- **CRI** defines how the kubelet talks to the container runtime.
- **OCI** defines standards for container images and runtimes. **runc** implements the OCI runtime specification and launches containers.
- **Docker** can still build images that Kubernetes runs. Kubernetes v1.24 removed **dockershim**, the built-in adapter for Docker Engine.
- **Podman** can build and run containers locally. It supports rootless operation and runs without a central daemon.

## How CRI works

CRI is the standard API between the kubelet and a container runtime. Its service definitions are written in Protocol Buffers, and the kubelet calls the runtime over gRPC. For example, the kubelet can ask the runtime to pull an image, set up a Pod sandbox, or start a container. A runtime can integrate with Kubernetes by implementing this API. The kubelet uses the same interface with containerd and CRI-O.

The old built-in dockershim translated CRI requests into Docker Engine calls. Since Kubernetes v1.24, using Docker Engine as the node runtime requires an external CRI adapter such as `cri-dockerd`. Images built with Docker can still run on compatible runtimes.

## What is containerd?

**containerd** is a background service on a node that manages container images and container lifecycles. When the kubelet asks it to start a container through CRI, containerd can pull and unpack the image and use a low-level OCI runtime, commonly `runc`, to create and start the container process on that node.

The tools talk to different interfaces. `kubectl` talks to the Kubernetes API. `crictl` talks to a node's CRI endpoint. `ctr` is a low-level containerd debugging tool, and `nerdctl` offers a Docker-style CLI for containerd.

## What is CRI-O?

**CRI-O** is a container runtime service built for Kubernetes. It implements CRI, so the kubelet can ask it to set up Pod sandboxes, pull images, and manage containers. CRI-O uses a low-level OCI runtime such as `crun` or `runc` to launch container processes.

CRI-O and containerd fill the same role on a Kubernetes node. CRI-O focuses on Kubernetes workloads, while containerd is also used in other systems. Tools such as `kubectl` and `crictl` can be used with either runtime through the Kubernetes API and CRI, respectively.

## Check the runtime on a node

The course labs use containerd. To see which runtime your own cluster uses, check the nodes:

```bash
kubectl get nodes -o 'custom-columns=NODE:.metadata.name,RUNTIME:.status.nodeInfo.containerRuntimeVersion'
```

## Review questions

1. What does CRI define, and what does OCI standardize?
2. Which component asks the runtime to start a container?
3. Can Kubernetes still run an image built with Docker after the removal of dockershim?
4. If the kubelet needs to start a container, which API does it call and which component carries out the request?
