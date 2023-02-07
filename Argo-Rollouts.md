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

