# Installing Argo Rollouts

## Lab goal

Install the Argo Rollouts controller and its dashboard into our Kubernetes cluster with Helm, and install the `kubectl-argo-rollouts` plugin on our local machine.

## Overview and concepts

Argo Rollouts is a Kubernetes controller and a set of CRDs, among them Rollout, that add blue-green and canary updates to Kubernetes.
It does not depend on Argo CD, so it installs next to the Argo CD already running in our cluster.

We install it with the community-maintained `argo-rollouts` Helm chart from `argoproj/argo-helm`, pinned to chart version `2.43.12`.
That chart installs Argo Rollouts `v1.10.2`, which is tested on Kubernetes 1.32 to 1.35, the range our cluster's 1.35 falls in.

The `kubectl argo rollouts` plugin adds commands to inspect and operate Rollouts, and can serve the Argo Rollouts dashboard from our machine.
The chart can also run the dashboard in the cluster, which we reach with `kubectl port-forward`.

## Lab tasks

### Part 1: Install Argo Rollouts

1.  Ensure the Argo Helm repository, `https://argoproj.github.io/argo-helm`, is added to our local Helm client as `argo`, and refresh it.
2.  Create a dedicated `argo-rollouts` namespace.
3.  Install the `argo-rollouts` Helm chart into the new namespace.
    - Use the chart name `argo/argo-rollouts`.
    - Set the release name to `argo-rollouts`.
    - Set the chart version to `2.43.12`.
4.  Verify that both controller Pods are running in the `argo-rollouts` namespace (the chart sets `controller.replicas: 2`), and that the five Argo Rollouts CRDs exist.

### Part 2: Install the kubectl plugin

1.  Install release `v1.10.2` of the `kubectl-argo-rollouts` plugin, the same version as the controller, on our local machine with the manual method in the installation docs.
2.  Verify that the plugin is installed correctly by running `kubectl argo rollouts version`.

### Part 3: Enable the dashboard

1.  Upgrade the `argo-rollouts` release with `values.yaml` from this folder, keeping chart version `2.43.12`. Passing `--set dashboard.enabled=true` instead of the file has the same effect.
2.  Verify that the `argo-rollouts-dashboard` Pod is running.
3.  Forward local port `31000` to port `3100` of the `argo-rollouts-dashboard` Service with `kubectl port-forward`, and open `http://localhost:31000`.
4.  Start the plugin's local dashboard with `kubectl argo rollouts dashboard`, and open `http://localhost:3100`.

## Step-by-step guide

Run the commands from this folder.

### Part 1: Install Argo Rollouts

1. **Select the cluster:**

   Make `k3d-argocd` the current context and check that the API server answers:

   ```bash
   kubectl config use-context k3d-argocd
   kubectl version
   ```

   > **k3d-argocd cluster:** `kubectl` 1.37 is two minor versions ahead of the 1.35 API server, so `kubectl version` prints a version skew warning.

2. **Add the Argo Helm repository:**

   Add it if it isn't there yet, and refresh it:

   ```bash
   helm repo add argo https://argoproj.github.io/argo-helm
   helm repo update
   ```

3. **Install the chart:**

   `--install` installs the release if it doesn't exist yet, and `--create-namespace` creates the `argo-rollouts` namespace:

   ```bash
   helm -n argo-rollouts upgrade argo-rollouts argo/argo-rollouts --version 2.43.12 --install --create-namespace
   ```

4. **Check the Pods and CRDs:**

   Two controller Pods should be `Running`, and the filter shows the five Argo Rollouts CRDs without Argo CD's own `argoproj.io` CRDs:

   ```bash
   kubectl -n argo-rollouts get pods
   kubectl get crd | grep -E '^(rollouts|analysisruns|analysistemplates|clusteranalysistemplates|experiments)\.argoproj\.io'
   ```

### Part 2: Install the kubectl plugin

1. **Download the plugin:**

   These are the manual steps from the installation docs, pinned to `v1.10.2`.
   `kubectl` runs an executable named `kubectl-argo-rollouts` on our `PATH` as `kubectl argo rollouts`:

   ```bash
   curl -LO https://github.com/argoproj/argo-rollouts/releases/download/v1.10.2/kubectl-argo-rollouts-linux-amd64
   chmod +x ./kubectl-argo-rollouts-linux-amd64
   sudo mv ./kubectl-argo-rollouts-linux-amd64 /usr/local/bin/kubectl-argo-rollouts
   ```

2. **Check the plugin:**

   ```bash
   kubectl argo rollouts version
   ```

### Part 3: Enable the dashboard

1. **Enable the dashboard:**

   Run the install command again with `values.yaml`, which sets `dashboard.enabled: true`; a third Pod, `argo-rollouts-dashboard`, starts:

   ```bash
   helm -n argo-rollouts upgrade argo-rollouts argo/argo-rollouts --version 2.43.12 --install --values values.yaml
   kubectl -n argo-rollouts get pods
   ```

2. **Open the dashboard in the cluster:**

   Forward local port `31000` to the dashboard's `ClusterIP` Service, open `http://localhost:31000`, and stop the forward with `Ctrl+C`:

   ```bash
   kubectl -n argo-rollouts port-forward service/argo-rollouts-dashboard 31000:3100
   ```

3. **Open the local dashboard:**

   The plugin serves the same dashboard from our machine on `127.0.0.1:3100`; open `http://localhost:3100`:

   ```bash
   kubectl argo rollouts dashboard
   ```

## Helpful resources

- [Argo Rollouts: Installation](https://argo-rollouts.readthedocs.io/en/stable/installation/)
- [Argo Rollouts: Installing the kubectl plugin](https://argo-rollouts.readthedocs.io/en/stable/installation/#kubectl-plugin-installation)
- [Argo Rollouts: UI dashboard](https://argo-rollouts.readthedocs.io/en/stable/dashboard/)
- [Argo Rollouts: FAQ](https://argo-rollouts.readthedocs.io/en/stable/FAQ/)
- [Argo Helm: `argo-rollouts` chart](https://github.com/argoproj/argo-helm/tree/main/charts/argo-rollouts)
- [Helm: `helm install`](https://helm.sh/docs/helm/helm_install/)
- [Helm: `helm upgrade`](https://helm.sh/docs/helm/helm_upgrade/)
- [kubectl: `kubectl port-forward`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/)

## Reflection questions

1.  Why does Argo Rollouts need its own Custom Resource Definition (Rollout) instead of just using the standard Kubernetes Deployment resource?
2.  What specific capabilities does the `kubectl-argo-rollouts` plugin provide that standard `kubectl` does not?
3.  Which resources does the chart put in the `argo-rollouts` namespace, and which are cluster-scoped?
