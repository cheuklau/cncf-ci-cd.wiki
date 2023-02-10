## Introduction

- Set of CRDs that provide advanced deployment capabilities e.g., blue-green, canary
- Integrates with ingress controllers and service meshes leveraging their traffic shaping abilities to gradually shift traffic to new version during an update
- Can query metrics from various providers to automate promotion or rollback during an update
- Kubernetes Deployment object has `RollingUpdate` strategy which has limitations:
  * Few controls over rollout speed
  * Inability to control traffic flow to new version
  * Readiness probes cannot perform deeper, stress or one-time checks
  * No ability to query external metrics to verify an update
  * Can halt progression but unable to automatically abort and rollback an update
- Controller features include:
  * Blue-green update
  * Canary update
  * Fine-grained, weighted traffic shifting
  * Automated rollbacks and promotions
  * Manual judgement
  * Customizable metric queries and analysis of business KPIs
  * Ingress controller integration
  * Service mesh integration
  * Metric provider integration e.g., Prometheus, Wavefront

## Quick Start

```
$ kubectl create namespace argo-rollouts
$ kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml
```
- Argo Rollouts controller manages creation, scaling and deletion of ReplicaSets
- Controller uses `spec.strategy` to determine how rollout will progress from old to new ReplicaSet
- Once ReplicaSet is scaled up, controller will mark it as stable

## Use Cases

- Run last-minute functional tests on new version before serving production traffic
  * Use BlueGreen to specify a preview service and an active service
  * Rollout will configure preview service to send traffic to new version while active service continues to receive production traffic
  * User manually promotes preview service to be the new active
- Before new version receives live traffic, set of steps need to be executed
  * Use BlueGreen to bring up new version without receiving traffic traffic until steps finish executing
- User wants to direct small percentage of production traffic to a new version for a few hours then scale down new version to look at metrics; then decide if they want to rollout new version for all prod traffic
  * Use canary strategy to scale up ReplicaSet with new version to receive a specified percentage of traffic, wait then scale back down to zero, and then wait to rollout
- Canary can also be used to slowly given more prod traffic to new version


