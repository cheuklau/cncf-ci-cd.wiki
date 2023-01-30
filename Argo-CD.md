## Introduction

- [Source](https://argo-cd.readthedocs.io/en/stable/)
- Declarative GitOps CD tool for k8s
- Argo CD follows GitOps pattern of using Git repos as source of truth for desired app state
- K8s manifests can be specified using:
  * Kustomize apps
  * Helm charts
  * Jsonnet files
  * YAML/JSON files
- Argo CD automates deployment of desired app states to specified envs
- Track updates to branches, tags or pinned to a specific version of manifests at a Git commit
- Argo CD implemented as a k8s controller which monitors running apps and compares current, live state against desired target state (as specified in Git repo)
- Differences will either be automatically or manually resolved
- Modifications to desired state in Git repo can be automatically applied and reflected in specified target envs

## Core Concepts

- Application = group of k8s resources defined by a manifest i.e., a custom resource definition (CRD)
- Application source type = which Tool is used to build the app
- Target state = desired state represented in Git
- Live state = live state of app
- Sync status = whether or not live state matches desired state
- Sync = process of making an app move to target state
- Sync operation status = if sync succeeded
- Refresh = compare latest code in Git with live state
- Health = app health
- Tool = tool to create manifests from a directory of files e.g., Kustomize

## Getting Started

- Install Argo CD
```
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```
- Download Argo CD CLI: `brew install argocd`
- Access Argo CD API server. By default the API server is not exposed with an external IP. Perform one of the following:
  * Change `argocd-server` Service type to `LoadBalancer`
  * Configure Argo CD with Ingress
  * Port forward: `kubectl port-forward svc/argocd-server -n argocd 8080:443` 
- Login using the CLI: `argocd login <argo server>`
  * To get the admin password:
```
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```
- Create app from a Git repo ([example](https://github.com/argoproj/argocd-example-apps))
  * Set current namespace to `argocd`: `kubectl config set-context --current --namespace=argocd`
  * Create the example guestbook app via CLI: 
```
argocd app create guestbook --repo https://github.com/argoproj/argocd-example-apps.git --path guestbook --dest-server https://kubernetes.default.svc --dest-namespace default
```
  * Note: we can also create the app via Argo CD UI
- Sync (deploy) the app via CLI: `argocd app get guestbook`
  * App status will initially be `OutOfSync` 
  * Run `argocd app sync guestbook` to sync (deploy)
  * Above command retrieves manifests from repo and performs a `kubectl apply` on them
  * We can now view the guestbook app's resource components, logs, events and health status via the UI
