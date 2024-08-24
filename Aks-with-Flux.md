# Introduction
The success of the kubernetes cluster hosting our application depends on the manifest used to configure it. Flux is an open and extensible tool which enables k8s GitOps flows. Flux is provided as an extension which needs to be enabled on AKS

Notes:
* Az ARM is used to manage configurations, you can automate the configurations using Azure policy
* A private link could be used to connect, however then every resource needs to be available by private link
* Data is automatically replicated across paired regions, need to be aware for residency/sovereignty 
* Multi-tenancy works, however it has namespace complexities with Helm. For it to work you need to deploy all flux objects into the same namespace as fluxConfigurations

# Getting set up
There are a few CLI dependencies required to set up Flux

```
az provider register --namespace Microsoft.Kubernetes
az provider register --namespace Microsoft.ContainerService
az provider register --namespace Microsoft.KubernetesConfiguration
az extension add -n k8s-configuration
az extension add -n k8s-extension
```

dog is ill - brb