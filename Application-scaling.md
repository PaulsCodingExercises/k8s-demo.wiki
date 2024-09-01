# Introduction
One of the more valuable features of kubernetes is its ability to scale and manage instances to ensure application/platform stability. The goal of this session was to play around with the manual and automatic scaling functionality.

It is worth calling out some terminology as there is a difference between nodes, pods, and clusters, and they can both be scaled. 

* A **node** is a worker unit. 
  * It provides the compute resources necessary for containers to run
  * It is in control of on or many pods (up to 110), which have one or many containers running on them
  * Every node must be connected to an API server that administers them
    * The control plane checks to see if a node is healthy (Eg, it must be online, and have a valid DNS subdomain)
    * The master can communicate with nodes. Typically developers might go through this route. It also helps in calculating when to create new, or delete old containers, as well as traffic routing
* A **pod** is an application unit.
  * It will contain one or more containers (applications)
    * Containers on the same pod will share the same networking and storage resources
    * As they are managed at the pod context, this means all containers in the pod will be scheduled/managed at the same time
  * Pods are ephemeral - that is, they are not designed to persist and therefore should be stateless
  * If a pod fails kubernetes will create a new instance to continue operations
* A **cluster** is a collection of nodes that might form an application or system
  * A max of 5000 nodes can be governed by its control plane
 

# Pods
## Manual Scaling
As always, when playing with something new, I try to get it working manually first and then iterate out. Fortunately, AKS makes this very easy to manage as a single command is enough to create multiple replicas
```
kubectl scale --replicas=5 deployment.apps/store-front
```
```
NAME                               READY   STATUS    RESTARTS   AGE
order-service-66c458d9-ws6p2       1/1     Running   0          17m
product-service-765bc48c6d-9m8zx   1/1     Running   0          17m
rabbitmq-0                         1/1     Running   0          17m
store-front-7b4b79f6f9-fqmql       1/1     Running   0          50s
store-front-7b4b79f6f9-hfflg       1/1     Running   0          50s
store-front-7b4b79f6f9-lc82c       1/1     Running   0          50s
store-front-7b4b79f6f9-n869m       1/1     Running   0          17m
store-front-7b4b79f6f9-w4lp4       1/1     Running   0          50s
```

I then tested that the expected changes had been applied using `kubectl get pods`. This was easy to do but is limited in value. Yes, we want to have a minimum number of replicas so we have a baseline, however, scaling -- for microservices in particular -- should consider performance impacts: are there lots of users signing up and hitting our "/user/create" endpoint? Lets create a few more to support this spike in activity! This type of scaling, the most valuable kind, should not be performed by a sys-admin but rather by the infrastructure/platform when certain thresholds/criteria have been met.

## Automatic scaling
Kubernetes has a hortizontal pod autoscaling api. It operates by observing configured metrics, and if certain utilizations are breached then it will horizontally scale up (eg bring additional instances online), or down. This is different from vertical scaling, where existing instances are given more resources to meet demand.

I created a new separate configuration file to define the HPA.

```
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: store-front-hpa
spec:
  maxReplicas: 10 
  minReplicas: 3  
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: store-front
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
```

I was then able to apply this using `kubectl apply -f aks-store-hpa.yaml` and checked the status with `kubectl get hpa`.

After 30s I had 10 replicas however after a period of non-use the control plane would kill unnecessary instances
```
NAME              REFERENCE                TARGETS    MINPODS   MAXPODS   REPLICAS   AGE
store-front-hpa   Deployment/store-front   100%/50%   3         10        10         31s
```
## Automatic scaling based on events
Microsoft has a new feature in preview called [Kubernetes Event-driven Autoscaling](https://learn.microsoft.com/en-us/azure/aks/keda-about).

I did not experiment with this as I wanted to progress my investigations


# Nodes
## Manual scaling
Again, AKS makes this very easy with a single line required to modify my node scale
```
az aks scale --resource-group myResourceGroup --name myAKSCluster --node-count 3
```

## Automatic scaling
Microsoft offer a [document describing how to do this](https://learn.microsoft.com/en-us/azure/aks/cluster-autoscaler?tabs=azure-cli#use-the-cluster-autoscaler-on-node-pools) however I did not implement as I wanted to move forward with my investigation.
