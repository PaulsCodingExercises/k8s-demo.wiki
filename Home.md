# Welcome to the k8s-demo wiki!

The purpose of this repo is to do some learning around k8s, golang, and microserver architecture.

[My first step was to get a pre-existing site running using AKS](https://github.com/PaulsCodingExercises/k8s-demo/wiki/Get-a-demo-site-up-and-running)

I then iterated on this design to review architecture patterns.

1. It used containerised rabbitmq, so I [replaced that with Azure Service Bus](https://github.com/PaulsCodingExercises/k8s-demo/wiki/Replace-with-Azure-Service-Bus). Note for improvements: Secrets are stored directly in yaml, which is insecure. Maybe the code could be updated to use a managed identity or a key vault.
2. Once of the key features of k8s is horizontal scaling, so I[ experimented with a couple of different ways to achieve this](https://github.com/PaulsCodingExercises/k8s-demo/wiki/Application-scaling))