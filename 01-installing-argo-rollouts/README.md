# Installing Argo Rollouts

## Lab goal

Install the Argo Rollouts controller into our Kubernetes cluster and add the essential `kubectl-argo-rollouts` plugin to our local machine.

## Overview and concepts

Before we can perform advanced deployments, we need to install the Argo Rollouts controller. This controller is the brains of the operation; it introduces the Rollout Custom Resource Definition (CRD) to our cluster and manages the entire progressive delivery lifecycle. We will use the official Helm chart for a clean and repeatable installation.

We will also install the `kubectl-argo-rollouts` plugin. This is a powerful command-line tool that extends `kubectl` with new commands for visualizing, managing, and interacting with Rollout resources, including a rich, real-time dashboard that we'll use extensively.

## Lab tasks

### Part 1: Clean up previous labs

If we are coming directly from the Argo CD module, let's clean up the cluster. We can start with a new, fresh cluster by running `minikube delete` and `minikube start`, or delete the resources we created during the course:

1.  Delete the `guestbook` application from Argo CD to ensure a clean slate.
    ```bash
    argocd app delete guestbook --cascade
    ```
2.  (Optional) If we created the `team-finance` project, we can leave it or delete it. It won't interfere.

### Part 2: Install Argo Rollouts

1.  Ensure the Argo Project Helm repository is added to our local Helm client.
2.  Create a dedicated `argo-rollouts` namespace.
3.  Install the `argo-rollouts` Helm chart into the new namespace.
    - Use the chart name `argo/argo-rollouts`.
    - Set the release name to `argo-rollouts`.
    - Set the Chart version to `2.40.5`.
4.  Verify that the Argo Rollouts controller pod is running correctly in the `argo-rollouts` namespace.

### Part 3: Install the kubectl plugin

1.  Install the `kubectl-argo-rollouts` plugin on our local machine.
2.  Verify that the plugin is installed correctly by running the `version` command.

## Helpful resources

- [Argo Rollouts: Installation](https://argo-rollouts.readthedocs.io/en/stable/installation/)
- [Argo Rollouts: Installing the kubectl plugin](https://argo-rollouts.readthedocs.io/en/stable/installation/#kubectl-plugin-installation)
- [Helm: `helm install`](https://helm.sh/docs/helm/helm_install/)

## Reflection questions

1.  Why does Argo Rollouts need its own Custom Resource Definition (Rollout) instead of just using the standard Kubernetes Deployment resource?
2.  What specific capabilities does the `kubectl-argo-rollouts` plugin provide that standard `kubectl` does not?
3.  Why is it recommended to install the Argo Rollouts controller in a separate namespace (like `argo-rollouts`)?
