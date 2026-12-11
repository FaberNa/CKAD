# Lesson 6 — Expose Applications

## What a Service provides

A Service gives clients a stable name and, for most Service types, an IP address. A selector usually identifies the backend Pods. Kubernetes updates EndpointSlices as matching Pods change. The Service's `port` is the port clients use, and its `targetPort` is the backend port. A NodePort can also have a `nodePort` for traffic addressed to a node.

## Traffic from a ClusterIP Service to a Pod

![Diagram showing kube-proxy watching the API and client traffic reaching a backend Pod through a ClusterIP](images/clusterip-traffic.png)

In the diagram, the Service selects Pods labeled `app=MyApp`, and the backend containers listen on port `9376`. The two paths are:

1. **Configuration:** kube-proxy watches Services and EndpointSlices through the API server. In iptables mode, it programs rules on the node to direct Service traffic to eligible backend endpoints.
2. **Traffic:** The client sends a packet to the Service's ClusterIP and port. The node's rules translate the destination to a selected Pod IP and target port. The packet can reach a Pod on the same node or another node through the Pod network.

The ClusterIP is a virtual address. The API server supplies configuration and does not forward these application packets. The diagram shows iptables mode specifically. Other Service implementations can use different mechanisms. [Kubernetes Service proxy modes](https://kubernetes.io/docs/reference/networking/virtual-ips/)

## Service types

| Type | How clients reach it | When to use it |
| --- | --- | --- |
| `ClusterIP` | Internal DNS name or cluster IP | Default choice for traffic inside the cluster. Use `kubectl port-forward service/web 8080:80` for local testing. |
| `NodePort` | `<node-ip>:<nodePort>`, plus the normal ClusterIP | Useful for reaching a Service through a node when the network allows it. The default NodePort range is 30000–32767. |
| `LoadBalancer` | An address provided by the configured load balancer implementation | Use when you need an external Service endpoint. Without an implementation, the external address can stay pending. Whether it is public or private depends on the configuration. |
| `ExternalName` | A DNS alias to a hostname | Use for a dependency outside the cluster. Kubernetes returns a CNAME, with no Service proxy or Pod selector involved. Clients still connect to the target, so HTTP host headers or TLS names may matter. |

[Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)

### Read Service ports

`kubectl expose deployment/nginx --port=80 --type=NodePort` creates a Service using the Deployment's selector. If `kubectl get svc nginx` shows `80:31230/TCP`, clients inside the cluster can use `nginx:80`. Clients with network access to a node can use `<node-ip>:31230`. A NodePort does not assign a public IP. Node reachability depends on the network and firewall, and Minikube may need its Service tunnel.

| Field | Role in this example |
| --- | --- |
| `port: 80` | Port on the Service's ClusterIP. |
| `targetPort: 80` | Port on the backend Pod. If omitted, it defaults to `port`. |
| `nodePort: 31230` | Port exposed on the nodes. If omitted on a NodePort Service, Kubernetes allocates an available port from the configured range. |

Use `kubectl expose --target-port` to set the backend port. To request a specific node port, set `spec.ports[].nodePort` in the Service manifest and choose a free port within the configured range. A named `targetPort`, such as `http`, also works if Pods declare a container port with that name. Different Pod versions can use different numeric ports behind the same name. Clients keep using the same Service address and port for new connections. A change does not migrate open connections to another backend.

For a NodePort Service with `clusterIP: 10.97.191.46`, `port: 80`, `nodePort: 31070`, and `targetPort: 8000`, an internal client can connect to `10.97.191.46:80`. A client that can reach a node can connect to `<node-ip>:31070`. Both entry points forward to an eligible Pod on port `8000`. The ClusterIP is a virtual entry point, so a NodePort packet does not need to make a separate hop through it.

With `externalTrafficPolicy: Cluster`, a node can forward NodePort traffic to an eligible backend on another node. With `sessionAffinity: None`, the Service does not try to keep new connections from the same client on the same backend. The API server's configured NodePort range determines which node port numbers are available.

### How a LoadBalancer gets its address

A `LoadBalancer` Service normally gets a ClusterIP and an allocated NodePort. The load balancer controller reconciles the Service asynchronously and publishes its address or hostname in `status.loadBalancer.ingress`. In `kubectl get svc`, `EXTERNAL-IP` shows `<pending>` while that status is empty. A NodePort can still work independently if allocated and reachable.

Some implementations forward directly to Pods and support `spec.allocateLoadBalancerNodePorts: false`. Use the provider's documented settings for a reserved address or an internal load balancer. The `spec.loadBalancerIP` field has been deprecated since Kubernetes v1.24. [Kubernetes LoadBalancer Services](https://kubernetes.io/docs/concepts/services-networking/service/#loadbalancer)

## Services without selectors

For a Service with a selector, Kubernetes automatically maintains EndpointSlices for matching Pods. If the Service has no selector, you can supply an EndpointSlice yourself. This gives clients a stable in-cluster Service name for a reachable backend IP, such as a database that is still outside Kubernetes.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: legacy-db
spec:
  ports:
    - name: postgres
      port: 5432
---
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice
metadata:
  name: legacy-db-manual
  labels:
    kubernetes.io/service-name: legacy-db
    endpointslice.kubernetes.io/managed-by: example-admin
addressType: IPv4
ports:
  - name: postgres
    protocol: TCP
    port: 5432
endpoints:
  - addresses:
      - "192.0.2.10"
```

Create both objects in the same namespace. The `kubernetes.io/service-name` label links the EndpointSlice to the Service, and the port names match. Replace the documentation IP with a reachable backend IP before using the example. Clients use `legacy-db:5432`; Service networking sends their traffic to the configured endpoint. You maintain the address as the backend changes. Use backend IPs here, since another Service's ClusterIP cannot be used as an EndpointSlice destination.

An `ExternalName` Service instead returns a DNS alias, and the client connects to the resolved target directly. When a Service already exists in another namespace of the same cluster, clients can often use its qualified DNS name, such as `cart.backend`.

## Switch traffic with Service selectors

During a normal rolling update, old and new Pods can share a label such as `app=web`. If both are Ready and match the Service selector, both can receive traffic for part of the rollout. This works when clients can use either version.

For a **blue-green deployment**, run the versions as two Deployments with distinct selectors, such as `app=web,version=v1` and `app=web,version=v2`. Start with the Service selecting v1. Prepare and verify v2, then change the Service selector:

```bash
kubectl patch service web --type=merge -p '{"spec":{"selector":{"app":"web","version":"v2"}}}'
kubectl get endpointslice -l kubernetes.io/service-name=web
```

The Service keeps its name and ClusterIP. The EndpointSlice controller updates the backend endpoints to match v2. The switch can take time to propagate, and existing connections can continue to use v1. Keep v1 running while validating v2 so you can switch the selector back. Plan separately for incompatible changes to shared data or APIs.

A Deployment manages ReplicaSets. Its own selector is immutable, so the two-Deployment approach gives each version its own stable selector while allowing the Service selector to change.

## Ingress and the ingress controller

An Ingress defines HTTP(S) routing rules. For example, requests for `shop.example.test` can go to the frontend Service while requests for `api.example.test` go to the API Service. An **ingress controller** watches those rules and configures the component that handles the traffic. You need a controller that serves the selected Ingress class.

```text
Browser → ingress controller → frontend Service → ready frontend Pod
```

In an Online Boutique setup, expose the frontend and keep dependencies such as the cart Service available inside the cluster. A single externally reachable Service can use a LoadBalancer directly. Ingress is useful when you want features such as host- or path-based routing for HTTP(S).

### How traffic reaches the ingress controller

![Direct exposure through separate Services compared with a shared external address and an ingress controller routing to internal Services](images/ingress-controller-traffic.png)

In the top path, the client chooses the application by connecting to its exposed port. In the bottom path, the client uses a shared address and standard HTTP(S) port. The ingress controller then chooses the backend using the request's host or path. The diagram uses illustrative port numbers. Using those numbers as NodePorts would require a configured range beyond the default `30000–32767`.

One ingress controller can serve many HTTP routes on a shared external address. Host-based routing can send `shop.example.test` and `api.example.test` to different Services. Path-based routing can send `/shop` and `/api` on the same host to different Services. The controller watches Ingress resources for its class and configures the proxy or load balancer that implements the routes.

A common setup exposes the controller through a Service on ports `80` and `443` and maps those ports to unprivileged ports such as `8080` and `8443` on the controller Pods. The Service can use a LoadBalancer or NodePort, depending on the environment. The controller's listen ports and exposure method depend on its implementation and configuration.

### Route by host and path with TLS

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop
spec:
  ingressClassName: nginx
  tls:
    - hosts: [shop.example.test]
      secretName: shop-tls
  rules:
    - host: shop.example.test
      http:
        paths:
          - path: /shop
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
```

In this example, a request to `https://shop.example.test/shop/cart` matches the hostname and the `/shop` path prefix. The backend port is the Service's `port`, and the Service defines its own `targetPort`. The path rule does not remove `/shop` from the request.

The ingress controller terminates TLS using the certificate and key in `shop-tls`, a `kubernetes.io/tls` Secret in the same namespace as the Ingress. This covers the client-to-controller connection. Encryption from the controller to the backend requires separate configuration. The example assumes an installed IngressClass named `nginx` and that the hostname resolves to the controller's address.

## Gateway API

Gateway API is the successor to Ingress for Kubernetes traffic routing. The core `GatewayClass`, `Gateway`, and `HTTPRoute` resources reached GA in **Gateway API v1.0**. Gateway API is released separately from Kubernetes. A cluster needs the API resources and a compatible controller. [Gateway API versioning](https://gateway-api.sigs.k8s.io/docs/concepts/versioning/)

| Resource | What it defines | Typical owner |
| --- | --- | --- |
| GatewayClass | Which controller manages this class of gateways | Infrastructure administrator |
| Gateway | Where traffic enters, including listener ports, protocols, TLS, and which routes can attach | Platform team |
| HTTPRoute | How HTTP requests match a host, path, or header and which Services receive them | Application team |

For example, the platform team creates a Gateway named `public` with an HTTPS listener. The shop team creates an HTTPRoute with a `parentRefs` entry for `public` and sends `/shop` traffic to the frontend Service. The API team can attach a separate route for `/api`. The Gateway listener's `allowedRoutes` controls which routes can attach. A route referencing a Service in another namespace needs a ReferenceGrant in the backend namespace.

An HTTPRoute can also send traffic to more than one backend. For a canary, use backend weights of `90` for `web-stable` and `10` for `web-canary`. Check the controller's conformance for features such as request mirroring and support for other route types. [Gateway API conformance](https://gateway-api.sigs.k8s.io/geps/gep-917/)

## Service mesh

A service mesh manages traffic between workloads. Its control plane distributes configuration and identity information. Its data plane handles connections and can provide mutual TLS, authorization, traffic routing, and metrics. The available features depend on the implementation. Applications can keep using Kubernetes Service DNS names.

| Project | Role |
| --- | --- |
| Envoy | A general-purpose network proxy. Istio uses it as a sidecar in sidecar mode. |
| Istio | A service mesh that supports per-Pod sidecars and an ambient mode with node-level proxies and optional waypoints for application-layer policy. |
| Linkerd | A service mesh that uses its own lightweight proxy alongside the application containers. |

In Online Boutique, a gateway can receive the browser's HTTPS request. Inside the cluster, the frontend can call the cart Service by name. If both workloads participate in a mesh, the mesh can encrypt that connection with mutual TLS, verify both workload identities, and report latency and errors. [Istio deployment modes](https://istio.io/latest/docs/overview/dataplane-modes/) · [Linkerd architecture](https://linkerd.io/docs/reference/architecture/)

## Practice

Use the [Service types lab](../labs/services-and-networking/expose-applications/README.md) to compare four Service types using one local deployment.

## Review

1. If a Service exposes port `80` and targets `8080`, which port do clients call?
2. What does a NodePort add to a ClusterIP Service?
3. Why might a LoadBalancer Service stay pending?
4. What record does ExternalName return, and where does the client connect?
5. Who implements the rules in an Ingress?
6. During a blue-green switch, which object's selector changes? Which address can clients keep using?
7. Which label links a manually created EndpointSlice to a Service without a selector?
8. Which Gateway API object defines the HTTPS listener, and which one defines where requests for `/shop` go?
9. Which component routes the browser to the frontend, and what can a mesh add to the frontend's call to the cart?
