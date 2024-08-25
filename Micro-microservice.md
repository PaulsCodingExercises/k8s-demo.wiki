# Introduction
I am creating a simple hello world microservice. I intend for this to be 2 services; one that serves the front end and another which returns the text "hello world". I will write this in golang and use gRPC for communication. 


# Getting started
## Setting up my dev environment
In order to start developing, I need to have a development environment. The requisites are - 

1. Golang dev binaries - You can get this from [here](https://go.dev/dl/)
2. An IDE - I love [VS Code](https://code.visualstudio.com/download)

Go offer a quick [getting started](https://go.dev/doc/tutorial/getting-started) guide which will help you get set up and print your first line. I followed this to get set up and ready for building out a microservice.

## Initialising my project
I need to set up the Go project so I can start developing. We will almost certainly end up using external packages, and this requires tracking through us of a `go.mod` file.

```
go mod init github.com/microservice-helloworld
```

## Print something to show we're up and running
I want to make sure that I can run a simple program. As simple as the steps have been so far, this will show me that I've set things up correctly!

I created a new file called "helloworld.go" and gave it the content 
```
package main

import "fmt"

func main() {
    fmt.Println("Hello Paul! I am alive")
}
```

This code has set up a few key things:
* package has been set to main. Package is a way of grouping functions together
* import `fmt` has imported the fmt library, which I am then using to print to console
Entering `go run .` into the terminal should run our minimal program

## Using an external package
Now I am going to call a function in an external module.

1. Go to [pkg.go.dev](https://pkg.go.dev/) and search for your package (eg rsc)
2. In the documentation (1) section, under index, there is a list of the callable functions (2)
3. At the top of the page we can see that it is included in the rsc.io package (3)

![image](https://github.com/user-attachments/assets/68c55e22-cb20-4b24-b81e-faab2a18f425)

We are going to implement this in our code by importing the package and then calling the `quote.Go()` function

```
package main

import "fmt"

import "rsc.io/quote"

func main() {
    fmt.Println(quote.Go())
}
```

I then had to import the package using `go get rsc.io/quote` so it could run. Further reading shows me that `go mod tidy` would have done the same thing, as well as prettying up `go.mod` and is probably the preferred option.

