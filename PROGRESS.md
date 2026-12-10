# CKAD Progress

Mark an introductory topic **Complete** when you can answer its review questions. For labs, use **Not started**, **With guidance**, **Independent**, and **Needs review**. Mark a lab **Independent** after completing it again without consulting the solution and verifying the result on the cluster.

## Fundamentals

| Topic | Status | Next step |
| --- | --- | --- |
| [Kubernetes origins, Linux containers, and Twelve-Factor](notes/01-kubernetes-origins.md) | In progress | Review cgroups and namespaces, Mesos scheduling, and Twelve-Factor principles |
| [Kubernetes terminology](notes/01-kubernetes-origins.md#pods) | In progress | Review workload types, scheduling rules, and namespace policies |
| [Control plane components](notes/01-kubernetes-origins.md#control-plane-components) | In progress | Explain how the controller manager reconciles state and distinguish a container restart from a Pod replacement |
| [Worker node components](notes/01-kubernetes-origins.md#worker-node-components) | In progress | Trace what the kubelet does after a Pod is assigned to its node |

## Exam domains

| Domain | Weight | Status |
| --- | --- | --- |
| [Application Design and Build](labs/design-and-build/) | 20% | Not started |
| [Application Deployment](labs/deployment/) | 20% | Not started |
| [Application Observability and Maintenance](labs/observability/) | 15% | Not started |
| [Application Environment, Configuration and Security](labs/configuration-and-security/) | 25% | Not started |
| [Services and Networking](labs/services-and-networking/) | 20% | Not started |

[Official CKAD curriculum](https://www.cncf.io/training/certification/ckad/)

## Labs

| Objective | Status | Last attempt | Duration | Next step |
| --- | --- | --- | --- | --- |
| [Roll out and roll back a Deployment](labs/deployment/rolling-update/README.md) | Not started | — | — | Set up the practice cluster and run the lab when you reach Deployments |
