#argorollouts #kubectl #rollout #canary #promote

# Managing Rollouts with the plugin

The `kubectl argo rollouts` plugin lists Rollouts, shows their state, and moves an update on or back.
This note covers those commands, and follows one canary update with them.

The example is the Rollout `simple-color-app` in the `default` namespace: 5 replicas, the canary steps `setWeight: 20` and `pause: {}`, and an update that changes its `APP_COLOR` environment variable from orange to blue.
**14 - The Rollout CRD** covers how that Rollout is defined.

The plugin takes `-n` after its own name, as in `kubectl argo rollouts -n default list rollouts`.
`kubectl -n default argo rollouts list rollouts` fails with `Error: flags cannot be placed before plugin name: -n`.

## Reading a Rollout

`kubectl argo rollouts list rollouts` *"lists all of the rollouts for a specified namespace (uses current namespace context if namespace not specified)."*
Each row shows the strategy, status, current step, set weight, and the ready, desired, up-to-date, and available replicas.

`kubectl argo rollouts get rollout simple-color-app` *"returns a bunch of metadata on a resource and a tree view of the child resources created by the parent."*
The header holds the status, the strategy with its `Step`, `SetWeight`, and `ActualWeight`, the images, and the replica counts.

In the tree view, `⟳` marks the Rollout, `#` a revision, `⧉` a ReplicaSet, and `□` a Pod, and the labels `canary` and `stable` mark the two ReplicaSets of an update.
This is plain terminal output, separate from the web dashboard in **13 - The Argo Rollouts dashboard**.

The status is the Rollout's phase, one of four values in the controller's source at `v1.10.2`:

| Phase | Seen when |
|---|---|
| `Healthy` | The update has finished and every replica is available. |
| `Progressing` | The controller is still scaling ReplicaSets. |
| `Paused` | The Rollout waits, with the reason in `Message`, such as `CanaryPauseStep`. |
| `Degraded` | Something is wrong, such as an `InvalidSpec`. |

| Command or flag | What it does |
|---|---|
| `get rollout --watch` | *"Watch live updates to the rollout"*; on each change it clears the terminal and prints the header and tree view again. |
| `get rollout --no-color` | *"Do not colorize output"* |
| `status` | *"Watch rollout until it finishes or the timeout is exceeded. Returns success if the rollout is healthy upon completion and an error otherwise."* |

The redraw comes from the plugin's source at `v1.10.2`, which writes the escape sequence `\033[H\033[2J` before each update.
The view updates in place, though depending on the terminal, earlier copies can remain in the scrollback.

Every Pod carries the label `rollouts-pod-template-hash`, holding the hash in its ReplicaSet's name.
`kubectl -n default get pods -l rollouts-pod-template-hash=<hash>` lists the Pods of one revision, such as the canary's.

## Reaching a Service with `kubectl proxy`

`kubectl proxy` *"Creates a proxy server or application-level gateway between localhost and the Kubernetes API server."*
It listens on `127.0.0.1:8001` by default (`--address` and `--port`), takes plain HTTP from local clients, and forwards each request to the API server over HTTPS; it *"adds authentication headers"* from our kubeconfig.

Behind it, the API server's own proxy *"connects a user outside of the cluster to cluster IPs which otherwise might not be reachable"*, and it *"does load balancing when used to reach a Service"*.
A Service's path has the form `/api/v1/namespaces/<namespace>/services/<service>[:<port name>]/proxy/`, so `simple-color-app` answers at:

```text
http://localhost:8001/api/v1/namespaces/default/services/simple-color-app/proxy/
```

`kubectl port-forward` does not fit an update: *"If there are multiple pods matching the criteria, a pod will be selected automatically. The forwarding session ends when the selected pod terminates, and a rerun of the command is needed to resume forwarding."*
Through `kubectl proxy`, each request can reach any ready Pod of the Service, and the requests keep working while Pods are replaced.

## One canary update

Applying the blue template stopped the update at the pause step:

```text
Status:          ॥ Paused
Message:         CanaryPauseStep
Strategy:        Canary
  Step:          1/2
  SetWeight:     20
  ActualWeight:  20
```

Revision 2, the `canary` ReplicaSet, ran 1 Pod, and revision 1, the `stable` one, kept 4; the controller removed one old Pod to hold the total at 5.

