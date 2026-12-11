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
| [Application Observability and Maintenance](notes/07-troubleshooting-applications.md) | 15% | In progress |
| [Application Environment, Configuration and Security](notes/05-security.md) | 25% | In progress |
| [Services and Networking](notes/06-expose-applications.md) | 20% | In progress |

[Official CKAD curriculum](https://www.cncf.io/training/certification/ckad/)

## Labs

| Objective | Status | Last attempt | Duration | Next step |
| --- | --- | --- | --- | --- |
| [Run a one-off Job](notes/03-application-design-and-build.md#first-exercise) | Not started | — | — | Wait for completion and inspect the Job logs |
| [Configure a Deployment and persist data](labs/deployment/configuration-and-storage/README.md) | Not started | — | — | Inject configuration and read back a file after Pod replacement |
| [Build a ConfigMap and use it in a container](labs/deployment/configmap-colors/README.md) | Not started | — | — | Verify six keys, then read configuration from an environment variable and mounted files |
| [Test RBAC and Pod Security Admission](labs/configuration-and-security/api-access/README.md) | Not started | — | — | Compare an authorized request with one that admission rejects |
| [Lab 6.3 — Working with a ServiceAccount](labs/configuration-and-security/serviceaccount-secrets/README.md) | Not started | — | — | Verify that a RoleBinding scopes the ClusterRole's permissions to one namespace |
| [Restrict Pod traffic with a NetworkPolicy](labs/configuration-and-security/network-policy/README.md) | Not started | — | — | Compare allowed and blocked clients on a cluster with policy enforcement |
| [Lab 6.4 — Default-deny ingress and egress](labs/configuration-and-security/network-policy/README.md#lab-64--default-deny-ingress-and-egress) | Not started | — | — | Compare blocked Pod-to-Pod traffic with working localhost traffic |
| [Expose a web app with Services](labs/services-and-networking/expose-applications/README.md) | Not started | — | — | Compare internal, node, load balancer, and DNS alias access |
| [Lab 7.1 — Expose a Service](labs/services-and-networking/expose-applications/README.md#lab-71--expose-a-service) | Not started | — | — | Verify that a Service selects the labeled Pod and responds to a client |
| [Diagnose and fix an image pull failure](labs/observability/image-pull/README.md) | Not started | — | — | Find the error in Pod events, fix the image, and verify the replacement starts |
| [Create, inspect, and scale a Deployment](labs/deployment/deployment-basics/README.md) | Not started | — | — | Compare a Deployment-managed Pod with a standalone Pod |
| [Roll out and roll back a Deployment](labs/deployment/rolling-update/README.md) | Not started | — | — | Set up the practice cluster and run the lab when you reach Deployments |
