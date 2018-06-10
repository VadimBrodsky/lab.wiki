## Go Commands

- `go run` compile and run
- `go build` compiles the binary
- `go get <URL>` gets a package from the Internet
- `gofmt` format the source file according
- `goimports` manages the insertion and removal of import declarations

```go
go get golang.org/x/tools/cmd/goimports
```

## Main and Import

Package `main` defined a standard execution program, not a library. Within the `main` package the function `func main()` is also special its where execution of the program begins.

The `import` declaration must follow the `package` declaration. Must import only the package that are needed, missing or unnecessary packages will cause the program to not compile.


## Basic Syntax


### Comments
Comments begin with `//`, ignored by the compiler until the end of the line. By convention each package is described in a comment immediately preceding its package declaration, for a main package this comment is one or more complete sentences that describe the program as a whole

### Variable Declaration
A variable can be initialized as part of its declaration, if its not initialized it has an implicit zero value. Zero for numeric types, `""` for strings.
