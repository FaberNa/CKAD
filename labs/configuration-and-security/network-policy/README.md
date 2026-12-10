# Restrict Pod Traffic with a NetworkPolicy

Use a local practice cluster with a network plugin that enforces NetworkPolicy. Confirm your context with `kubectl config current-context`. Run the following commands from the repository root.

## Set up the Pods

```bash
kubectl create namespace ckad-netpol
kubectl -n ckad-netpol run web --image=nginx --labels=app=web
kubectl -n ckad-netpol run allowed --image=busybox:1.37 --labels=access=granted -- sleep 3600
kubectl -n ckad-netpol run blocked --image=busybox:1.37 --labels=access=denied -- sleep 3600
kubectl -n ckad-netpol wait --for=condition=Ready pod/web pod/allowed pod/blocked --timeout=120s
web_ip=$(kubectl -n ckad-netpol get pod web -o jsonpath='{.status.podIP}')
kubectl -n ckad-netpol exec allowed -- wget -T 5 -qO- "http://$web_ip/"
kubectl -n ckad-netpol exec blocked -- wget -T 5 -qO- "http://$web_ip/"
```

Both clients should reach NGINX before the policy is applied.

## Apply the policy and repeat the checks

```bash
kubectl -n ckad-netpol apply -f labs/configuration-and-security/network-policy/allow-selected-clients.yaml
kubectl -n ckad-netpol describe networkpolicy allow-selected-clients
kubectl -n ckad-netpol exec allowed -- wget -T 5 -qO- "http://$web_ip/"
kubectl -n ckad-netpol exec blocked -- wget -T 5 -qO- "http://$web_ip/"
```

The policy selects `app=web` as its destination. It allows TCP port 80 from Pods with `access=granted` in the same namespace. The allowed client should still reach NGINX. The blocked client should fail after policy enforcement takes effect, so retry briefly if it succeeds immediately. If it keeps reaching NGINX, verify that your network plugin enforces NetworkPolicy.

Delete the exercise namespace with `kubectl delete namespace ckad-netpol`.

## Lab 6.4 — Default-deny ingress and egress

Use a fresh namespace so the policy affects only this exercise. Create a ServiceAccount with the same name as in Lab 6.3. ServiceAccounts are namespaced, so this is a separate identity and does not inherit the Secret permissions. Neither container needs to call the API, so the Pod disables automatic token mounting.

```bash
kubectl create namespace ckad-default-deny
kubectl -n ckad-default-deny create serviceaccount secret-access-sa
kubectl -n ckad-default-deny apply -f labs/configuration-and-security/network-policy/paired-web.yaml
kubectl -n ckad-default-deny run client --image=busybox:1.37 -- sleep 3600
kubectl -n ckad-default-deny wait --for=condition=Ready pod/paired-web pod/client --timeout=120s
paired_ip=$(kubectl -n ckad-default-deny get pod paired-web -o jsonpath='{.status.podIP}')
kubectl -n ckad-default-deny exec client -- wget -T 5 -qO- "http://$paired_ip:8080/"
```

The Pod uses an unprivileged NGINX image listening on port `8080`. The client should reach it before applying the policy.

```bash
kubectl -n ckad-default-deny apply -f labs/configuration-and-security/network-policy/allclosed.yaml
kubectl -n ckad-default-deny exec client -- wget -T 5 -qO- "http://$paired_ip:8080/"
kubectl -n ckad-default-deny exec paired-web -c busy -- wget -T 5 -qO- http://127.0.0.1:8080/
```

The empty `podSelector: {}` selects all Pods in the namespace. With both policy types and no allow rules, the connection from the separate client Pod should fail once the network plugin enforces the policy. The BusyBox container should still reach NGINX over `localhost` because both containers share a Pod network namespace. The policy also isolates Pods' outbound connections, including DNS unless a separate egress policy allows it.

Delete the exercise namespace with `kubectl delete namespace ckad-default-deny`.
