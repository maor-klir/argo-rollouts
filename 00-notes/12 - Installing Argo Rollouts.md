#argorollouts #kubernetes #helm #crd #kubectl

# Installing Argo Rollouts

The Argo Rollouts docs describe it as *"a Kubernetes controller and set of CRDs which provide advanced deployment capabilities such as blue-green, canary, canary analysis, experimentation, and progressive delivery features to Kubernetes."*
This note covers what it adds over a Deployment, what the controller and its CRDs are, how we install them with the `argo-rollouts` Helm chart, and the `kubectl argo rollouts` plugin.

## What it adds over a Deployment

**11 - Limitations of Kubernetes Deployments** covers what the `RollingUpdate` strategy of a Deployment leaves out.
The Argo Rollouts docs list five such limitations, and separately the controller's features; paired up, they read:

| Limitation of `RollingUpdate` | Argo Rollouts feature |
|---|---|
| *"Few controls over the speed of the rollout"* | *"Canary update strategy"* and *"Manual judgement"* |
| *"Inability to control traffic flow to the new version"* | *"Fine-grained, weighted traffic shifting"* |
| *"Readiness probes are unsuitable for deeper, stress, or one-time checks"* | *"Customizable metric queries and analysis of business KPIs"* |
| *"No ability to query external metrics to verify an update"* | *"Metric provider integration"*, with Prometheus, Datadog, Kubernetes Jobs, and others |
| *"Can halt the progression, but unable to automatically abort and rollback the update"* | *"Automated rollbacks and promotions"* |

## The controller and the Rollout object

The controller *"monitors the cluster for events and reacts whenever a resource of type Rollout is changed"*, and *"Argo Rollouts will not tamper with or respond to any changes that happen on normal Deployment Resources."*
Existing Deployments keep running as they are; to manage one with Argo Rollouts, *"you need to migrate your Deployments to Rollouts"*.

A Rollout is *"mostly compatible with the native Kubernetes Deployment resource but with extra fields that control the stages, thresholds and methods of advanced deployment methods such as canaries and blue/green deployments."*
Like a Deployment, it manages ReplicaSets built from its `spec.template`.

The chart installs five CRDs in the `argoproj.io` API group:

| Kind | Short name | Scope | What it does |
|---|---|---|---|
| Rollout | `ro` | Namespace | Replaces a Deployment and runs its update strategy. |
| AnalysisTemplate | `at` | Namespace | Holds *"instructions on what metrics to query"*. |
| ClusterAnalysisTemplate | `cat` | Cluster | An AnalysisTemplate *"shared by multiple rollouts"* across namespaces. |
| AnalysisRun | `ar` | Namespace | Holds the result of an analysis, attached to one Rollout. |
| Experiment | `exp` | Namespace | Allows *"ephemeral runs of one or more ReplicaSets"*, and can launch AnalysisRuns next to them. |

Argo CD's Application, ApplicationSet, and AppProject CRDs use the same API group under other names, so both sets coexist.
Argo Rollouts does not need Argo CD: it *"does NOT require that you also have installed Argo CD on the same cluster."*

The chart runs two controller Pods, from its `controller.replicas` default of `2`.
The FAQ explains: *"A k8s cluster can run multiple replicas of Argo-rollouts controllers to achieve HA. To enable this feature, run the controller with --leader-elect flag and increase the number of replicas in the controller's deployment manifest."*

The chart passes `--leader-elect`, and the Pod that holds the Lease `argo-rollouts-controller-lock` in the `argo-rollouts` namespace is the one that acts.

## Installing with Helm

The installation docs apply one manifest from the latest release:

```bash
kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml
```

`latest` installs whatever release is newest that day; each release also publishes its own file, such as `releases/download/v1.10.2/install.yaml`.

We use the `argo-rollouts` chart from the Argo Helm repository, `https://argoproj.github.io/argo-helm`, added as `argo`.
Its README states *"This is a **community maintained** chart."* and *"The default installation is intended to be similar to the provided Argo Rollouts releases."*
Settings such as the dashboard become chart values, applied with `helm upgrade`.

### Choosing the chart version

Each chart version installs one Argo Rollouts version, shown as `APP VERSION` by `helm search repo argo/argo-rollouts --versions`.
For Kubernetes support, the installation docs say *"Check e2e testing file to see what the Kubernetes version is being fully tested."*

That file, `.github/workflows/testing.yaml`, tests Kubernetes 1.32 to 1.35 at the `v1.10.2` tag, and 1.28 to 1.31 at `v1.8.3`.
Our cluster runs Kubernetes 1.35, so we pin chart `2.43.12`, which installs `v1.10.2`, rather than chart `2.40.5`, which installs `v1.8.3`.
argo-helm's support policy points the same way: *"Our official support is limited to **the latest version of the upstream projects** only."*

### The install command

