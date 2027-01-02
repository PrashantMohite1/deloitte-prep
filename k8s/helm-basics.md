
### What is Helm?
Helm is a package manager for Kubernetes.

Think about software installation on your computer.

For example, when you install software, you don't manually download and configure every required file. A package manager helps you manage installation, upgrades and removal.

Helm does something similar for Kubernetes applications.

Instead of managing many Kubernetes YAML files individually, you package them together into something called a Helm Chart.
---
### What exactly is a Helm Chart?
A Helm Chart is simply a folder containing Kubernetes YAML templates and configuration files.

For example:
```
myapp/
│
├── Chart.yaml             Contains chart name, version and metadata.
│
├── values.yaml            Contains default configuration values.
│
└── templates/             Contains Kubernetes YAML templates.
    ├── deployment.yaml
    ├── service.yaml
    ├── configmap.yaml
    ├── ingress.yaml
    └── hpa.yaml
```



### Helm in production for different env

with helm we can have template based yaml file that we can use for different env
without helm we have to create yaml files for each environments

```txt
myapp/
│
├── Chart.yaml
├── values.yaml
│
├── values-dev.yaml
├── values-uat.yaml
├── values-prod.yaml
│
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    └── ingress.yaml

```