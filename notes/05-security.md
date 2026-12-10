# Lesson 5 — Kubernetes Security

## Learning objectives

- Explain the flow of Kubernetes API requests.
- Configure and verify authorization rules with RBAC.
- Examine how clients and workloads authenticate to the API server.
- Restrict Pod traffic with NetworkPolicy.

## Three stages of API access

For a request to create a Pod, the API server evaluates identity, permissions, and the proposed object in that order.

| Stage | Question | Example |
| --- | --- | --- |
| Authentication | Who sent the request? | A kubeconfig can use a client certificate or obtain a token through an exec credential plugin. A workload can authenticate with a ServiceAccount token. |
| Authorization | Can this identity perform this action? | RBAC allows a ServiceAccount to create Pods in one namespace. |
| Admission | Does the proposed object meet cluster policy? | Pod Security Admission rejects a Pod whose security settings violate the namespace's policy. |

Read-only requests such as `get` and `list` go through authentication and authorization. Admission applies to write requests and certain other operations. [Kubernetes admission control](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)

## Authentication

A kubeconfig context selects a cluster, a user entry, and optionally a default namespace. The user entry supplies credentials, such as a client certificate or an identity-provider token. A **ServiceAccount** is a namespaced identity for workloads. Its API username has the form `system:serviceaccount:<namespace>:<name>`. Use `kubectl auth whoami` to see which identity the API server recognizes for your current context.

For a local authentication check, compare `kubectl config current-context` with `kubectl auth whoami`. The context identifies your local configuration selection. The API response identifies the authenticated user and groups. Then run `kubectl auth can-i create pods -n ckad-security` to test what that identity is authorized to do.

## Role-based access control (RBAC)

