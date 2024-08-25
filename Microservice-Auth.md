# Introduction
Both Auth-N and Auth-Z are important for production quality services. We might need endpoints to be publically available but that does not mean that the general public should be able to use it.

We will be using token-based authentication, this will be sent with any requests and the receiving service will need to verify its validity before proceeding

# Auth this way, talk this way
## Middleware
Any service which has privileged access requirements should be able to use our auth code. For this reason I will be adding it as its own `pkg`.

The normal flow is 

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

