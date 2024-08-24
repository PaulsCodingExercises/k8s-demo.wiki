# k8s-to-Azure
## Get something working locally
My first task was to deploy k8s to Azure using cli. This allowed me to dig into how CICD might work for this technology. I started by cloning a Microsoft-managed repo which has an example pet store microservice web

`git clone https://github.com/Azure-Samples/aks-store-demo`


Once this was down I was able to run docker compose, which used a yaml file in the repo to create the images and start the application so I could see it running locally

`docker compose -f docker-compose-quickstart.yml up -d`


I was then able to see that 4 images had been created; the storefront, orderservice, productservice, and rabbitmq.

`docker images`


I could then test that the website was up and running by navigating to `http://localhost:8080`


## Thats cool, now get it on the cloud
OK, so I now have some docker files for my microservices and I've been able to prove that they do indeed work together to create a useable website. The next steps for me are to create a container registry and then host using AKS

### Container registry - store all the things
The registry creation in CLI does not automatically create the resource group for you, so I started by creating the resource group

```
$RGNAME = "k8s-registry"
$LOCATION = "uksouth"
az group create --name $RGNAME --location $LOCATION
```


And then I created the container registry

```
$ACRNAME = "paulsdemoregistry"
az acr create --resource-group $RGNAME --name $ACRNAME --sku Basic`
```


Now that I have an image registry I have somewhere to store the images I created in a previous step. 
> Note: I do not need to create my own image of rabbitmq as it would be better to use the existing publically available supplier-made image

```
az acr build --registry $ACRNAME --image aks-store-demo/product-service:latest ./src/product-service/
az acr build --registry $ACRNAME --image aks-store-demo/order-service:latest ./src/order-service/
az acr build --registry $ACRNAME --image aks-store-demo/store-front:latest ./src/store-front/
```


By running `az acr repository list --name $ACRNAME --output table` I am able to check that my expected images are ready for use

```
Result
------------------------------
aks-store-demo/order-service
aks-store-demo/product-service
aks-store-demo/store-front
```

### AKS - serve all the things

First things first, get kubectl so I can interact with AKS

`az aks install-cli`


Now I can create the AKS cluster.
> Notes:
> 1. The AKS cluster needs to interact with other Azure resources to work so it automatically creates a system-managed identity. By supplying the `attach-acr` parameter, Azure will automatically set up the necessary permissions for AKS to interact with our image repo.
> 2. The generate-ssh-keys flag will automatically create and use SSH keys to interact with AKS. THis may be unnecessary if SSH has already been configured.
> 3. Hidden from the user, an extra resource group will be created with additional resources required to run AKS. In my case this was called `MC_k8s-demo-store_k8s-demo-store-cluster_uksouth`
```
$AKSNAME = "k8s-demo-store-cluster"
$AKSRG = "k8s-demo-store"
az aks create \
    --resource-group $AKSRG \
    --name $AKSNAME \
    --node-count 2 \
    --generate-ssh-keys \
    --attach-acr $ACRNAME
```

It's time to connect to the cluster using kubectl. The following command will set the defined AKS as the current context in _.kube/config_

`az aks get-credentials --resource-group $AKSRG --name $AKSNAME`


It's worth running a quick test to check connectivity has been correctly set. The following command will return the currently running nodes

`kubectl get nodes`

### Deploy all the things
Now I have images ready to run, and AKS ready to serve, the last step is introducing them to each other so the sample web application can run.

>It is worth noting here that AKS can support 2 main approaches for config management. 
>1. GitOps - Enables configuration declarations held in source control to automatically apply to the cluster
>2. DevOps - Enables CICD approaches, where pipelines are responsible for configuration deployment

I now need to update the manifest yaml so that it is pointing at my image registry, rather than the Azure sample image registry.
`az acr list --resource-group myResourceGroup --query "[].{acrLoginServer:loginServer}" --output table`
`ctrl+f, "image:", shift+insert`

I'm finally ready to run the application. I need to apply the manifest and then launch the website in my browser
```
kubectl apply -f aks-store-quickstart.yaml
kubectl get service store-front --watch
```

And its there! I can order as many pet toys as I wish


<img src="https://github.com/user-attachments/assets/07f1e771-0ec0-4c9d-b2a0-75cbbb2ee5d7" width="200" />