kubeadm configures the API server with Node and RBAC authorization by default. The Node authorizer handles requests from kubelets based on their node identity and assigned workload. RBAC grants API permissions through roles and bindings. Authentication still establishes the identity before either authorizer evaluates the request. [kubeadm configuration reference](https://kubernetes.io/docs/reference/config-api/kubeadm-config.v1beta4/)

Roles describe allowed verbs and resources. Bindings grant those rules to a user, group, or ServiceAccount. RBAC grants are additive.

| Object | Purpose |
| --- | --- |
| Role | Defines rules in one namespace. |
| ClusterRole | Defines reusable rules for namespaced resources or rules for cluster-scoped resources. |
| RoleBinding | Grants a Role or ClusterRole within one namespace. |
| ClusterRoleBinding | Grants a ClusterRole across the cluster. |

Use `kubectl auth can-i create pods -n ckad-security` to test authorization. A `yes` means the request is authorized. The submitted Pod still has to pass admission. [Kubernetes RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)

### Read an RBAC rule and binding

A rule combines an API group, resource, and Kubernetes verbs. For example, Pods are in the core API group (`""`), while Deployments are in `apps`. Verbs include `get`, `list`, `watch`, `create`, `update`, `patch`, and `delete`. Subresources can have separate permissions. For example, reading logs uses `get` on `pods/log`.

The following objects assume the `dev` namespace exists and authentication supplies the username `alice`:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: dev
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: alice-pod-reader
  namespace: dev
subjects:
  - kind: User
    name: alice
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

The same binding pattern supports a `Group` or `ServiceAccount` subject. User and group names come from authentication, such as a client certificate or an identity provider. A ServiceAccount is a Kubernetes object. A kubeconfig context selects a default namespace, while the binding grants the permission. Authenticate as the intended subject and test both an allowed action and an action that should be denied. Aggregated ClusterRoles can collect rules from other ClusterRoles selected by label.

The [ServiceAccount and Secret access lab](../labs/configuration-and-security/serviceaccount-secrets/README.md) binds a ClusterRole in just one namespace and checks both allowed and denied actions.

## Admission controllers

After authentication and authorization, admission evaluates a write request before the object is persisted. Mutating admission can change the object, such as applying default resource requests. Validating admission checks the resulting object. A rejection stops the request. For example, ResourceQuota can reject a creation request that would exceed the namespace quota.

Kubernetes includes built-in admission plugins that cluster administrators can configure on the API server. It also supports external admission webhooks. A mutating webhook can add labels or inject a sidecar. A validating webhook can reject an object based on a custom rule, such as requiring images from an approved registry. Policy systems such as Gatekeeper and Kyverno can enforce organizational rules. [Kubernetes admission control](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)

On a self-managed control plane, administrators can enable additional built-in plugins with `--enable-admission-plugins` or disable plugins with `--disable-admission-plugins`. For example, `--enable-admission-plugins=NamespaceLifecycle,LimitRanger` explicitly enables those plugins. External webhook rules are registered through `MutatingWebhookConfiguration` or `ValidatingWebhookConfiguration`. For matching requests, the API server calls the configured webhook and handles failures according to its timeout and failure policy.

## Security contexts

A security context configures the privileges and identity of processes running in a Pod. Set defaults for the Pod under `spec.securityContext`, and set options for an individual container under `spec.containers[].securityContext`. When both levels specify the same setting, the container setting takes precedence.

| Setting | Scope | Effect |
| --- | --- | --- |
| `runAsNonRoot`, `runAsUser` | Pod or container | Requires a non-root identity or selects the Linux UID. |
| `fsGroup` | Pod | Adds a supplemental group and can help the process access supported mounted volumes. |
| `allowPrivilegeEscalation` | Container | Controls whether a process can gain additional privileges. |
| `capabilities` | Container | Adds or drops individual Linux privileges. |
| `readOnlyRootFilesystem` | Container | Makes the image's root filesystem read-only. |

`runAsNonRoot: true` requires a non-root process. An image configured to run as root can fail to start with that setting. Choose an image that supports non-root operation or specify a supported nonzero UID and ensure it can access the files and ports it needs. In the [security lab manifest](../labs/configuration-and-security/api-access/restricted-pod.yaml), the Pod uses UID `1000` and the container disables privilege escalation and drops all capabilities.

The security context describes how a workload should run. Pod Security Admission can independently reject a Pod whose security context violates namespace policy.

If admission accepts a Pod with `runAsNonRoot: true` but the image defaults to UID 0, the kubelet can leave the container in `CreateContainerConfigError`. The Pod exists, so use `kubectl describe pod nginx` to see the startup error in its events. If admission rejects the creation request, `kubectl apply` reports the policy violation and the new Pod is never stored. A cluster's admission policy determines which privilege settings users may request, so check the namespace policy before testing.

## Pod Security Admission

Set namespace labels to apply one of the Pod Security Standards profiles: **Privileged**, **Baseline**, or **Restricted**. Privileged is the least restrictive. Baseline blocks common privilege escalations. Restricted adds requirements such as running as non-root, disabling privilege escalation, dropping Linux capabilities, and using an allowed seccomp profile.

- `enforce` rejects Pods that violate the policy.
- `warn` returns a warning to the client.
- `audit` adds information to the audit event when auditing is configured.

Choose a **level** for each **mode** independently. From least to most restrictive, the levels are Privileged, Baseline, and Restricted. For example, enforce Baseline while warning about and auditing Restricted violations before a stricter rollout:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: app-security
  labels:
    pod-security.kubernetes.io/enforce: baseline
    pod-security.kubernetes.io/enforce-version: latest
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/warn-version: latest
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/audit-version: latest
```

Use `latest` to follow the API server's current policy version, or pin a supported Kubernetes minor version for predictable policy rules across upgrades. Updating the namespace labels leaves existing Pods running. Future Pods, including replacements created by a Deployment, must satisfy the new enforce level.

The [API access lab](../labs/configuration-and-security/api-access/README.md) grants one ServiceAccount permission to create Pods and shows that a Pod request can pass RBAC and still fail admission. [Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/)

## Network policies

RBAC controls calls to the Kubernetes API. A **NetworkPolicy** controls network connections involving selected Pods. It requires a network plugin that enforces NetworkPolicy.

Use `podSelector` to select the Pods the policy applies to, `policyTypes` to select ingress or egress, and rules to allow traffic by peer and port. A peer can match Pods, namespaces, or an IP block. Once a Pod is isolated in a direction, the policies selecting it contribute allowed traffic in that direction. If both endpoints are isolated, the source's egress policy and destination's ingress policy must both allow the connection.

By default, Kubernetes namespaces share the Pod network. A Pod stays open in a direction until a NetworkPolicy selects it for that direction. Calico and Cilium can enforce these policies. Flannel by itself provides Pod networking and needs a separate policy engine for enforcement. Check which networking implementation the cluster uses before relying on a policy test.

### Worked example: database ingress and egress

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: ingress-egress-policy
  namespace: default
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - ipBlock:
            cidr: 172.17.0.0/16
            except:
              - 172.17.1.0/24
        - namespaceSelector:
            matchLabels:
              project: myproject
        - podSelector:
            matchLabels:
              role: frontend
      ports:
        - protocol: TCP
          port: 6379
  egress:
    - to:
        - ipBlock:
            cidr: 10.0.0.0/24
      ports:
        - protocol: TCP
          port: 5978
```

The policy selects database Pods in `default`. The three separate `from` entries are alternatives, so the ingress rule allows TCP port `6379` from the eligible IP range, Pods in namespaces labeled `project=myproject`, or frontend Pods in `default`. The exception applies only to the IP-block entry. To require a frontend Pod in a namespace labeled `project=myproject`, put the namespace and Pod selectors together in one entry.

The egress rule allows new connections from the database Pods to TCP port `5978` in `10.0.0.0/24`. Replies on already allowed connections are implicitly allowed. Other policies can add allowances for the same Pods. This is a reading example. The runnable lab uses an isolated practice namespace.

### Troubleshoot a blocked connection

1. Identify the source Pod and namespace, the destination Pod or Service and namespace, and the protocol and port.
2. Verify the destination is Ready. If using a Service, check its EndpointSlices with `kubectl -n <destination-namespace> get endpointslice -l kubernetes.io/service-name=<service>`.
3. Use `kubectl get pod --show-labels`, `kubectl get namespace --show-labels`, and `kubectl describe networkpolicy` to check the selectors. Check **egress in the source namespace** and **ingress in the destination namespace**. If the source uses a DNS name and egress is restricted, verify that it can also reach the cluster DNS service.
4. Test from the source Pod. A timeout can be consistent with a policy dropping packets, so compare it with a known allowed source or with the Service's backend Pod IP.

If you need to request an allow rule, include the source namespace and Pod labels, the destination namespace and workload, protocol and port, and what you observed. For example, request TCP port 8080 from Pods labeled `app=frontend` in `shop` to Pods labeled `app=cart` in `backend`.

In the [NetworkPolicy lab](../labs/configuration-and-security/network-policy/README.md), two BusyBox clients reach NGINX before a policy is applied. Afterward, only the client with `access=granted` can reach TCP port 80. [Kubernetes Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

## Review

1. What does `kubectl auth whoami` tell you? What does `kubectl auth can-i` tell you?
2. How do you grant a reusable ClusterRole in just one namespace?
3. If a ServiceAccount can create Pods, why might the API server still reject its Pod manifest?
4. Which selector identifies the destination Pod in the lab policy? Which selector identifies the approved clients?
5. If a frontend in one namespace cannot reach a cart service in another, which two traffic directions should you check?
6. Which field in a Role grants access to the `apps` API group? Which object connects the Role to a subject?
7. Which admission mechanism could inject a sidecar? Which could reject an image from an unapproved registry?
8. Does `runAsNonRoot: true` select a user ID? Where do you drop Linux capabilities?
