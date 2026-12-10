# CKAD Progress

Mark an introductory topic **Complete** when you can answer its review questions. For labs, use **Not started**, **With guidance**, **Independent**, and **Needs review**. Mark a lab **Independent** after completing it again without consulting the solution and verifying the result on the cluster.

## Fundamentals

| Topic | Status | Next step |
| --- | --- | --- |
| [Kubernetes origins, Linux containers, and Twelve-Factor](notes/01-kubernetes-origins.md) | In progress | Review cgroups and namespaces, Mesos scheduling, and Twelve-Factor principles |
| [Kubernetes terminology](notes/01-kubernetes-origins.md#pods) | In progress | Review workload types, scheduling rules, and namespace policies |
| [Control plane components](notes/01-kubernetes-origins.md#control-plane-components) | In progress | Explain how the controller manager reconciles state and distinguish a container restart from a Pod replacement |
| [Worker node components](notes/01-kubernetes-origins.md#worker-node-components) | In progress | Trace what the kubelet does after a Pod is assigned to its node |
| [Lesson 2 — Container runtimes](notes/02-container-runtimes.md) | In progress | Explain CRI and OCI, then identify the runtime on the practice cluster |

## Exam domains

| Domain | Weight | Status |
| --- | --- | --- |
| [Application Design and Build](notes/03-application-design-and-build.md) | 20% | In progress |
| [Application Deployment](notes/04-deployment-configuration.md) | 20% | In progress |
| [Application Observability and Maintenance](labs/observability/) | 15% | Not started |
| [Application Environment, Configuration and Security](labs/configuration-and-security/) | 25% | Not started |
| [Services and Networking](labs/services-and-networking/) | 20% | Not started |

[Official CKAD curriculum](https://www.cncf.io/training/certification/ckad/)

## Labs

| Objective | Status | Last attempt | Duration | Next step |
| --- | --- | --- | --- | --- |
| [Run a one-off Job](notes/03-application-design-and-build.md#first-exercise) | Not started | — | — | Wait for completion and inspect the Job logs |
| [Configure a Deployment and persist data](labs/deployment/configuration-and-storage/README.md) | Not started | — | — | Inject configuration and read back a file after Pod replacement |
| [Build a ConfigMap and use it in a container](labs/deployment/configmap-colors/README.md) | Not started | — | — | Verify six keys, then read configuration from an environment variable and mounted files |
| [Create, inspect, and scale a Deployment](labs/deployment/deployment-basics/README.md) | Not started | — | — | Compare a Deployment-managed Pod with a standalone Pod |
| [Roll out and roll back a Deployment](labs/deployment/rolling-update/README.md) | Not started | — | — | Set up the practice cluster and run the lab when you reach Deployments |
