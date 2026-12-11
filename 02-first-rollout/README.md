# The first Rollout

## Lab goal

Convert a standard Kubernetes Deployment into an Argo Rollout with a canary strategy, and run an update that pauses until we promote it.

## Overview and concepts

A canary update moves part of the Pods to the new version first. Our Rollout has two steps, `setWeight: 20` and then `pause: {}`.
With no traffic management in place, Argo Rollouts reaches the weight by scaling the ReplicaSets, so with 5 replicas the update stops at 1 new Pod and 4 old ones.

A `pause` step without a `duration` waits until we promote the Rollout with `kubectl argo rollouts promote`, and the update then runs to 100%.
We follow it in the tree view of `kubectl argo rollouts get rollout --watch` or in the web dashboard, while `test-requests.sh` shows which version answers each request.

We send the test requests through the Kubernetes API server proxy, `kubectl proxy`, which load-balances across the Service's Pods.
`kubectl port-forward` does not fit here: it forwards to a single Pod and stops when that Pod is replaced.

## Lab tasks

### Part 1: Deploy the first version

1.  Create `rollout.yaml` from `manifests/deployment.yaml` by changing only the `apiVersion` and `kind`. Apply it in a temporary namespace and check it with `kubectl argo rollouts get rollout simple-color-app`: the API server accepts it, but the Rollout is `Degraded` with an `InvalidSpec` message, since it has no strategy. Delete the namespace afterwards.
2.  Complete `rollout.yaml`:
    - **Env var:** `APP_COLOR=orange`
    - **Strategy:** `canary`
    - **Steps:** `setWeight: 20`, then `pause: {}`
3.  Apply `rollout.yaml` and `manifests/service.yaml` in the `default` namespace to deploy version 1. The Service selects the Pods by the label `app: simple-color-app`.
4.  Verify that the Rollout is `Healthy` with `kubectl argo rollouts list rollouts`, and that the Service lists the 5 Pods as endpoints with `kubectl -n default describe service simple-color-app`.
5.  Start `kubectl proxy`, and send test requests to the Service through it with `test-requests.sh`.

### Part 2: Execute the rollout

1.  Keep `test-requests.sh` running with a count of `-1` in a second terminal, so the responses show both colors while the update runs.
2.  Change the `APP_COLOR` env var in `rollout.yaml` to `blue`, and apply the change.
3.  Watch the update stop at the 20% step (1 new Pod, 4 old Pods) with `kubectl argo rollouts get rollout simple-color-app --watch`, or in the web dashboard.
4.  Promote the Rollout with `kubectl argo rollouts promote simple-color-app` or the web dashboard's `PROMOTE` button, and watch it proceed to 100%. `promote` ends the current pause, and the steps after it run until the next pause or the end; `promote --full` skips all remaining steps.

## Step-by-step guide

Run the commands from this folder.

> **Plugin flags:** the plugin takes `-n` after its name, as in `kubectl argo rollouts -n default get rollout`; `kubectl -n default argo rollouts` fails with `flags cannot be placed before plugin name`.

### Part 1: Deploy the first version

1. **Try a Rollout without a strategy:**

   Apply the Deployment with only `apiVersion` and `kind` changed, in a temporary namespace. The API server accepts it, but the Rollout is `Degraded` with an `InvalidSpec` message:

   ```bash
   kubectl create namespace rollout-demo
   sed -e 's#apps/v1#argoproj.io/v1alpha1#' -e 's/kind: Deployment/kind: Rollout/' manifests/deployment.yaml | kubectl -n rollout-demo apply -f -
   kubectl argo rollouts -n rollout-demo get rollout simple-color-app
   kubectl delete namespace rollout-demo
   ```

2. **Deploy version 1:**

   `rollout.yaml` is the complete Rollout, with `APP_COLOR=orange` and the canary steps:

   ```bash
   kubectl -n default apply -f rollout.yaml -f manifests/service.yaml
   ```

3. **Check the Rollout and the Service:**

   The first deploy skips the canary steps, so the Rollout is `Healthy` with 5 Pods, and the Service lists them as endpoints:

   ```bash
   kubectl argo rollouts -n default list rollouts
   kubectl -n default describe service simple-color-app
   ```

4. **Send test requests:**

   Start `kubectl proxy` in a second terminal, then send requests to the Service through the API server proxy, which spreads them across the Pods:

   ```bash
   kubectl proxy
   ./test-requests.sh http://localhost:8001/api/v1/namespaces/default/services/simple-color-app/proxy/ 20
   ```

   > **k3d-argocd cluster:** the NodePort isn't reachable from the laptop, and `kubectl port-forward` sends every request to a single Pod.

### Part 2: Execute the rollout

1. **Keep test requests running:**

   In a third terminal, send requests until `Ctrl+C`:

   ```bash
   ./test-requests.sh http://localhost:8001/api/v1/namespaces/default/services/simple-color-app/proxy/ -1 0.2
   ```

2. **Update to blue:**

   Apply `rollout.yaml` with `APP_COLOR` changed to `blue`; the `sed` leaves the file itself unchanged:

   ```bash
   sed "s/'orange'/'blue'/" rollout.yaml | kubectl -n default apply -f -
   ```

3. **Watch the pause:**

   The update stops at 1 blue Pod and 4 orange ones, `Paused` at the `pause: {}` step, and about one test response in five comes back blue:

   ```bash
   kubectl argo rollouts -n default get rollout simple-color-app --watch
   ```

   Each Pod carries its ReplicaSet's hash in the label `rollouts-pod-template-hash`, so the hash in the canary ReplicaSet's name selects the canary Pods:

   ```bash
   kubectl -n default get pods -l rollouts-pod-template-hash=<hash>
   ```

4. **Promote:**

   The remaining Pods move to blue, and the revision 1 ReplicaSet scales down to 0:

   ```bash
   kubectl argo rollouts -n default promote simple-color-app
   ```

## Helpful resources

- [Argo Rollouts: Canary](https://argo-rollouts.readthedocs.io/en/stable/features/canary/)
- [Argo Rollouts: Migrating to Rollouts](https://argo-rollouts.readthedocs.io/en/stable/migrating/)
- [Argo Rollouts: kubectl plugin](https://argo-rollouts.readthedocs.io/en/stable/features/kubectl-plugin/)
- [Kubernetes: Proxies in Kubernetes](https://kubernetes.io/docs/concepts/cluster-administration/proxies/)
- [kubectl: `kubectl proxy`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_proxy/)

## Reflection questions

1.  What happens to the old ReplicaSet when the rollout is paused at 20%?
2.  Why is the `pause: {}` step useful in a production environment without automated analysis?
3.  If we found a bug during the pause, how would we abort the rollout?
