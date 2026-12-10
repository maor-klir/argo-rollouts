# Header-based routing

## Lab goal

Implement a Header-Based traffic split by configuring Argo Rollouts to route traffic to the new version based on a specific HTTP header, while keeping public traffic at a minimum.

## Overview and concepts

In this lab, we will modify our Canary strategy to include a **header-based routing step**.

We will configure the rollout to look for the header `x-canary: true`. We will also use the `setCanaryScale` step to ensure there are actually pods running to handle this special traffic, even when the public traffic weight is set to a low value. We will verify this behavior using the `test-requests.sh` script available (use `--public` to simulate public access, and `--tester` to simulate adding the `x-canary` header).

## Lab tasks

1.  **Reset** our `gateway-lab` environment to a clean state (deploy Version 1).
2.  **Modify** our `rollout.yaml` strategy to include a new first step:
    - Set a weight of 1% for traffic split.
    - Scale up the Canary ReplicaSet to a weight of `40` (ensure physical pods are running).
    - `setHeaderRoute`: Match header `x-canary` with value `true`.
    - `pause`: Pause indefinitely to allow for testing.
    - Continue with the promotion of traffic as before.
3.  **Apply** the changes and trigger an update to **Version 2**.
4.  **Verify public traffic:** Use the `test-requests` script with the `--public` flag to confirm standard users still see Version 1 most of the time.
5.  **Verify test traffic:** Use the `test-requests` script with the `--tester` flag (or use `curl -H "x-canary: true"`) to confirm we can access Version 2.
6.  **Promote** the rollout to proceed to the next steps and observe the shift.

## Helpful resources

- [Argo Rollouts: Header-based routing](https://argo-rollouts.readthedocs.io/en/stable/features/traffic-management/#traffic-routing-based-on-a-header-values-for-canary)
- [Argo Rollouts: `setCanaryScale`](https://argo-rollouts.readthedocs.io/en/stable/features/canary/#setcanaryscale)

## Reflection questions

1.  Why is `setCanaryScale` necessary when doing header-based routing with small traffic weights?
2.  What happens to the header routing rule when the rollout moves to the next step or completes?
