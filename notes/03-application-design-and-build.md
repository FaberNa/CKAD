# Lesson 3 — Application Design and Build

## Choose the workload

Start with what the application needs Kubernetes to maintain.

| Requirement | Kubernetes object |
| --- | --- |
| Run a standalone instance for a short experiment | Pod |
| Keep a web API running with interchangeable replicas | Deployment |
| Run a database migration to completion | Job |
| Run a task on a schedule | CronJob |
| Run a log collector on every eligible node | DaemonSet |
| Give each replica a stable identity and optionally its own persistent storage | StatefulSet |

Using Online Boutique as an example, a frontend can use a Deployment because its replicas are interchangeable. A one-time data setup task can use a Job. A cluster-wide log collector can use a DaemonSet.

## First exercise

Try a short-lived Job on the local practice cluster. Confirm your context with `kubectl config current-context`, then create and inspect the Job:

```bash
kubectl create namespace ckad-design
kubectl -n ckad-design create job hello --image=busybox:1.37 -- echo "Hello from CKAD"
kubectl -n ckad-design wait --for=condition=complete job/hello --timeout=90s
kubectl -n ckad-design logs job/hello
kubectl -n ckad-design get jobs,pods
```

Look for the message in the logs and a completed Job. Clean up the namespace created for this exercise with `kubectl delete namespace ckad-design`.

## Review

1. What happens when a Job's task exits successfully? How does that differ from a Deployment's normal lifecycle?
2. Which workload would you use for the same task every night?
3. If two containers need to share a network namespace and a volume, when would you put them in the same Pod?