```bash
helm -n argo-rollouts upgrade argo-rollouts argo/argo-rollouts --version 2.43.12 --install --create-namespace
```

| Flag | What it does |
|---|---|
| `--version 2.43.12` | Pins the chart version; *"If this is not specified, the latest version is used"*. |
| `--install` | *"if a release by this name doesn't already exist, run an install"* |
| `--create-namespace` | *"if --install is set, create the release namespace if not present"* |

Running the same command again with `--values` applies new values to the release.

## What the chart creates

With default values, chart `2.43.12` creates these objects:

| Object | Scope | What it does |
|---|---|---|
| Deployment `argo-rollouts` | Namespace | Runs the two controller Pods. |
| ServiceAccount `argo-rollouts` | Namespace | The identity the controller uses with the API server. |
| ConfigMap `argo-rollouts-config` | Namespace | Controller settings; empty by default, filled from values such as `controller.trafficRouterPlugins`. |
| ConfigMap `argo-rollouts-notification-configmap` | Namespace | Notification services, templates, and triggers; empty by default. |
| ClusterRole and ClusterRoleBinding `argo-rollouts` | Cluster | Give the ServiceAccount access in every namespace. |
| ClusterRoles `argo-rollouts-aggregate-to-admin`, `-edit`, and `-view` | Cluster | Add the Argo Rollouts resources to the built-in `admin`, `edit`, and `view` ClusterRoles. |
| The five CRDs | Cluster | Define the Argo Rollouts kinds. |

The cluster-wide ClusterRole comes from `clusterInstall: true`; the chart README describes the other setting as *"`false` runs controller in namespaced mode (does not require cluster RBAC)"*.

The three aggregate ClusterRoles carry labels such as `rbac.authorization.k8s.io/aggregate-to-edit: "true"`.
The Kubernetes RBAC docs describe the mechanism: *"To add rules to the `admin`, `edit`, or `view` roles, create a ClusterRole with one or more of the following labels"*.
A user bound to `edit` in a namespace can therefore manage Rollouts there without any extra Role.

`installCRDs` and `keepCRDs` both default to `true`; the chart README describes them as *"Install and upgrade CRDs"* and *"Keep CRD's on helm uninstall"*.

`keepCRDs` adds the annotation `helm.sh/resource-policy: keep` to each CRD, which *"instructs Helm to skip deleting this resource when a helm operation (such as helm uninstall, helm upgrade or helm rollback) would result in its deletion."*
So `helm uninstall` leaves the CRDs, and every Rollout object with them, in the cluster.

## The kubectl plugin

The plugin *"offers the ability to visualize the Argo Rollouts resources and run routine operations like promote or retry on those resources from the command."*
Its `get` command returns *"a tree view of the child resources created by the parent"*, such as a Rollout's ReplicaSets and Pods.

kubectl finds plugins by file name: *"A plugin is a standalone executable file, whose name begins with `kubectl-`."*
Each further dash in the name separates a subcommand, so the file `kubectl-argo-rollouts` on our `PATH` runs as `kubectl argo rollouts`.

The installation docs offer Homebrew, mise, and a manual download.
On 2026-12-10 the Homebrew tap's formula installed `v1.10.0`, so we use the manual download, pinned to the controller's version:

```bash
curl -LO https://github.com/argoproj/argo-rollouts/releases/download/v1.10.2/kubectl-argo-rollouts-linux-amd64
chmod +x ./kubectl-argo-rollouts-linux-amd64
sudo mv ./kubectl-argo-rollouts-linux-amd64 /usr/local/bin/kubectl-argo-rollouts
```

`kubectl argo rollouts version` prints the plugin's own version, `v1.10.2+be8a622` here, not the controller's.

## Verify

```bash
# Chart argo-rollouts-2.43.12, app version v1.10.2
helm -n argo-rollouts list

# Two controller Pods Running; the label leaves out the dashboard Pod
kubectl -n argo-rollouts get pods -l app.kubernetes.io/component=rollouts-controller

# The controller Pod that holds the leader Lease, as <pod name>_<id>
kubectl -n argo-rollouts get lease argo-rollouts-controller-lock -o jsonpath='{.spec.holderIdentity}'

# The five Argo Rollouts kinds and their short names, next to Argo CD's three
kubectl api-resources --api-group=argoproj.io

# "keep": helm uninstall leaves the CRDs, and every Rollout, in place
kubectl get crd rollouts.argoproj.io -o jsonpath='{.metadata.annotations.helm\.sh/resource-policy}'

# Argo Rollouts resources in the built-in edit role: one list from aggregate-to-edit, one from view
kubectl get clusterrole edit -o jsonpath='{.rules[?(@.apiGroups[0]=="argoproj.io")].resources}'

# The plugin's own version, v1.10.2+be8a622, not the controller's
kubectl argo rollouts version
```