We sent test requests to the Service through `kubectl proxy`.
Of 100 responses during the pause, 22 came from the blue Pod and 78 from the orange ones, close to the 1-in-5 Pod ratio.

`kubectl argo rollouts -n default promote simple-color-app` printed `rollout 'simple-color-app' promoted`, and `status` followed it through three `Progressing` messages to `Healthy`:

```text
Progressing - more replicas need to be updated
Progressing - updated replicas are still becoming available
Progressing - old replicas are pending termination
Healthy
```

Revision 2 became `stable` with 5 Pods, and revision 1 became `ScaledDown`: its ReplicaSet stays, with 0 replicas, as a revision to return to.
`revisionHistoryLimit` sets how many such ReplicaSets are kept; the spec reference states *"Defaults to 10"*.
During the switch, 5 more responses came back orange from Pods still terminating, then only blue, with no failed request in 197.

## Moving an update on or back

| Command | What it does |
|---|---|
| `promote` | *"Promotes a rollout paused at a canary step, or a paused blue-green pre-promotion."*; the steps after the pause then run until the next pause or the end |
| `promote --full` | *"Perform a full promotion, skipping analysis, pauses, and steps"* |
| `abort` | *"stops progressing the current rollout and reverts all steps. The previous ReplicaSet will be active."* |
| `retry rollout` | *"Retry an aborted rollout"* |
| `restart` | *"Restart the pods of a rollout"*, by setting the Rollout's `restartAt` |

A plain `promote` clears the pause and sets `spec.paused` to `false`, according to the plugin's source at `v1.10.2`; it does not stop the Rollout again after one step.
The canary docs describe the same from the controller's side: at a pause step, *"the rollout will wait indefinitely until that Pause condition is removed."*

The web dashboard offers the same five actions as buttons, labelled `PROMOTE`, `PROMOTE-FULL`, `ABORT`, `RETRY`, and `RESTART` in the page that the `v1.10.2` dashboard serves.

After an `abort`, the help text adds, *"Note the 'spec.template' still represents the new rollout version. If the Rollout leaves the aborted state, it will try to go to the new version."*
Returning to the old version for good means *"Updating the 'spec.template' back to the previous version"*.

## One abort

With blue stable, applying the orange template again paused the update at 1 orange canary Pod and 4 blue ones.
The canary reused the orange ReplicaSet `76b8988848` from the first deploy, now as revision 3: a template that matches an old ReplicaSet scales that ReplicaSet up again under a new revision number.

`kubectl argo rollouts -n default abort simple-color-app` printed `rollout 'simple-color-app' aborted`.
Within 2 seconds the canary ReplicaSet was at 0 and the stable one back at 5, and the header read:

```text
Status:          ✖ Degraded
Message:         RolloutAborted: Rollout aborted update to revision 3
Strategy:        Canary
  Step:          0/2
  SetWeight:     0
  ActualWeight:  0
```

Every test response after the abort came back blue, with no failed request in 271.

How fast an abort scales the new version down depends on the strategy.
For a basic canary, one without traffic management, the docs give a *"rolling update back to stable"*, which with a single canary Pod took one step.
A canary with traffic routing instead keeps the new ReplicaSet for `abortScaleDownDelaySeconds`, and by default it *"scales down after 30 seconds"*.

The Rollout stays `Degraded` while `spec.template` holds the aborted version.
Applying the blue template again ended the abort: the Rollout went straight to `Healthy` at `Step: 2/2`, and the blue ReplicaSet `6d8f6d74bb` became revision 4.

## Verify

```bash
# The Rollout's row: Canary, Healthy, step 2/2, weight 100, 5/5 ready
kubectl argo rollouts -n default list rollouts

# The header and the tree view: the stable revision with 5 Pods, the previous one ScaledDown
kubectl argo rollouts -n default get rollout simple-color-app

# Both ReplicaSets: the current one at 5, the old one kept at 0
kubectl -n default get rs -l app=simple-color-app

# The Pods of one revision, selected by the hash in its ReplicaSet's name
kubectl -n default get pods -l rollouts-pod-template-hash=<hash>

# Exits with success once the Rollout is Healthy
kubectl argo rollouts -n default status simple-color-app --timeout 60s
```
