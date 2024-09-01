# Introduction
Both Auth-N and Auth-Z are important for production quality services. We might need endpoints to be publically available but that does not mean that the general public should be able to use it.

We will be using token-based authentication; this will be sent with any requests and the receiving service will need to verify its validity before proceeding.

# Auth this way, talk this way
## Middleware
Any service which has privileged access requirements should be able to use our auth code. The normal flow is 

1. Calling service acquires an auth token
2. The auth token is sent in a request
3. The processing service validates the token
4. The processing service rejects the call or proceeds


For this flow to work we need to be able to inject our auth code into the program flow. We will do this by writing a middleware which validates the token, and either returns the target handler or an error. As this is a simple POC we are simply looking for the string "valid-token" however in a proper scenario we would likely have a separate function which might include decoding/decrypting the token and testing its attributes.

```
package main

import (
	"context"
	"errors"

	"go-micro.dev/v4/metadata"
	"go-micro.dev/v4/server"
)

func AuthMiddleware() server.HandlerWrapper {
	return func(h server.HandlerFunc) server.HandlerFunc {
		return func(ctx context.Context, req server.Request, rsp interface{}) error {
			// Extract the metadata from the context
			meta, ok := metadata.FromContext(ctx)
			if !ok {
				return errors.New("no auth meta-data found in request")
			}

			// Check if the token is present and valid
			token, ok := meta["Token"]
			if !ok || token != "valid-token" {
				return errors.New("invalid or missing auth token")
			}

			// Call the next handler
			return h(ctx, req, rsp)
		}
	}
}

```

We can now create a microservice that uses this middleware. The important thing is to `WrapHandler` the micro service as this will force our auth code to be run before any of the service endpoints can be used.

```
service := micro.NewService(
        micro.Name("hello"),
        micro.WrapHandler(AuthMiddleware()),
)
```

## Testing time

Our software now has several key components:

1. `auth/main.go`
  1. This is our secured service
  2. We used `WrapHandler(AuthMiddleware())` to test our token before any endpoints can be called
2. `auth/authMiddleware.go`
  1. This is our middleware which tests the token to ensure it is valid
  2. If the token is invalid it will return a failure message
  3. If the token is valid then it will return the next handler


In order to test this out we need a client which can make a call with either a token, an invalid token, or no token at all.

```
package main

import (
        "context"
        "fmt"
        "log"

        "go-micro.dev/v4"
        "go-micro.dev/v4/client"
        "go-micro.dev/v4/metadata"
)

type HelloRequest struct {
}

type HelloResponse struct {
}

func main() {
        service := micro.NewService(micro.Name("hello.client"))
        service.Init()

        // Create a context with metadata
        ctx := metadata.NewContext(context.Background(), map[string]string{
                "Token": "valid-token", // Normally, this would be a JWT token
        })

        req := client.NewRequest("hello", "Greeter.Hello", &HelloRequest{})
        rsp := &HelloResponse{}

        // Call the service
        if err := service.Client().Call(ctx, req, rsp); err != nil {
                log.Fatalf("Error calling hello service: %v", err)
        }

        fmt.Println("Successfully called hello service")
}
```

This enables synchronous communication between the two services. Note that the token is hardcoded; this will prove that we can indeed authenticate which is enough for my purposes at this stage.

