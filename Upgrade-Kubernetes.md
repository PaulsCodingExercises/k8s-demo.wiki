# Introduction
Software changes. Fast. Significant effort needs to be put towards keeping it as up-to-date as practical, otherwise you fall behind in both security and functionality. One of the usual key-benefits of PaaS is that the platform is kept up to date for you by your cloud provider. This is not the case with AKS, and that makes sense as its version changes are not in Microsoft's control; as they are unable to guarantee backwards compatibility they cannot automatically upgrade the platform otherwise it risks introducing breaking changes to the applications running on the cluster.

# What can we upgrade to?
The first thing to understand is that there is no guarantee that a particular version of k8s is available for AKS. To know which versions we can actually upgrade to we need to run a command 
```
az aks get-upgrades --resource-group k8s-demo-store --name k8s-demo-store-cluster
```
I am then returned some json showing me which versions are available
```
{
  "agentPoolProfiles": null,
  "controlPlaneProfile": {
    "kubernetesVersion": "1.29.7",
    "name": null,
    "osType": "Linux",
    "upgrades": [
      {
        "isPreview": null,
        "kubernetesVersion": "1.30.3"
      },
      {
        "isPreview": null,
        "kubernetesVersion": "1.30.2"
      },
      {
        "isPreview": null,
        "kubernetesVersion": "1.30.1"
      },
      {
        "isPreview": null,
        "kubernetesVersion": "1.30.0"
      }
    ]
  },
  "id": "/subscriptions/87465fc9-f63a-487b-b342-59d90074027a/resourcegroups/k8s-demo-store/providers/Microsoft.ContainerService/managedClusters/k8s-demo-store-cluster/upgradeprofiles/default",
  "name": "default",
  "resourceGroup": "k8s-demo-store",
  "type": "Microsoft.ContainerService/managedClusters/upgradeprofiles"
}
```

# Now I know the version I want, how do I upgrade?
## What is the process?
Before we run the upgrade, it is worth understand how that process works. AKS nodes are carefully cordoned and drained to minimize any potential disruptions to running applications. During this process, AKS performs the following steps:

1. Adds a new buffer node (or as many nodes as configured in [max surge](https://learn.microsoft.com/en-us/azure/aks/upgrade-aks-cluster#customize-node-surge-upgrade)) to the cluster that runs the specified Kubernetes version.
2. [Cordons and drains](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/) one of the old nodes to minimize disruption to running applications. If you're using max surge, it [cordons and drains](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/) as many nodes at the same time as the number of buffer nodes specified.
3. When the old node is fully drained, it's reimaged to receive the new version and becomes the buffer node for the following node to be upgraded.
4. This process repeats until all nodes in the cluster have been upgraded.
5. At the end of the process, the last buffer node is deleted, maintaining the existing agent node count and zone balance.

## Manual
Upgrading AKS is another simple 1 line command
```
az aks upgrade --resource-group k8s-demo-store --name k8s-demo-store-cluster --kubernetes-version KUBERNETES_VERSION
```

This process has a couple of important notes:
* Upgrading manually gives you the option of upgrading just the control plane instead of the control plane + nodes
* You can only upgrade 1 minor version at a time. Larger jumps need to be done in multiple operations
* If no patch is specified, the cluster automatically upgrades to the minor version's latest GA patch. For example, setting --kubernetes-version to 1.28 results in the cluster upgrading to 1.28.9.


## Automatic
![image](https://github.com/user-attachments/assets/82417e17-6260-4e91-b908-f6c58e0f763f)

Time to walk back what I said earlier. Automatic updates are possible, they are just disabled by default and I jumped at the opportunity drop an Arnie meme into this.

* Upgrading node images can be done by following [this document](https://learn.microsoft.com/en-us/azure/aks/node-image-upgrade)
* Upgrading node OS images can be done by following [this document](https://learn.microsoft.com/en-us/azure/aks/auto-upgrade-node-os-image?tabs=azure-cli)

I still have more investigating to do. I will come back to try this process if I have time.