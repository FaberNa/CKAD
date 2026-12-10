# The Origins of Kubernetes

## Borg

Borg was Google's internal system for scheduling and managing workloads across clusters of machines. Kubernetes started as an open-source project in 2014 and drew on ideas Google had tested with Borg. [History of Kubernetes](https://kubernetes.io/blog/2024/06/06/10-years-of-kubernetes/) · [Borg and Kubernetes](https://kubernetes.io/blog/2015/04/borg-predecessor-to-kubernetes/)

## Go

Kubernetes is written primarily in Go. Go is a compiled, statically typed language with garbage collection and built-in support for concurrency. It can compile programs for several operating systems and architectures.

The lesson's comparison with C++, Python, and Java is an analogy. Go's designers aimed to combine efficiency, type safety, and ease of writing code. They cite C-family syntax and ideas from Pascal, Modula, and Oberon for declarations and packages. [Official Go FAQ](https://go.dev/doc/faq#origins)

## Linux container fundamentals

Google contributed to the development of **cgroups** (*control groups*), which first appeared in Linux 2.6.24. Cgroups group processes so the kernel can measure and control their resource use, including CPU and memory. **Linux namespaces** isolate what processes can see, such as process IDs and network interfaces. Both are building blocks for Linux containers, including those started with Docker. [cgroups(7)](https://www.man7.org/linux/man-pages/man7/cgroups.7.html) · [namespaces(7)](https://man7.org/linux/man-pages/man7/namespaces.7.html)

Borg chooses a machine for a workload. On that machine, the Linux kernel uses cgroups to enforce resource limits for groups of processes. For example, Borg can place a workload on a machine with enough available memory, and the kernel can enforce a 512 MiB limit for the workload's processes. [Borg paper](https://research.google.com/pubs/archive/43438.pdf)

## Apache Mesos

The lesson discusses the origins of Mesos in the context of conversations with Google while Borg was still internal. Mesos uses **two-level scheduling**. A central manager offers available resources to frameworks, and each framework's scheduler decides which tasks to run on the resources offered. This lets several workloads share a cluster. [Apache Mesos architecture](https://mesos.apache.org/documentation/latest/architecture/)

## Twelve-Factor App

The lesson uses Cloud Foundry as an example of a platform that promotes the Twelve-Factor principles. These principles help teams build applications that are easy to deploy and scale in the cloud. They include keeping configuration outside the codebase, separating build, release, and run stages, and running the application as stateless processes.

Borg and Kubernetes manage workloads at the cluster level. In Kubernetes, you can supply configuration through environment variables and scale a Deployment by increasing its replica count. The application team decides how to separate release stages and where to store persistent state. [The Twelve-Factor App](https://12factor.net/)

## Kubernetes architecture

![Diagram of the Kubernetes control plane and worker nodes](images/kubernetes-architecture.png)

The control plane is on the left and the worker nodes are on the right. `kubectl` sends requests to the API server. On each worker, the kubelet works with the container runtime, shown here as containerd.

## Control plane components

| Component | Role |
| --- | --- |
| `kube-apiserver` | Exposes the Kubernetes API. It handles requests from clients such as `kubectl` and from other Kubernetes components. |
| `etcd` | The key-value store where the API server persists Kubernetes API objects and cluster state. |
| `kube-scheduler` | Watches for Pods without an assigned node, chooses a suitable node, and records the assignment through the API. |
| `kube-controller-manager` | Runs built-in controllers that reconcile desired and observed state, including the Deployment and ReplicaSet controllers. |
| `cloud-controller-manager` | Integrates with a cloud provider when configured, for example to provision a cloud load balancer for a Service. |

### kube-controller-manager

The controller manager runs built-in controllers. Each controller reconciles the resources it is responsible for. A typical loop is **observe → compare → act**. The controller reads the desired configuration and observed state through the API, compares them, and takes action when they differ.

| Controller | Example responsibility |
| --- | --- |
| Node controller | Tracks node health and responds when a node becomes unreachable. |
| ReplicaSet controller | Creates or removes Pods to match a ReplicaSet's requested count. The replication controller performs a similar role for the older `ReplicationController` resource. |
| EndpointSlice controller | Updates EndpointSlices for Services with selectors as their matching Pods change. |
| Namespace controller | Cleans up namespaced resources when a namespace is deleted. |

If a container crashes, the **kubelet** can restart it in the same Pod according to its restart policy. If a Pod managed by a ReplicaSet is deleted, the **ReplicaSet controller** creates a replacement Pod. The **scheduler** assigns that new Pod to a node. [Kubernetes cluster architecture](https://kubernetes.io/docs/concepts/architecture/)

### From a Deployment manifest to running containers

1. `kubectl apply` sends the Deployment to the API server, which persists it in etcd.
2. The Deployment controller creates a ReplicaSet through the API. The ReplicaSet controller creates the requested Pods.
3. The scheduler chooses a node for each unassigned Pod and records each assignment through the API.
4. The kubelet on each assigned node asks its container runtime to start the Pod's containers and reports status through the API.

The kubelet acts on Pods assigned to its node. The same role applies if it runs on a machine that also hosts control plane components.

## Worker node components

| Component | Role |
| --- | --- |
| `kubelet` | Reconciles the Pods assigned to its node and reports Pod and node status to the API server. |
| Container runtime | Pulls images and starts and stops containers. The kubelet talks to it through the Container Runtime Interface (CRI). containerd and CRI-O are common choices. |
| `kube-proxy` | Implements Service traffic forwarding on the node when deployed. Some networking implementations, such as Cilium in kube-proxy replacement mode, provide this functionality themselves. |

Kubernetes v1.24 removed **dockershim**, the built-in adapter for Docker Engine. Images built with Docker still work with compatible runtimes. The runtime configured on a node depends on the cluster setup. [Dockershim removal](https://kubernetes.io/docs/tasks/administer-cluster/migrating-from-dockershim/check-if-dockershim-removal-affects-you/)

On Linux, kube-proxy can implement Service forwarding using iptables or nftables. IPVS is a historical mode and is deprecated. The cluster's network plugin handles Pod networking. [Virtual IPs and Service proxies](https://kubernetes.io/docs/reference/networking/virtual-ips/)

### What the kubelet does

1. Watches the API for Pods assigned to its node and reads each Pod's `spec`. A manifest can be written in YAML or JSON. The kubelet watches the resulting API object.
2. Prepares volumes and obtains configuration referenced by the Pod. Secrets and ConfigMaps can be exposed as files or environment variables, depending on the Pod spec.
3. Asks the container runtime to start the containers, runs configured probes, and applies the Pod's restart policy when a container exits or fails a liveness check.
4. Reports Pod and node status to the API server. A failing readiness probe marks the container as unready, which can remove the Pod from normal Service traffic.

### Cluster-wide logs and metrics

Use `kubectl logs` to inspect a container's logs. Centralized logging requires a separate collection and storage setup. A collector such as Fluent Bit or Fluentd can run as a DaemonSet and forward logs to a backend. Prometheus and Grafana are common choices for monitoring and dashboards. They are separate from the core node components. [Kubernetes logging architecture](https://kubernetes.io/docs/concepts/cluster-administration/logging/)

## Pods

A Pod is the smallest deployable unit in Kubernetes. It contains one or more containers that run together on the same node. They share the Pod's network namespace and IP address, so they can talk to each other over `localhost`. Containers can also share a volume by mounting it in each container. A Pod often runs a single application container. A multi-container Pod might run an application alongside a helper that ships its logs.

### Container health probes

| Probe | Question | What happens when it fails? |
| --- | --- | --- |
| Readiness | Can the container receive traffic now? | Kubernetes marks the Pod unready. Services normally stop sending it new traffic. |
| Liveness | Is the container healthy enough to keep running? | At the failure threshold, the kubelet stops the container and restarts it according to the restart policy. The Pod itself remains. |
| Startup | Has the application finished starting? | While startup is pending, the kubelet holds off on the liveness and readiness probes for that container. At the failure threshold, it stops the container and follows the restart policy. |

The kubelet performs these checks on individual containers. A readiness failure alone leaves the container running so it can become ready again.

### Multi-container Pod patterns

Containers in a Pod share the network namespace and can reach each other over `localhost`. Each container can mount a shared volume at its own path and with its own access mode. Decide who writes each file, use separate directories, or coordinate writes in the application. A shared mount alone provides no coordination between writers.

| Pattern | Role | Example |
| --- | --- | --- |
| Sidecar | Supports the primary app throughout its lifetime | A helper ships logs from a shared directory |
| Ambassador | Proxies network calls on behalf of the app | The app calls a localhost proxy that forwards connections to a remote database |
| Adapter | Transforms the app's output for another system | A helper converts custom metrics to a format a monitoring system can scrape |

These are architectural roles. Kubernetes also supports a native sidecar lifecycle through an init container with `restartPolicy: Always`. Containers in the same Pod are placed and scaled together, so group them when they need to share a lifecycle, network, or storage. A helper has its own filesystem and process namespace by default.

## Services

A Service gives clients a stable way to reach a group of Pods. A typical Service selects its backend Pods by label. As Pods are replaced and their IP addresses change, clients keep using the same Service DNS name. A `ClusterIP` Service provides access from inside the cluster.

For example, three web Pods can each listen on port `8080` and carry the label `app=web`. A Service named `web` can select that label and map its port `80` to target port `8080`. Another Pod in the same namespace can send a request to `http://web:80`. Kubernetes forwards the traffic to an eligible backend Pod.

### Networking paths

| Traffic path | What provides connectivity | Example |
| --- | --- | --- |
| Container to container in one Pod | The containers share a network namespace and can use `localhost`. | A helper calls the app on `localhost:8080`. |
| Pod to Pod | The cluster's pod network, usually configured by a CNI plugin, routes traffic between Pod IPs across nodes, subject to network policy. A `ClusterIP` Service adds a stable name and IP for changing backends. | The Online Boutique frontend calls the cart Service by name. |
| Outside to inside | A `NodePort` exposes a port on the nodes. A `LoadBalancer` Service requires a load balancer implementation. For HTTP(S), an Ingress resource and its controller can route requests by host or path to Services. | A browser reaches the frontend through an Ingress route. |
| Inside to outside | The cluster network provides outbound connectivity, subject to routing, DNS, and egress policies. A mesh such as Istio can optionally manage this traffic. | A Pod calls an external HTTPS API. |

[Kubernetes networking model](https://kubernetes.io/docs/concepts/services-networking/)

### Container Network Interface (CNI)

CNI is a standard interface that lets the container runtime call networking plugins. After the scheduler assigns a Pod to a node, the kubelet asks the runtime to set up the Pod. The runtime calls the configured CNI plugins to connect the Pod's network namespace and set up networking before its application containers start. A `kubeadm` cluster needs a Pod network add-on, such as Calico, Flannel, or Cilium. [kubeadm cluster setup](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)

The lesson's bridge configuration describes how to connect Pods to a Linux bridge on one node.

| Field | Role |
| --- | --- |
| `cniVersion: 1.0.0` | Selects the CNI specification version for this configuration. |
| `name: mynet` | Names the network. |
| `type: bridge`, `bridge: cni0` | Connects the Pod's virtual Ethernet interface to the node's `cni0` bridge. |
| `isGateway: true` | Assigns the bridge an IP so it can act as a gateway for connected Pods. |
| `ipam.type: host-local`, `subnet: 10.22.0.0/16` | Allocates Pod IPs from that subnet and tracks allocations on this node. |
| `routes: 0.0.0.0/0` | Adds a default IPv4 route through the gateway. |
| `ipMasq: true` | Enables source masquerading for traffic leaving the bridge network. |

In a multi-node cluster, the networking solution also needs to coordinate IP allocation across nodes and provide routing between them. The bridge and host-local IPAM example covers the local node. [CNI bridge plugin](https://www.cni.dev/plugins/current/main/bridge/) · [Host-local IPAM](https://www.cni.dev/plugins/current/ipam/host-local/)

### Pod-to-Pod communication across nodes

CNI defines how the runtime invokes networking plugins. The bridge example connects Pods on one node. A cluster networking solution such as Flannel can also provide connectivity between nodes. The Kubernetes network model expects Pods to reach other Pods directly by Pod IP across nodes without address translation, subject to network policies. Namespaces scope API objects, so Pods can also reach across namespaces when policy allows it.

For example, Pod A (`10.244.1.5`) on node 1 sends a packet to Pod B (`10.244.2.8`) on node 2. With native routing, the network routes the packet to node 2 using the destination Pod subnet. With a VXLAN overlay, node 1 wraps the original packet in an outer packet addressed to node 2. Node 2 removes the outer header and delivers the original packet. The inner packet retains both Pod IPs. Adding an outer header is encapsulation. NAT rewrites addresses.

A Service provides a stable address when backend Pod IPs change. For example, a Pod in `prod` can call the `cart` Service in `dev` as `cart.dev` when policy allows it. [Kubernetes networking model](https://kubernetes.io/docs/concepts/services-networking/)

### Services, controllers, and Operators

In an Online Boutique example, a frontend sends requests to a cart service. The Kubernetes **Service** provides a stable DNS name for reaching the cart Pods. The built-in **EndpointSlice controller** keeps track of the backend endpoints for Services with selectors. A hypothetical **Operator** for the cart's backing datastore could watch a custom resource and configure replication or backups.

Go-based controllers often use an **informer** to watch API objects and cache their state. Event handlers typically enqueue an object key, and a worker reads the latest state and reconciles it. Shared informers let multiple handlers reuse a watch and cache within a process. A deletion can trigger reconciliation, for example when a deleted child Pod needs to be replaced.

## Controllers and reconciliation

A controller watches Kubernetes resources through the API server. It compares the desired state with the observed state and takes action when they differ. This repeated process is called **reconciliation**.

For a replicated application such as a web server, the usual chain is **Deployment → ReplicaSet → Pods**. A Deployment manages ReplicaSets and coordinates rollouts. A ReplicaSet keeps the desired number of Pods running, using the same Pod template for each replica. If you request three replicas and delete one Pod, the ReplicaSet creates a replacement. The scheduler assigns the new Pod to a node, and the kubelet starts its containers through the container runtime.

A **Job** runs tasks to completion. A **CronJob** creates Jobs on a schedule. An **Operator** typically means a controller designed to automate the operation of a specific application, often using custom resources. A **CustomResourceDefinition (CRD)** adds a resource type to the Kubernetes API. A controller can watch objects of that type and act on them.

## Workload types

| Workload | What the controller maintains | Example |
| --- | --- | --- |
| Deployment | A requested number of interchangeable Pods, with rollout management | Three web API replicas |
| DaemonSet | One Pod per eligible node, including new eligible nodes | A log collector on each worker |
| StatefulSet | Pods with stable identities and optional per-Pod persistent storage | Database members with individual data volumes |
| Job | Tasks that run to completion | A database migration |
| CronJob | Jobs created on a schedule | A nightly backup |

With the default StatefulSet policy, `OrderedReady`, a StatefulSet named `db` creates `db-0`, waits for it to be Ready, then creates `db-1`. The `Parallel` policy allows creation without waiting for each predecessor. A replacement for `db-1` keeps that identity and can reuse its persistent storage if configured.

## Metadata and scheduling

- **Labels** are key-value pairs on objects. A **label selector** is a filter that matches those pairs. For example, `kubectl get pods -l app=web` finds web Pods by label. A Service can also use a selector to identify its backend Pods.
- **Annotations** store metadata for people and tools, such as a build URL. Label selectors match labels.
- **Taints** on nodes affect which Pods can run there. A matching **toleration** allows a Pod to pass that taint's scheduling restriction. For example, `dedicated=gpu:NoSchedule` keeps Pods without a matching toleration off the node. To require a Pod to land on an appropriately labeled node, use a node selector or required node affinity as well. [Taints and tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)

## Multi-tenancy

Multiple teams can share a cluster. A Kubernetes **Namespace** scopes namespaced objects and provides a place to apply permissions and policies. Two objects of the same resource type must have distinct names within a namespace. A Service and a Deployment may both be named `web`. Some objects, such as Nodes, are cluster-scoped. RBAC can grant a team specific permissions in a namespace. [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)

A **kubeconfig context** selects a cluster, a user, and an optional default namespace. It determines where `kubectl` sends requests and which credentials it uses. RBAC determines what those credentials can do. The default kubeconfig path is `~/.kube/config`.

| Control | What it does |
| --- | --- |
| Resource request | Helps the scheduler find a node with enough allocatable capacity. |
| Resource limit | Caps usage. A CPU limit can cause throttling, and exceeding a memory limit can cause an out-of-memory kill. |
| LimitRange | Supplies omitted resource defaults and checks namespace constraints on individual objects. |
| ResourceQuota | Caps aggregate resources or object counts in a namespace. |
| Pod Security Admission | Evaluates Pod settings against namespace policy. It supports the Privileged, Baseline, and Restricted profiles in enforce, audit, and warn modes. |
| NetworkPolicy | Controls selected Pods' ingress or egress by peers and ports. Enforcement requires a network plugin that supports NetworkPolicy. |

[LimitRange](https://kubernetes.io/docs/concepts/policy/limit-range/) · [ResourceQuota](https://kubernetes.io/docs/concepts/policy/resource-quotas/) · [Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/) · [Network policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

## Review questions

1. What did Borg do, and how did it influence Kubernetes?
2. Which language is Kubernetes primarily written in, and which of its features does the lesson mention?
3. How do Borg and cgroups work at different levels? Which Linux mechanism limits a process group's memory, and which one isolates the process IDs it can see?
4. In Mesos, who offers resources and who decides which tasks to run?
5. How would you apply Twelve-Factor principles to the configuration and state of an app with several replicas?
6. How can two containers in the same Pod communicate and share files?
7. If a Deployment needs three replicas and you delete one Pod, which controller creates the replacement?
8. Which workload would you use for one log collector on each eligible node? Which one gives each database Pod a stable identity?
9. What is the difference between a label, a label selector, and an annotation?
10. If a Pod tolerates a GPU node's taint, what would make Kubernetes require that Pod to run on a GPU node?
11. Which policy supplies a default memory limit for a container? Which policy caps total memory limits across the namespace?
12. Which policy would you use to restrict a Pod's security settings? Which would you use to restrict which Pods can connect to it?
13. Which component stores API objects, which chooses a node for a Pod, and which starts its containers?
14. If a Deployment exists but its Pods are missing, which controllers would you investigate? What if the Pods exist but have no node assignment?
15. Who restarts a crashed container inside an existing Pod? Who creates a replacement if a ReplicaSet's Pod is deleted?
16. Once a Pod has a node assignment, what does the kubelet do before asking the runtime to start its containers?
17. What happens when a readiness probe fails? How does that differ from a failed liveness probe?
18. Why should a client use the Service name instead of a backend Pod's IP address?
19. Which layer lets two Pods communicate directly, and what does a ClusterIP Service add?
20. What does the bridge plugin connect, and why is host-local IPAM alone insufficient for a multi-node cluster?
21. In a VXLAN overlay, why does the outer packet use node IPs while the inner packet keeps the Pod IPs?
