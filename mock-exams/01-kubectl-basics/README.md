# Exam Lab 01 — Kubectl Basics

On your practice cluster, confirm the active context, then list the Pods in the current namespace.

```bash
kubectl config current-context
kubectl get pod
```

Find the `NAME`, `READY`, `STATUS`, and `RESTARTS` columns. If the namespace is empty, compare with Pods across the cluster:

```bash
kubectl get pod -A
```

Use built-in help to find a command or check which flags it accepts:

```bash
kubectl --help
kubectl get pod --help
```

## Filter and inspect Pods

```bash
kubectl get pods --show-labels
kubectl get pods -l type=web-app --show-labels
kubectl get pods -o wide
```

First, find the `LABELS` column. The `-l` flag selects only Pods with the exact label `type=web-app`, so an empty result means no Pods match in the current namespace. In wide output, find the `IP` column for the Pod IP and the `NODE` column for the node name. `NAME` is the Pod name.

If your shell already has `alias k=kubectl`, you can shorten the last command to `k get pods -o wide`.

## Inspect a Service's ports

If the exercise provides a Service named `hostnames`, inspect its ports in the current namespace:

```bash
kubectl get svc hostnames
kubectl describe svc hostnames
```

In the example output, `ClusterIP` and `80/TCP` mean clients inside the cluster can connect to `hostnames:80`. In `describe`, look for `TargetPort` to see the port the Service forwards to on its backend Pods.

## Check a Service's configuration and backends

```bash
kubectl get service hostnames -o yaml
kubectl get endpoints hostnames
kubectl get endpointslice -l kubernetes.io/service-name=hostnames
```

In the Service YAML, look for `spec.selector`, `spec.ports[].port`, and `spec.ports[].targetPort`. The legacy Endpoints output shows backend IPs and ports. EndpointSlices also expose backend readiness when you inspect their YAML. If there are no ready backend addresses, check whether the Service selector matches the intended Pods and whether those Pods are Ready.

## Run a temporary test Pod

Run this in the same namespace as the Service. Both commands use the current namespace unless you pass `-n <namespace>`.

```bash
kubectl run -it --rm --restart=Never busybox --image=busybox:1.28 --command -- sh
```

From the shell, test the Service with `wget -O- http://hostnames:80/`. Type `exit` to leave the shell. The attached `kubectl run` session deletes the test Pod on exit because of `--rm`. The `--restart=Never` flag prevents the kubelet from restarting the completed container.

## Label nodes for scheduling practice

On the exam practice cluster, list the nodes first. Use the actual node names if they differ from `controlplane` and `node01`. This example needs two nodes.

```bash
kubectl get nodes
kubectl label node controlplane availability-zone=zone1 --overwrite
kubectl label node node01 availability-zone=zone2 --overwrite
kubectl get nodes -L availability-zone
```

`--overwrite` replaces an existing value for the same key. `availability-zone` is a custom label in this exercise. A Pod can use it in a `nodeSelector` or node affinity rule. Setting the label alone does not move running Pods.

## Run a countdown Job

From the repository root, apply [job-countdown.yaml](job-countdown.yaml) in your practice namespace.

```bash
kubectl apply -f mock-exams/01-kubectl-basics/job-countdown.yaml
kubectl wait --for=condition=complete job/countdown --timeout=90s
kubectl logs job/countdown
kubectl get pods -l batch.kubernetes.io/job-name=countdown
```

The logs show the numbers 9 through 1, each on its own line. The Job completes when the process exits successfully. With `restartPolicy: Never`, the kubelet leaves the finished container stopped. To run the countdown again, delete the Job with `kubectl delete job countdown` before applying the manifest again.

## Run a CronJob every minute

From the repository root, apply [cronjob.yaml](cronjob.yaml) in your practice namespace:

```bash
kubectl apply -f mock-exams/01-kubectl-basics/cronjob.yaml
kubectl get cronjob hello
kubectl get jobs --watch
```

`* * * * *` schedules a Job every minute. Once a generated Job appears, press Ctrl+C and run `kubectl logs job/<generated-job-name>` with its actual name. The logs show the date and a greeting. `OnFailure` lets the kubelet restart the container if it exits with an error.

To test the template immediately, run `kubectl create job hello-now --from=cronjob/hello`, then `kubectl wait --for=condition=complete job/hello-now --timeout=90s` and `kubectl logs job/hello-now`. Clean up with `kubectl delete cronjob hello`. If you created the manual Job, also run `kubectl delete job hello-now`.

## Stream logs from a shared volume

If the `volumes` namespace is missing, create it with `kubectl create namespace volumes`. From the repository root, apply [shared-pod.yaml](shared-pod.yaml):

```bash
kubectl apply -f mock-exams/01-kubectl-basics/shared-pod.yaml
kubectl -n volumes wait --for=condition=Ready pod/shared-pod --timeout=90s
kubectl -n volumes logs -f shared-pod -c reader
```

The writer appends a timestamp to `/data/out.log` every two seconds. The reader waits for the file and streams it to stdout from a read-only mount of the same `emptyDir`. This is a logging sidecar pattern. Press Ctrl+C to stop following the logs, then delete the Pod with `kubectl -n volumes delete pod shared-pod`. Deleting the Pod also removes its `emptyDir`.
