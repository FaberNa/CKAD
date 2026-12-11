# Lesson 7 — Troubleshooting Applications

## Follow the symptom

| What you see | Where to look next |
| --- | --- |
| Deployment has fewer available replicas than requested | Check rollout status, then inspect its Pods. |
| Pod is Pending or a container has not started | Read Pod events with `kubectl describe pod`. Look for scheduling, image pull, or volume errors. |
| Container starts and exits repeatedly | Check `kubectl logs <pod> -c <container> --previous` and the last termination reason in `kubectl describe pod`. |
| Pod is Running but traffic fails | Check readiness, Service selectors and EndpointSlices, then DNS and NetworkPolicy. |
| Failures affect multiple workloads on one node | Check node conditions and examine kubelet and runtime logs if you have node access. |

Confirm the context and namespace first. Identify the failing layer, make one change, and verify recovery from the client's perspective. Try the [image pull lab](../labs/observability/image-pull/README.md).

## Basic troubleshooting steps

1. **Start with the command output.** Check the exact error, context, namespace, and resource name. For an API permission error, test the specific operation with `kubectl auth can-i`.
2. **Check Pod state and events.** Use `kubectl get pods -o wide` and `kubectl describe pod <pod>`. If the container started, inspect its logs. For an app that writes only to files, configure it to log to stdout or use a sidecar to collect files from a shared volume.
3. **Test from the workload's network.** If the container has a shell, open it and check the failing connection. For example, after creating the NGINX Deployment, run the commands below in your practice namespace. If the image lacks diagnostic tools, use an authorized debug container when available.

   ```bash
   kubectl create deployment troubleshoot --image=nginx
   kubectl rollout status deployment/troubleshoot --timeout=90s
   kubectl logs deployment/troubleshoot
   kubectl exec -it deployment/troubleshoot -- /bin/sh
   ```

4. **Separate DNS from connectivity.** Compare a lookup of the Service name with a connection to a backend Pod IP on its target port. Check Service ports, EndpointSlices, NetworkPolicy, and node-to-node routing if the symptoms point there.
5. **Check node and cluster components when failures are wider.** Inspect node conditions and allocatable resources. Use events to identify the relevant component before checking kubelet, runtime, scheduler, or controller logs. For suspected security issues, check RBAC and admission errors at the API, and security context or SELinux/AppArmor denials at the workload or node.

## Debug a running Pod

Start with `kubectl get pods` and `kubectl describe pod <pod-name>`. A Pending Pod may be waiting for scheduling, storage, or container setup. Check its events. A Running Pod can still be unready or restarting. Check the Ready condition, restart count, last termination reason, and probe events.

| What you need | Command |
| --- | --- |
| Read the application's current output | `kubectl logs <pod-name> -c <container-name>` |
| Read output from the previous container instance | `kubectl logs <pod-name> -c <container-name> --previous` |
| Use a shell already in the image | `kubectl exec -it <pod-name> -c <container-name> -- /bin/sh` |
| Bring your own network tools | `kubectl debug -it <pod-name> --image=busybox:1.37 -- /bin/sh` |

The last command adds an ephemeral container that shares the Pod's network namespace. For example, try `nslookup web` and `wget -T 5 -O- http://web/` if a Service named `web` exists in that namespace. Ephemeral containers have been stable since Kubernetes v1.25. Adding one requires access to the `pods/ephemeralcontainers` subresource and must pass admission policy. Use a logging sidecar in the workload template when you need ongoing collection from a shared volume. [Debug running Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/)

