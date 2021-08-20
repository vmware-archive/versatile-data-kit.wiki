- [Install SDK](#install-sdk)
    + [Prerequisites](#prerequisites)
    + [Installation](#installation)
    + [Optional features](#optional-features)
    + [Licenses](#licenses)
- [Install control service server](#install-control-service-server)
    + [Prerequisites](#prerequisites-1)
    + [Install Versatile Data Kit Control Service](#install-versatile-data-kit-control-service)
    + [Use](#use)
    + [Licenses](#licenses-1)

<!-- <a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a> -->

# Install SDK

Versatile Data Kit SDK (vdk) is the go to tool for developing and running data jobs locally.

### Prerequisites
Versatile Data Kit CLI (VDK) requires Python 3.7+. If you're new to Python, we recommend [Anaconda](https://docs.anaconda.com/anaconda/install/index.html).

### Installation


```bash
pip install quickstart-vdk
```
This will install VDK with support for sqlite and trino databases and job lifecycle management operations.

See help to see what you can do:
```bash
vdk --help
```

### Optional features 

VDK comes with number plugins that can be installed to change or extend behaviour of vdk. 
```bash
pip install vdk-plugin-name
```
See [plugins page](https://github.com/vmware/versatile-data-kit/blob/main/projects/vdk-core/README_PLUGINS.md) for more info.

### Licenses

To generate licenses report for dependencies, [build vdk-core](https://github.com/vmware/versatile-data-kit/blob/main/projects/vdk-core/CONTRIBUTING.md#local-build) and [build vdk-control-cli](https://github.com/vmware/versatile-data-kit/blob/main/projects/vdk-control-cli/CONTRIBUTING.md#build), then run:
```
pip-licenses --format=html > dependency_license.html
```

# Install control service server

Versatile Data Kit includes Control Service server enabling deploying, managing and monitoring data jobs.
It is installed using helm.

### Prerequisites

- Install [helm](https://helm.sh/docs/intro/install)
- Install kubernetes distribution. If you're new to kubernetes, we recommend [minikube](https://minikube.sigs.k8s.io/docs/start)
- Install [docker](https://docs.docker.com/get-docker)

### Install Versatile Data Kit Control Service

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install bitnami/pipelines-control-service
```
Read more about the installation in the [Versatile Data Kit Control Service Chart Github repository](https://github.com/vmware/versatile-data-kit/tree/main/projects/control-service/projects/helm_charts/pipelines-control-service)

### Use

```bash
# see Help to see what you can do and start playing around
vdk --help 
# for example create a new job:
vdk create -u <URI-YOU-GOT-FROM-helm-install-OUTPUT>
```

### Licenses

To generate licenses report for dependencies, found per module in ```build/reports/dependency-license```:
```
./gradlew :base:generateLicenseReport
./gradlew :pipelines_control_service:generateLicenseReport
./model/gradlew generateLicenseReport
```

