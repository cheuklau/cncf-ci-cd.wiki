## Introduction

- Event-driven workflow automation framework for k8s 
- Trigger k8s objects, Argo Workflows, Serverless worloads etc on events from different sources e.g., webhooks, S3, schedules, messaging queues, SNS, SQS etc

### Event Source

- `EventSource` defines the configs required to consume events from external sources e.g., SNS, SQS, Webhooks etc
- Transforms events into [cloudevents](https://github.com/cloudevents/spec) and dispatches them over to the eventbus
- Available event sources include: AMQP, SNS, SQS, Bitbucket, Calendar, File-Based events, Github, Gitlab, K8s resources, Kafka, Minio, MQTT, Redis, Slack, Webhooks
- [Github EventSource example](https://github.com/argoproj/argo-events/blob/master/examples/event-sources/github.yaml)

### Sensor

- Defines a set of event dependencies and triggers
- Listens to events on the eventbus and acts as an event dependency manager to resolve and execute the triggers
- [Github Sensor example](https://github.com/argoproj/argo-events/blob/master/examples/sensors/github.yaml)

### Eventbus

- Acts as transport layer of Argo-Events by connecting event-sources and sensors

### Trigger

- Resource/workload executed by the sensor once the event dependencies are resolved
- Trigger types include Lambda, Argo Rollouts, Argo Workflows, Custom triggers, HTTP requests, Kafka messages, Slack notifications, Create k8s objects, Logging

## Tutorials

- Goal is to trigger an Argo Workflow using an HTTP Post request
- Assume we have Argo Workflows installed
  * Need to listen for Workflow objects created in `argo-events` namespace
```
$ kubectl create namespace argo
$ kubectl apply -n argo -f https://github.com/argoproj/argo-workflows/releases/download/v<<ARGO_WORKFLOWS_VERSION>>/install.yaml
```
- Create the eventbus
```
$ kubectl create namespace argo-events
$ kubectl apply -n argo-events -f https://raw.githubusercontent.com/argoproj/argo-events/stable/examples/eventbus/native.yaml
```
- Setup event-source for webhooks
```
$ kubectl apply -n argo-events -f https://raw.githubusercontent.com/argoproj/argo-events/stable/examples/event-sources/webhook.yaml
```
- Above event-source has a single event configuration that runs an HTTP server on port 12000 with endpoint `example`
- Create service account with RBAC allowing sensor to trigger workflows
```
# sensor rbac
$ kubectl apply -n argo-events -f https://raw.githubusercontent.com/argoproj/argo-events/master/examples/rbac/sensor-rbac.yaml
# workflow rbac
$ kubectl apply -n argo-events -f https://raw.githubusercontent.com/argoproj/argo-events/master/examples/rbac/workflow-rbac.yaml
```
- Create webhook sensor
```
$ kubectl apply -n argo-events -f https://raw.githubusercontent.com/argoproj/argo-events/stable/examples/sensors/webhook.yaml

```
- Once sensor object is created, sensor controller will create pod and service
- Expose event-source pod via Ingress or port forward to consume requests over HTTP
```
$ kubectl -n argo-events port-forward $(kubectl -n argo-events get pod -l eventsource-name=webhook -o name) 12000:12000 &
```
- Use curl to send a post request to above endpoint
```
$ curl -d '{"message":"this is my first webhook"}' -H "Content-Type: application/json" -X POST http://localhost:12000/example
```
- Verify Argo workflow was triggered
```
$ kubectl -n argo-events get workflows | grep "webhook"
```