For node-wide issues on a practice cluster you administer, use `kubectl get nodes` and then `kubectl debug node/<node-name> -it --image=busybox:1.37 -- /bin/sh` if permitted. This creates a separate debug Pod on that node. Commands such as `ps` and `df` help inspect processes and disk space, and the node filesystem is mounted at `/host`. Delete the generated debug Pod after exiting the shell. [Debug a node](https://kubernetes.io/docs/tasks/debug/debug-cluster/kubectl-node-debug/)

## Troubleshoot node, network, and security issues

Start with the exact error. For an API `Forbidden` response, check the message for an authorization denial or an admission policy violation. Use `kubectl auth can-i` to test authorization. If the Pod exists but the application reports permission errors, check its security context, file ownership, and any SELinux or AppArmor denials in node or audit logs. Test the smallest relevant policy change in an isolated practice environment when you need to confirm the cause.

For networking issues, test from the affected source Pod and record the destination and port:

1. Compare a Service DNS lookup, a connection to the Service IP, and a connection to a backend Pod IP on its target port. Check CoreDNS logs if lookups fail, and check EndpointSlices and the Service dataplane if the backend IP works but the Service IP fails.
2. Compare Pod-to-Pod connections on the same node and across nodes. Use `kubectl get pods -o wide` to find their nodes. A cross-node-only problem points toward the CNI dataplane or the network between nodes. Check the CNI components and recent changes to routes, firewall rules, and the underlying network.
3. Check source egress and destination ingress policies. Verify the selectors against actual Pod and namespace labels.
4. With authorized node access, use tools such as `ping` or `traceroute` to investigate the node path. Reproduce the failing TCP or UDP connection as well, since these tools alone do not prove that the application port is reachable. When Service forwarding is the failing layer, check the configured implementation, such as kube-proxy in nftables mode or a CNI-provided replacement.

## Troubleshoot after an upgrade

Kubernetes components, distributions, and add-ons can change on separate release schedules. Start by identifying what changed. Use `kubectl version` to check the client and API server versions. Use `kubectl get nodes -o wide` to check kubelet and container runtime versions. Check installed add-on versions separately.

Reproduce the symptom, capture the exact error and relevant events, and identify the component responsible. Read the release notes and known issues for that component and the versions involved. Test one explanation at a time and verify the outcome before making another change.

For example, if a `LoadBalancer` Service stays `Pending` after an upgrade, check `kubectl describe service <name>` for events. Then investigate the component that provides load balancers in that environment, such as a cloud-controller-manager or an installed load balancer controller. Check that component's release notes and issue tracker for the versions involved. On Minikube, check whether the lab's `minikube tunnel` is running.

## Monitor applications and read logs

- **Current health:** Use `kubectl get pods -o wide`, `kubectl describe pod`, and `kubectl rollout status` to see Pod status, events, and deployment progress.
- **Resource usage:** Use `kubectl top pod --containers` when the Metrics API is available. Use a monitoring system such as Prometheus for trends in usage, errors, and latency.
- **Application logs:** Use `kubectl logs <pod> -c <container>` for output from the current container. Add `--previous` to inspect the preceding instance if it exists. An image pull failure can occur before any application logs are produced.
- **System component logs:** Identify the system Pod with `kubectl -n kube-system get pods -o wide` and use `kubectl -n kube-system logs <pod>` if the component runs as an accessible Pod. Managed clusters may expose control plane logs elsewhere.
- **Node agent logs:** On a Minikube node with systemd, try `minikube ssh -- sudo journalctl -u kubelet -n 100 --no-pager` for the default profile. Specify `-p <profile>` if needed. Inspect the runtime's service logs separately if the failure involves pulling or starting containers.

### Find system and agent logs

The right command depends on how the component is deployed:

| Component | Where to start |
| --- | --- |
| kube-scheduler or kube-proxy | If it runs as a Pod, locate it with `kubectl -n kube-system get pods -o wide`, then use `kubectl -n kube-system logs <pod-name>`. |
| kubelet | On the affected systemd node, use `sudo journalctl -u kubelet --since '30 minutes ago' --no-pager`. |
| Container runtime | Check the node's runtime version with `kubectl get nodes -o wide`. On a systemd node, use the matching service unit, such as `containerd`, `crio`, or `docker` if that runtime is in use. |

Managed control planes may expose component logs through the provider. On nodes without systemd, check the supervisor, service configuration, or log collector for the log destination. File paths vary by installation.

The systemd journal can be persistent or volatile depending on its storage configuration. Persistent journals are normally stored under `/var/log/journal`. Configure retention and size limits in journald for journal logs. File logs need retention and rotation appropriate to the component that writes them.

## Monitor with Prometheus and Grafana

Monitoring collects measurements over time. **Infrastructure metrics** include node CPU and memory usage and container restarts. **Application metrics** include request rate, error rate, and response latency.

Prometheus discovers and periodically scrapes configured metrics endpoints, stores the samples as time series, and lets you query them with PromQL. An application can expose metrics through an instrumented endpoint such as `/metrics`. Exporters can expose metrics from other systems. Grafana queries a source such as Prometheus and displays the results in dashboards.

For example, if the Online Boutique frontend feels slow, graph its request rate, error rate, and latency around the time the issue started. Compare those graphs with cart service latency and container CPU usage. A rise in cart latency at the same time is a clue worth checking against logs or traces.

## Collect and retain logs

Applications write to stdout and stderr. The container runtime captures those streams in node-local log files, and the kubelet serves them to `kubectl logs`. For example:

```bash
kubectl -n ckad-debug logs deployment/debug-web
kubectl -n ckad-debug logs <pod-name> -c nginx --previous
```

Replace `<pod-name>` with a Pod from the image pull lab. The second command is useful only if that container has a previous instance. Local retention is limited by rotation and cleanup. After a Pod is deleted, plan to retrieve its logs from a central backend.

A node-level collector such as Fluent Bit can run as a DaemonSet, read container logs, attach Kubernetes metadata, and forward the records. The backend stores and indexes the records for search and retention. For example, Elasticsearch can store and index logs, and Kibana can search and visualize them. A cloud logging service can also serve as the backend. [Kubernetes logging architecture](https://kubernetes.io/docs/concepts/cluster-administration/logging/)

For an intermittent error, use metrics to find the affected time window, then filter logs by namespace, workload, container, and timestamp. Distributed traces, when available, show how one request traveled through multiple services.

## Troubleshoot Kubernetes agents and controllers

Start with the object's events and check which step failed. Follow that step to the responsible component.

| Symptom | Component and first check |
| --- | --- |
| Deployment exists but no Pods are created | Check ReplicaSet events for admission or quota errors, then check the Deployment and ReplicaSet controllers if needed. |
| A Pod has no assigned node | Check for `FailedScheduling` events. Look for insufficient allocatable CPU or memory, unmatched taints, or storage constraints before inspecting scheduler logs. |
| A Pod has a node but its containers cannot start | Check Pod events for image pull, mount, or sandbox errors. Inspect the kubelet and container runtime on that node if events are insufficient. |
| A system Pod is Pending or restarting | Check `kubectl -n kube-system get pods -o wide`, then describe the Pod and read current or previous logs if its container started. |

Use `kubectl describe node <node-name>` to check node conditions, allocatable capacity, and allocated requests. Use `kubectl top node` to see recent usage when the Metrics API is available. If a controller cannot reconcile, check its logs for API access errors and correlate their timestamps with object events.

## Conformance testing and certification

Kubernetes conformance tests check whether a cluster implementation behaves as expected for required Kubernetes APIs. Sonobuoy can run the conformance suite and collect results. CNCF software certification is a program for Kubernetes distributions and platforms that demonstrate conformance. CKAD certifies a person's application development skills. Use application smoke tests to verify that a particular workload and its dependencies work in your environment. [CNCF software conformance](https://www.cncf.io/training/certification/software-conformance/)

For example, after upgrading a customized distribution, run the conformance suite appropriate for its Kubernetes version to verify required behavior. A passing result supports portability across Kubernetes distributions. Then run an application smoke test, such as a checkout in Online Boutique, to verify its configuration and dependencies. Cluster conformance and application health answer separate questions.

Certification applies to the submitted Kubernetes offering and version under the conformance program. It gives teams a common baseline for required Kubernetes API behavior. When moving a workload, also verify its environment-specific dependencies, such as the target StorageClass, external load balancer, and any installed CRDs or controllers.

## More resources

- Start with the documentation index for monitoring, logging, and debugging. [Kubernetes troubleshooting overview](https://kubernetes.io/docs/tasks/debug/)
- Investigate workload failures. [Troubleshooting applications](https://kubernetes.io/docs/tasks/debug/debug-application/) · [Debug Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)
- Diagnose Service discovery and connectivity. [Debug Services](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/)
- Investigate node and control plane failures. [Troubleshooting clusters](https://kubernetes.io/docs/tasks/debug/debug-cluster/)
- Search for known Kubernetes bugs by symptom and version. [Kubernetes GitHub issues](https://github.com/kubernetes/kubernetes/issues)
- Ask questions or discuss an issue with the community. [Kubernetes Slack](https://slack.k8s.io/) · [Kubernetes community forums](https://discuss.kubernetes.io/)

## Review

1. If a Pod reports `ImagePullBackOff`, which command would you run first and why?
2. When is `kubectl logs --previous` useful?
3. If three unrelated Pods fail on one node, which agent's logs would you inspect?
4. What do Kubernetes conformance tests tell you about the cluster?
5. If a LoadBalancer Service stays pending after an upgrade, what would you verify before searching for a Kubernetes bug?
6. Which metrics would you compare if the storefront becomes slow but all Pods still show Running?
7. Where would you look for application logs after the Pod has been deleted?
