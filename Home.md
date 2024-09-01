# Welcome to the k8s-demo wiki!

The purpose of this repo is to do some learning around k8s, golang, and microserver architecture.

## Hosting pre-existing microservices on Kubernetes
[My first step was to get a pre-existing site running using AKS](https://github.com/PaulsCodingExercises/k8s-demo/wiki/Get-a-demo-site-up-and-running)

[The site](http://85.210.122.218/)

I then iterated on this design to review architecture patterns.

1. Azure does not upgrade Kubernetes for you as that may introduce breaking changes, meaning you have to do it manually. [It's not that hard to do](https://github.com/PaulsCodingExercises/k8s-demo/wiki/Upgrade-Kubernetes) 
2. It used containerised rabbitmq, so I [replaced that with Azure Service Bus](https://github.com/PaulsCodingExercises/k8s-demo/wiki/Replace-with-Azure-Service-Bus). Note for improvements: Secrets are stored directly in yaml, which is insecure. Maybe the code could be updated to use a managed identity or a key vault.
3. Once of the key features of k8s is horizontal scaling, so I[ experimented with a couple of different ways to achieve this](https://github.com/PaulsCodingExercises/k8s-demo/wiki/Application-scaling))
4. The key contenders for delivering configuration change are GitOps and Devops. [Flux is a tool which can be used to simplify the GitOps approach](https://github.com/PaulsCodingExercises/k8s-demo/wiki/Aks-with-Flux)

## Building a new microservice using Golang
Now that I can host a service on AKS and test that its working correctly, I wanted to build out my own simple microservice using golang.

1. The first step was [to actually get set up with go](https://github.com/PaulsCodingExercises/k8s-demo/wiki/Micro-microservice)
2. I then created [ a hello world service](https://github.com/PaulsCodingExercises/k8s-demo/wiki/Microservice-hello-world)
3. A single microservice isn't particularly useful so I wanted to establish a [server/client model](https://github.com/PaulsCodingExercises/k8s-demo/wiki/Server-Client-microservice) to show how discovery and communication works

Now we are getting somewhere! Lets introduce some new patterns
1. [Authentication](https://github.com/PaulsCodingExercises/k8s-demo/wiki/Microservice-Auth)