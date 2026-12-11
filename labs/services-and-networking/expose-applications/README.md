# Expose a Web App with Services

Confirm your local practice context with `kubectl config current-context`. The Minikube commands below assume the profile is named `minikube`. Substitute your local profile name if it differs.

## Lab 7.1 — Expose a Service

From the repository root, create a labeled backend Pod and apply [secondapp-service.yaml](secondapp-service.yaml):

```bash
kubectl create namespace ckad-secondapp
kubectl -n ckad-secondapp run secondapp --image=nginx --labels=example=second
kubectl -n ckad-secondapp wait --for=condition=Ready pod/secondapp --timeout=90s
kubectl -n ckad-secondapp apply -f labs/services-and-networking/expose-applications/secondapp-service.yaml
kubectl -n ckad-secondapp get svc secondapp
kubectl -n ckad-secondapp get endpointslice -l kubernetes.io/service-name=secondapp
kubectl -n ckad-secondapp run client --image=busybox:1.37 --restart=Never --command -- wget -T 5 -qO- http://secondapp/
kubectl -n ckad-secondapp logs -f pod/client --pod-running-timeout=90s
```

The client logs should show the NGINX welcome page. The Service defaults to ClusterIP and sends traffic on port 80 to port 80 of Pods labeled `example=second`. Kubernetes fills in status after creation. Delete the practice namespace with `kubectl delete namespace ckad-secondapp`.

## ClusterIP

```bash
kubectl create namespace ckad-expose
kubectl -n ckad-expose create deployment web --image=nginx
kubectl -n ckad-expose rollout status deployment/web --timeout=90s
kubectl -n ckad-expose expose deployment web --port=80 --target-port=80
kubectl -n ckad-expose run client --image=busybox:1.37 -- sleep 3600
kubectl -n ckad-expose wait --for=condition=Ready pod/client --timeout=90s
kubectl -n ckad-expose exec client -- wget -qO- http://web/
```

The client uses the Service name `web`. To inspect the backends, run `kubectl -n ckad-expose get endpointslice -l kubernetes.io/service-name=web`.

## NodePort

```bash
kubectl -n ckad-expose expose deployment web --name=web-node --type=NodePort --port=80 --target-port=80
kubectl -n ckad-expose get service web-node
kubectl -n ckad-expose get service web-node -o yaml
minikube -p minikube service web-node -n ckad-expose --url
```

Open the printed URL. On drivers that need a tunnel, keep the command running while testing.

## LoadBalancer

```bash
kubectl -n ckad-expose expose deployment web --name=web-lb --type=LoadBalancer --port=80 --target-port=80
minikube -p minikube tunnel
```

Keep the tunnel running and use another terminal to run `kubectl -n ckad-expose get service web-lb`. When an external address appears, try it on port 80. The address and reachability depend on the local driver and tunnel.

## ExternalName

```bash
kubectl -n ckad-expose create service externalname docs --external-name=kubernetes.io
kubectl -n ckad-expose exec client -- nslookup docs.ckad-expose.svc.cluster.local
```

Inspect the DNS alias. If your cluster uses a different DNS suffix, substitute it for `cluster.local`.

## Clean up

Stop any running Minikube tunnel with Ctrl+C and delete the practice namespace with `kubectl delete namespace ckad-expose`.
