```go
func main() {
  fs := http.FileServer(http.Dir("./static/"))
  http.Handle("/static/", fs)
}
```

- The `FileServer` function takes a `FileSystem` as its parameter and returns a `Handler`: `func FileServer(root FileSystem) Handler`
- The `Dir` type implements the `FileSystem` interface. See [A Tour of Go > Interfaces](https://go.dev/tour/methods/9)