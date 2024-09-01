# Diving in - Writing a simple service
## A micro microservice
Go coding standards require that all services are defined through an interface. This is a nice abstraction which makes things like testing easier, as well as loosely coupling code together; swapping out the service for a different one is a far less invasive change as I simply need to change the interface, rather than everywhere the interface is called. It may mean writing an adapter to manage parameters however my best-case scenario is significantly easier to manage and my worst-case scenario is no worse than the changes required if I was calling the service directly.

I am going to iterate into this model. As this is new to me I want to start simple and introduce complexity as I go.

The very first thing I should do is get a microservice running that I can call. Once that is working I will introduce the interface abstraction.

__main.go__
```
package main

import (
	"log"

	"go-micro.dev/v5"
)

func main() {
	// Create a new service
	service := micro.NewService(
		micro.Name("helloworld"),
		micro.Address(":8080"),
	)

	// Initialize the service
	service.Init()
	log.Printf("Service ready")

	// Start the service
	if err := service.Run(); err != nil {
		log.Fatal(err)
	}
}
```
![image](https://github.com/user-attachments/assets/35c6efa5-4dc5-4b52-8a55-3628c8589e74)
__Service is ready__

```
The code above defines a basic microservice. 

* micro.NewService() creates a new service with the name we supplied
* micro.Address() set our preferred port
* service.Init() initializes the service with our specified settings (of which we currently have none)
* service.Run() launches the service allowing it to be called

This is a great start, but has very limited value.