
Versatile Data Kit includes Control Service server enabling deploying, managing and monitoring Data Jobs.
You can see the [REST API Swagger documentation here](https://app.swaggerhub.com/apis-docs/tozka/taurus-data-pipelines)

## Install locally  

Local installation is used only for development and prototyping purposes or getting to know the Control Service. 
It's easier to setup and install but not very mature. 
You must use the Helm Chart for production deployment.

**Prerequisites**

- Install [helm](https://helm.sh/docs/intro/install)
- Install [docker](https://docs.docker.com/get-docker)
- Install [kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation) (version 0.11.1 or later)

Then run:

```bash 
   vdk server --install 
```
This will install Control Service on your local machine and configure local installation of VDK to use it.

## Install in Production

In production, use the helm chart to install and configure it. 

**Prerequisites**

- Install [helm](https://helm.sh/docs/intro/install)
- Kubernetes

Then run

```bash
helm repo add vdk-gitlab https://gitlab.com/api/v4/projects/28814611/packages/helm/stable
helm install my-release vdk-gitlab/pipelines-control-service 
```

For full production installation, it's recommended to follow [this example](https://github.com/vmware/versatile-data-kit/wiki/Install-VDK-Control-Service-with-custom-SDK)


Read more about the installation in the [Versatile Data Kit Control Service Chart Github repository](https://github.com/vmware/versatile-data-kit/tree/main/projects/control-service/projects/helm_charts/pipelines-control-service)

See list of all released versions of the [helm chart here](https://gitlab.com/vmware-analytics/versatile-data-kit-helm-registry/-/packages)

**Use**

```bash
# see Help to see what you can do and start playing around
vdk --help 
# for example create a new job:
vdk create -u <URI-YOU-GOT-FROM-helm-install-OUTPUT>
```


For more advanced deployment options with custom VDK SDK see [here](https://github.com/vmware/versatile-data-kit/wiki/Install-VDK-Control-Service-with-custom-SDK)



### ➡️ Next Section: [[Install VDK Control Service with custom SDK]]