#kubernetes #deployment #rollingupdate #readiness #rollback

# Limitations of Kubernetes Deployments

A Deployment replaces its Pods with one of two strategies, `Recreate` or `RollingUpdate`, and `RollingUpdate` is the default.
This note covers what the `RollingUpdate` strategy lets us control during an update and what it leaves out: the pace, the check that decides a new Pod is good, the share of traffic the new version gets, and rollback.

The example throughout is a Deployment named `web` with 4 replicas, whose Pods carry the label `app: web`, and a Service, also named `web`, that selects `app: web`.
An update changes the container image in the Pod template from version 1.0 to version 1.1.

## How a rolling update proceeds

*"A Deployment's rollout is triggered if and only if the Deployment's Pod template (that is, `.spec.template`) is changed, for example if the labels or container images of the template are updated."*
Scaling the Deployment does not trigger one.

For the 1.1 template, the Deployment creates a new ReplicaSet, then works in steps to *"gradually scale down the old ReplicaSets and scale up the new one"*.
Three fields limit each step:

| Field | What it does | Default | For `web` |
|---|---|---|---|
| `.spec.strategy.rollingUpdate.maxSurge` | Sets *"the maximum number of Pods that can be created over the desired number of Pods"*; a percentage rounds up. | `25%` | 1, so at most 5 Pods exist. |
| `.spec.strategy.rollingUpdate.maxUnavailable` | Sets *"the maximum number of Pods that can be unavailable during the update process"*; a percentage rounds down. | `25%` | 1, so at least 3 Pods stay available. |
| `.spec.minReadySeconds` | Sets how long a new Pod must stay ready before it counts as available. | `0` | A Pod counts as soon as it is ready. |

For `minReadySeconds`, the docs state *"This defaults to 0 (the Pod will be considered available as soon as it is ready)."*

## The pace of an update

Once new Pods are available, the Deployment scales the old ReplicaSet down further and the new one up, so these three fields are all that set the pace.
`kubectl explain deployment.spec.strategy.rollingUpdate` lists only `maxSurge` and `maxUnavailable`.
The strategy has no field that stops the update at a share of Pods, waits for a set time, or waits for approval.

We can still stop a rollout by hand, with `kubectl rollout pause deployment/web` or by setting `.spec.paused` to `true`: *"Paused resources will not be reconciled by a controller."*
The Deployment docs add: *"You can safely pause a Deployment rollout in the middle of a rollout and resume without triggering the condition for exceeding the deadline."*
`kubectl rollout resume deployment/web` continues it.

The decision to pause comes from a person or another tool.
Nothing in the Deployment pauses a rollout at a given point.

## What counts as success

A new Pod counts toward progress once it is ready, and a container's readiness comes from its readiness probe: *"Readiness probes determine when a container is ready to accept traffic."*
For an HTTP probe, *"Any code greater than or equal to 200 and less than 400 indicates success."*

A probe checks one container in one Pod.
Suppose `web` 1.1 has an HTTP readiness probe on `/healthz` that returns 200, while the application cannot reach its database.
Every 1.1 Pod becomes ready, the update replaces all 1.0 Pods, and every request that needs the database fails.

The Deployment has no check across Pods, such as an error rate or a latency taken from a metrics system.
`readinessGates` in the Pod spec add conditions that our own application or controller sets, and the Pod is ready only when its containers are ready and every listed condition is `True`.

## A failing update stalls

If the 1.1 Pods never become ready, the update stops partway.
Because `maxUnavailable` is 1, at least 3 Pods of `web` stay available, and they run 1.0.

`.spec.progressDeadlineSeconds`, 600 by default, sets how long the Deployment may go without progress before it reports the condition `Progressing` with `status: "False"` and `reason: ProgressDeadlineExceeded`.
That condition is all that happens: *"Kubernetes takes no action on a stalled Deployment other than to report a status condition with `reason: ProgressDeadlineExceeded`."*
The Deployment does not roll back by itself.

## How traffic reaches the new version

The Service `web` selects Pods by the label `app: web`, which the Pods of both ReplicaSets carry, so during an update its endpoints hold ready Pods of both versions.
Readiness decides which Pods those are: *"If the readiness probe returns a failed state, the EndpointSlice controller removes the Pod's IP address from the EndpointSlices of all Services that match the Pod."*

In kube-proxy's `iptables` mode, the rules for a Service *"by default, select a backend Pod at random."*
The share of connections that reach 1.1 therefore follows the share of ready Pods that run 1.1.
With 3 ready 1.0 Pods and 1 ready 1.1 Pod, about a quarter of new connections reach 1.1.

The Deployment has no field for a traffic share.
To send about 10% of connections to 1.1, we would need 1 ready 1.1 Pod for every 9 ready 1.0 Pods, and the update moves past that point as soon as the next Pods are available.

## Rollback

`kubectl rollout history deployment/web` lists the revisions, and `kubectl rollout undo deployment/web` returns to the previous one; `--to-revision=<n>` selects another.
A revision is created only when the Pod template changes, and *"when you roll back to an earlier revision, only the Deployment's Pod template part is rolled back."*

Rolling back changes the Pod template, so it triggers a new rollout with the same `RollingUpdate` strategy.
The return to 1.0 replaces Pods step by step under the same `maxSurge`, `maxUnavailable`, and `minReadySeconds` limits as the update to 1.1.

"Previous" means the revision before the current one, not the last one that worked.
If 1.1 and then 1.2 are both broken, `undo` from 1.2 returns to 1.1, and reaching 1.0 needs `--to-revision`.

Revisions live in the old ReplicaSets, and `.spec.revisionHistoryLimit` sets how many are kept: *"By default, 10 old ReplicaSets will be kept"*.
A revision whose ReplicaSet has been deleted can no longer be rolled back to.

## Summary

| What we may want during an update | What a Deployment offers |
|---|---|
| Stop at a share of Pods, or wait for a set time | No strategy field; only a manual `kubectl rollout pause` |
| Check error rates or latency before continuing | Readiness probes, one container at a time |
| Send a set share of traffic to the new version | A share that follows the count of ready Pods |
| Roll back when the new version fails | `kubectl rollout undo`, run by hand, as another rolling update |

**12 - Installing Argo Rollouts** pairs each of these gaps with the Argo Rollouts feature that addresses it.
