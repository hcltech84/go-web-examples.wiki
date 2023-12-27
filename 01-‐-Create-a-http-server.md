```go
func main() {
  fs := http.FileServer(http.Dir("./static/"))
  http.Handle("/static/", fs)
}
```

- `func FileServer(root FileSystem) Handler`
- The `Dir` type implements the `FileSystem` interface. See [A Tour of Go > Interfaces](https://go.dev/tour/methods/9)

`Handle` vs `HandleFunc`:

```go
func Handle(s string, h Handler)
func HandleFunc(s string, h func (w http.ResponseWriter, r *http.Request))
```