The `curl` command can be used on pretty much any operation system to test web services and their response. The `-v` prints more verbose information including header information.

## GET Request
`curl -v localhost:8080/api/products`

## POST Request
`curl -v -H "Content-Type: application/json" -d "{\"name": ....}" localhost:8080/product`

## Formatting JSON response

`curl -v localhost:8080/api/products | <command>`

In Linux its possible to use `jq` command to do that.