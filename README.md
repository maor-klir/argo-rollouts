# Argo Rollouts

<p align="center">
  <img alt="The Argo Rollouts mascot" src=".github/assets/argo-rollouts.svg" width="350">
</p>

Labs and notes from the Argo Rollouts section of Lauro Müller's course [Argo CD and Argo Rollouts for GitOps: The Definitive Guide](https://www.udemy.com/course/argo-cd-rollouts-gitops) on Udemy.
Work in progress.

The labs come from the course repository, [lm-academy/argo-rollouts-course](https://github.com/lm-academy/argo-rollouts-course).
This copy numbers them in lecture order and adapts them to the cluster below, and adds a note on each topic as its labs are done.

**Further course materials:**

- [Aboard the Argo: labs and notes from the course's Argo CD section](https://github.com/maor-klir/aboard-the-argo)

## Setup the labs assume

The labs run on the same [k3d](https://k3d.io) cluster as the Argo CD labs, on an always-on home server driven from a laptop over the LAN.
Its setup, TLS SANs, and kubeconfig handling are in notes 01–03 of [Aboard the Argo](https://github.com/maor-klir/aboard-the-argo/tree/main/00-notes).

The labs pin these versions:

| Component | Version | Lab |
|---|---|---|
| Argo Rollouts | Helm chart `argo-rollouts` 2.43.12 | 01, 05 |
| `kubectl argo rollouts` plugin | v1.10.2 | 01 |
| Gateway API CRDs | v1.4.0, standard channel | 05 |
| Traefik | Helm chart `traefik` 37.4.0 | 05 |
| Argo Rollouts Gateway API plugin | v0.8.0 | 05 |
| Prometheus | Helm chart `prometheus` 27.49.0 | 08 |

- The `kubectl argo rollouts` plugin, for the CLI and the dashboard.
- The cluster is shared with the Argo CD and Helm labs, so the labs never delete the cluster or other labs' resources.

## Layout

- `00-notes/`: one note per topic, numbered in decades per course section, written once a topic's labs are done.
- One folder per lab, from `01-installing-argo-rollouts/` to `10-analysis-blue-green/`, numbered in lecture order, each with a `README.md` and the lab's manifests. `05-setup-gateway-api/` is a setup guide rather than a lab.
- Labs that send test traffic have a `test-requests.sh`; `test-requests.ps1` is the Windows version.

| Section | Labs | Notes |
|---|---|---|
| Getting started | [01](01-installing-argo-rollouts/) installing Argo Rollouts, [02](02-first-rollout/) the first Rollout | 11–15: limitations of Deployments, installing Argo Rollouts, the dashboard, the Rollout CRD, managing Rollouts with the plugin |
| Deployment strategies | [03](03-blue-green/) blue-green, [04](04-canary/) canary | not yet |
| Traffic management | [05](05-setup-gateway-api/) Traefik and the Gateway API, [06](06-traffic-weighting/) traffic weighting, [07](07-header-based-routing/) header-based routing | not yet |
| Analysis | [08](08-setup-prometheus/) Prometheus, [09](09-analysis-canary/) canary analysis, [10](10-analysis-blue-green/) blue-green pre-promotion analysis | not yet |
