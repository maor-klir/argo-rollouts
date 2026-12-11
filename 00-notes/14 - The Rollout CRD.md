#argorollouts #kubernetes #crd #rollout #canary

# The Rollout CRD

A Rollout takes the place of a Deployment when Argo Rollouts manages the updates.
**12 - Installing Argo Rollouts** covers the controller and its five CRDs; this note covers the Rollout object itself: how it relates to a Deployment, how to convert one, the strategies it supports, and how an invalid Rollout shows up.

The example is the Deployment `simple-color-app`: 5 replicas of the image `lmacademy/simple-color-app:1.0.0`, Pods labelled `app: simple-color-app`, and an `APP_COLOR` environment variable that sets the color of the page it serves.

## A Rollout manages ReplicaSets like a Deployment

*"Similar to the deployment object, the Argo Rollouts controller will manage the creation, scaling, and deletion of ReplicaSets.
These ReplicaSets are defined by the spec.template field inside the Rollout resource, which uses the same pod template as the deployment object."*

*"When the spec.template is changed, that signals to the Argo Rollouts controller that a new ReplicaSet will be introduced."*
Any change to the template starts an update: a new value for `APP_COLOR` as much as a new image tag.

`kubectl explain rollout.spec` lists the fields a Deployment also has, `replicas`, `selector`, `template`, `minReadySeconds`, `paused`, `progressDeadlineSeconds`, and `revisionHistoryLimit`, next to fields only a Rollout has:

| Field | What it does |
|---|---|
| `strategy` | Holds the update strategy, `canary` or `blueGreen`. |
| `workloadRef` | *"holds a reference to a workload that provides Pod template (e.g. Deployment)"*, used instead of `template`. |
| `analysis` | Limits how many successful and unsuccessful AnalysisRuns and Experiments are kept; both default to 5. |
| `progressDeadlineAbort` | Sets *"Whether to abort the update when ProgressDeadlineSeconds is exceeded."*; the default is `false`. |
| `restartAt` | Holds the time after which the controller restarts all Pods; `kubectl argo rollouts restart` sets it. |
| `rollbackWindow` | *"provides a way to fast track deployments to previously deployed versions."* |

## Converting a Deployment

*"When converting a Deployment to a Rollout, it involves changing three fields:"*

1. *"Replacing the apiVersion from apps/v1 to argoproj.io/v1alpha1"*
2. *"Replacing the kind from Deployment to Rollout"*
3. *"Replacing the deployment strategy with a blue-green or canary strategy"*

For `simple-color-app`, `metadata`, `replicas`, `selector`, and `template` stay as they are:

```yaml
apiVersion: argoproj.io/v1alpha1   # was apps/v1
kind: Rollout                      # was Deployment
metadata:
  name: simple-color-app
spec:
  replicas: 5
  selector:
    matchLabels:
      app: simple-color-app
  strategy:                        # new: a Deployment would have rollingUpdate or recreate here
    canary:
      steps:
        - setWeight: 20
        - pause: {}
  template:
    # unchanged from the Deployment
```

The other route keeps the Deployment and points a Rollout at it: *"Reference an existing Deployment from a Rollout using workloadRef field."*
`workloadRef.scaleDown` then decides what happens to the Deployment:

| Value | What it does |
|---|---|
| `never` | *"the Deployment is not scaled down"* |
| `onsuccess` | *"the Deployment is scaled down after the Rollout becomes healthy"* |
| `progressively` | *"as the Rollout is scaled up the Deployment is scaled down."* |

## Two strategies

*"Argo Rollouts only supports Blue-Green and Canary."*
`kubectl explain rollout.spec.strategy` lists only `blueGreen` and `canary`; the Deployment strategies `RollingUpdate` and `Recreate` do not exist on a Rollout.

A canary runs a list of steps. *"The setWeight field dictates the percentage of traffic that should be sent to the canary, and the pause step instructs the rollout to pause."*
`pause: {}` *"Pauses indefinitely until manually resumed"*, while `pause: {duration: 1h}` waits a set time, in the units `s`, `m`, or `h`.

Without traffic management, the weight comes from Pod counts: the Rollout *"makes a best effort attempt to achieve the percentage listed in the last setWeight step between the new and old version."*
With 5 replicas and `setWeight: 20`, that is 1 new Pod and 4 old ones.

A canary without steps behaves like a Deployment: *"If the steps field is omitted, the canary strategy will mimic the rolling update behavior."*
It then uses `maxSurge` and `maxUnavailable`, as **11 - Limitations of Kubernetes Deployments** describes for a Deployment.

A blue-green strategy names Services instead of steps, an `activeService` and an optional `previewService`.

The first deploy skips the strategy: *"As with Deployments, Rollouts does not follow the strategy parameters on the initial deploy."*
Applying `simple-color-app` for the first time created all 5 Pods at once, and the Rollout went straight to its last step.

## An invalid Rollout

The CRD's schema requires no field under `spec`, so the API server accepts a Rollout without a strategy.
Converting `simple-color-app` by changing only `apiVersion` and `kind` gives `rollout.argoproj.io/simple-color-app created`.

The controller then checks the spec and marks the Rollout `Degraded`, with this message in `kubectl argo rollouts get rollout`:

```text
InvalidSpec: The Rollout "simple-color-app" is invalid: spec.strategy.strategy: Required value: Rollout has missing field '.spec.strategy.canary or .spec.strategy.blueGreen'
```

The same text sits in the Rollout's status as the condition `InvalidSpec`, and the controller creates no ReplicaSet and no Pod.
A Rollout that lists both strategies fails the same check with `Multiple Strategies can not be listed`; that message comes from the controller's source at `v1.10.2`, not from a run.

## Verify

```bash
# Only blueGreen and canary under spec.strategy
kubectl explain rollout.spec.strategy

# The Deployment fields and the Rollout-only fields of a Rollout's spec
kubectl explain rollout.spec

# A Rollout without a strategy passes the API server: "created (server dry run)"
sed -e 's#apps/v1#argoproj.io/v1alpha1#' -e 's/kind: Deployment/kind: Rollout/' -e 's/^  name: simple-color-app/  name: no-strategy/' \
  02-first-rollout/manifests/deployment.yaml | kubectl -n default apply --dry-run=server -f -

# The phase the controller sets on a valid Rollout: Healthy
kubectl -n default get rollout simple-color-app -o jsonpath='{.status.phase}'
```
