# Introduction
Running Rabbitmq in a container is great for getting a POC up and running, however this type of hosting has too many limitations to operate well at internet scale. Much like using AKS over self-managed Kubernetes, using PaaS like Azure Service Bus offers a lot of immediate benefits such as scalability and having security/maintenance baked in. There are also other tangible improvements to maintenance such as logging and diagnosis management, or using queues to allow us to subscribe to topics instead of queues (meaning we can attach a document db and record audit trails of payloads to the same topic offering a loosely coupled SOLID model), etc.

# Create some infra
Lets create some global variables!
```
$LOCATION ="uksouth"
$RG_NAME="k8s-demo-store"
$AKS_NAME="k8s-demo-store-cluster"
$SB_NAME="k8s-demo-store-cluster-sbus"
```

Next, we need to create a service bus
```
az servicebus namespace create --name $SB_NAME --resource-group $RG_NAME --location $LOCATION
```

Now we have a service bus, we need to create a queue and an authorization rule. The queue will allow the front-end service to send orders to our order-service. In order to do that, we need a rule which will give the front-end service permission to send messages to the queue.
```
az servicebus queue create --name orders --resource-group $RG_NAME --namespace-name $SB_NAME
az servicebus queue authorization-rule create `
    --name sender `
    --namespace-name $SB_NAME `
    --resource-group $RG_NAME `
    --queue-name orders `
    --rights Send
```

Get the information necessary to communicate with the queue
```
az servicebus namespace show --name $SB_NAME --resource-group $RG_NAME --query name -o tsv
az servicebus queue authorization-rule keys list --namespace-name $SB_NAME --resource-group $RG_NAME --queue-name orders --name sender
```

Its time to update the manifest yaml to replace the rabbit queue with our service bus.
>Note: This is very important. The site Microsoft has supplied only supports authenticating to service bus with a password, which it wants to stored in the yaml. This means committing this file to the repo, which I wont do. In a real-life example, a managed identity should be used, or, at minimum, the password stored in a key vault and referenced.
![image](https://github.com/user-attachments/assets/6cd5ad51-9c1a-48b4-83d5-6763a8753b58)

Lets test the solution.

Add a toy to the cart - Rambo would love the salty sailors squeaky squid, and I would hate it
![image](https://github.com/user-attachments/assets/5e684b3b-93cd-4eda-a3cc-ebe7bbe41306)

Time to checkout out
![image](https://github.com/user-attachments/assets/fcd3a61c-f6a0-4a52-8dc6-d0654e64751e)


And then to check out if the checkout worked. It did!
![image](https://github.com/user-attachments/assets/38cd48e1-1726-4df6-9807-0de276a5f380)

