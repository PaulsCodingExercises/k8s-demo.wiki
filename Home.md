# Welcome to the k8s-demo wiki!

The purpose of this repo is to do some learning around k8s, golang, and microserver architecture.

## Hosting pre-existing microservices on Kubernetes
[My first step was to get a pre-existing site running using AKS](https://github.com/PaulsCodingExercises/k8s-demo/wiki/Get-a-demo-site-up-and-running)

I then iterated on this design to review architecture patterns.

1. Azure does not upgrade Kubernetes for you as that may introduce breaking changes, meaning you have to do it manually. [It's not that hard to do](https://github.com/PaulsCodingExercises/k8s-demo/wiki/Upgrade-Kubernetes) 
2. It used containerised rabbitmq, so I [replaced that with Azure Service Bus](https://github.com/PaulsCodingExercises/k8s-demo/wiki/Replace-with-Azure-Service-Bus). Note for improvements: Secrets are stored directly in yaml, which is insecure. Maybe the code could be updated to use a managed identity or a key vault.
3. Once of the key features of k8s is horizontal scaling, so I[ experimented with a couple of different ways to achieve this](https://github.com/PaulsCodingExercises/k8s-demo/wiki/Application-scaling))
4. The key contenders for delivering configuration change are GitOps and Devops. [Flux is a tool which can be used to simplify the GitOps approach](https://github.com/PaulsCodingExercises/k8s-demo/wiki/Aks-with-Flux)

## Building a new microservice using Golang
Now that I can host a service on AKS and test that its working correctly, I wanted to build out my own simple microservice using golang.

The first step was [building a hello world service](https://github.com/PaulsCodingExercises/k8s-demo/wiki/Hello-world-microservice)