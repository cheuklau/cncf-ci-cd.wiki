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


