# Give me fuel give me fire give me Microservice I desire
Lets add an HTTP handler to it so we can respond to requests.

```
	// Set up a route and handler
	http.HandleFunc("/hello", func(w http.ResponseWriter, r *http.Request) {
		params := r.URL.Query()
		name := "World"
		if params.Has("name") {
			name = params.Get("name")
		}
		fmt.Fprintln(w, "Hello,", name)

	})

	// Assign the handler to the service
	service.Handle("/", http.DefaultServeMux)
```

Now we can run the microservice using `go run main.go` and test it out.

![image](https://github.com/user-attachments/assets/e44adf9e-1d40-41a9-a88b-a38df0526c96)
![image](https://github.com/user-attachments/assets/19c30f77-4ed0-458c-84a2-4a86af705420)

## Service discovery
Service discovery is fundamental in the microservice pattern. This allows services in a distributed system to discover and communicate with each other. To dabble with this, I will create a simple server service and a client service that locates and connects with the server.

We will start with the server. We will 

* Define a struct with a Hello() method 
* Create a new service with the name serviceA
* Registers the service with Go-micro's default registry to enable its discoverability


```
package main

import (
	"context"
	"fmt"

	"go-micro.dev/v4"
)

type Greeter struct{}

func (g *Greeter) Hello(ctx context.Context, req *interface{}, rsp *interface{}) error {
	fmt.Println("Service A was called")
	return nil
}

func main() {
	// Create a new service
	service := micro.NewService(
		micro.Name("serviceA"),
	)

	// Initialize the service
	service.Init()

	// Register handler
	micro.RegisterHandler(service.Server(), new(Greeter))

	// Start the service
	if err := service.Run(); err != nil {
		fmt.Println(err)
	}
}

```

We now need a client which can call our service. We will 

* initialise a new service with the name serviceB
* call serverA's `Greeter.Hello()` method

```
package main

import (
        "context"
        "fmt"
        "log"

        "go-micro.dev/v4"
        "go-micro.dev/v4/client"
)

func main() {
        // Create a new service
        service := micro.NewService(micro.Name("serviceB"))
        service.Init()

        // Request message
        req := service.Client().NewRequest("serviceA", "Greeter.Hello", &map[string]interface{}{}, client.WithContentType("application/json"))
        rsp := &map[string]interface{}{}

        // Call the service
        if err := service.Client().Call(context.Background(), req, rsp); err != nil {
                log.Fatalf("Error calling service A: %v", err)
        }

        fmt.Println("Successfully called service A")
}
```

We are ready to test. We will run each service in its own terminal and the output will show the services communicating with each other

```
go run service-desc/main.go
```

```
go run service-desc/client/main.go
```
