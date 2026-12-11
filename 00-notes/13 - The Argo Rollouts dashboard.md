#argorollouts #dashboard #kubectl #helm #portforward

# The Argo Rollouts dashboard

The Argo Rollouts dashboard is a web UI for Rollouts.
The docs introduce it as part of the kubectl plugin: *"The Argo Rollouts Kubectl plugin can serve a local UI Dashboard to visualize your Rollouts."*
The `argo-rollouts` Helm chart can also run the same server in the cluster; this note covers both, and how we reach each from our machine.

## The local dashboard

The docs: *"To start it, run kubectl argo rollouts dashboard in the namespace that contains your Rollouts. Then visit localhost:3100 to view the user interface."*

```bash
kubectl argo rollouts dashboard
```

The command logs `Argo Rollouts Dashboard is now available at http://127.0.0.1:3100/rollouts`, and `http://localhost:3100/` redirects to `/rollouts/`.
It runs on our machine as the plugin process and talks to the API server through our kubeconfig context, so it sees what our own user may see.
It opens on the context's namespace, and the plugin's global `-n` flag selects another.

| Flag | What it does | Default |
|---|---|---|
| `--address` | *"address to listen on: use 0.0.0.0 when fronting the dashboard with a Kubernetes Service"* | `127.0.0.1` |
| `--port` | *"port to listen on"* | `3100` |
| `--root-path` | *"changes the root path of the dashboard"* | `rollouts` |

The `127.0.0.1` default arrived in `v1.8.5`, `v1.9.2`, and `v1.10.1`: *"The dashboard server binds to 127.0.0.1 by default instead of 0.0.0.0."*
Before that, the dashboard listened on every interface of our machine; the docs add *"Pass --address 0.0.0.0 to the dashboard command to expose the local dashboard in all interfaces to bring back the previous behavior."*

The `v1.10.0` plugin that the Homebrew tap installed on 2026-12-10 predates the change, which is one reason **12 - Installing Argo Rollouts** uses the `v1.10.2` download.

## The dashboard in the cluster

The chart leaves the dashboard off by default:

| Value | What it does | Default |
|---|---|---|
| `dashboard.enabled` | *"Deploy dashboard server"* | `false` |
| `dashboard.readonly` | *"Set cluster role to readonly"* | `false` |
| `dashboard.service.type` | *"Sets the type of the Service"* | `ClusterIP` |
| `dashboard.service.port` | *"Service port"* | `3100` |
| `dashboard.address` | *"Address the dashboard listens on."* | `0.0.0.0` |

We turn it on with a values file and the same `helm upgrade` command that installed the release; `--set dashboard.enabled=true` does the same.

```yaml
# values.yaml
dashboard:
  enabled: true
```

```bash
helm -n argo-rollouts upgrade argo-rollouts argo/argo-rollouts --version 2.43.12 --install --values values.yaml
```

The upgrade adds a Deployment, a Service, a ServiceAccount, a ClusterRole, and a ClusterRoleBinding, all named `argo-rollouts-dashboard`.
The Service is of type `ClusterIP`, on port `3100`.

The dashboard Pod runs the plugin's image, `quay.io/argoproj/kubectl-argo-rollouts:v1.10.2`, with the arguments `dashboard --loglevel=info --kloglevel=0 --address=0.0.0.0`.
It is the same `dashboard` command as the local one.
The chart passes `--address=0.0.0.0` because, as its README puts it, since `v1.10.1` the dashboard *"binds to `127.0.0.1` unless told otherwise, which the Service cannot reach."*

### Permissions

The dashboard in the cluster acts as the ServiceAccount `argo-rollouts-dashboard`, not as the person using it.
Its ClusterRole allows `get`, `list`, `watch`, `update`, and `patch` on Rollouts in every namespace, so it can change Rollouts as well as show them; `dashboard.readonly: true` makes the ClusterRole read-only.

The dashboard's API answered our requests with no login.
The chart README warns: *"Dashboard was never intended to be exposed as an administrative console -- it started out as a local view available via CLI. It should be protected by something (e.g. network access or even better an oauth proxy)."*

## Reaching it with port-forward

```bash
kubectl -n argo-rollouts port-forward service/argo-rollouts-dashboard 31000:3100
```

We then open `http://localhost:31000`, and stop the forward with `Ctrl+C`.
The chart README gives the command without `-n argo-rollouts`, so as written it finds the Service only when the context's namespace is `argo-rollouts`.

`kubectl port-forward` listens on `localhost` by default, and *"When localhost is supplied, kubectl will try to bind on both 127.0.0.1 and ::1"*.
That matches its output, `Forwarding from 127.0.0.1:31000 -> 3100` and `Forwarding from [::1]:31000 -> 3100`, so the forward is not reachable from other machines.

A `ClusterIP` Service has no address outside the cluster.
On our k3d cluster on the home server, NodePort and LoadBalancer addresses are not reachable from the laptop either, and the chart's warning argues against exposing the dashboard anyway.

The dashboard in the cluster opens on the `argo-rollouts` namespace.
Local port 31000 leaves 3100 free for the local dashboard, so both can run at the same time.

## Comparison

| | Local dashboard | Dashboard in the cluster |
|---|---|---|
| Started by | `kubectl argo rollouts dashboard` | `dashboard.enabled: true` in the chart |
| Runs as | the plugin process on our machine | the `argo-rollouts-dashboard` Pod |
| Acts with the permissions of | our kubeconfig user | the ServiceAccount `argo-rollouts-dashboard` |
| Listens on | `127.0.0.1:3100` | `0.0.0.0:3100` in the Pod, behind a `ClusterIP` Service |
| We open it at | `http://localhost:3100` | `http://localhost:31000`, through `kubectl port-forward` |
| Opens on namespace | the context's namespace | `argo-rollouts` |

## Verify

```bash
# Deployment 1/1, ClusterIP Service on 3100/TCP, and the ServiceAccount the dashboard acts as
kubectl -n argo-rollouts get deploy,svc,sa argo-rollouts-dashboard

# The plugin's "dashboard" command, ending in --address=0.0.0.0 so the Service can reach it
kubectl -n argo-rollouts get deploy argo-rollouts-dashboard -o jsonpath='{.spec.template.spec.containers[0].args}'

# update and patch on Rollouts in every namespace; dashboard.readonly: true drops them
kubectl get clusterrole argo-rollouts-dashboard -o jsonpath='{.rules[0].resources} {.rules[0].verbs}'

# The dashboard in the cluster at http://localhost:31000; stop with Ctrl+C
kubectl -n argo-rollouts port-forward service/argo-rollouts-dashboard 31000:3100

# The local dashboard at http://localhost:3100, with our kubeconfig permissions
kubectl argo rollouts dashboard
```
