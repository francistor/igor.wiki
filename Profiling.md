## Enable profiling in the application

In `main.go`

```go
import "github.com/pkg/profile"

// Inside the main function
// To enable CPU profiling
defer profile.Start().Stop()

// To enable Block profiling
defer profile.Start(profile.BlockProfile).Stop()

// There are other profilers

```

The standard output will show the temporary file where the profile is being writen. In order to visualize it, install graphviz and use 

```bash
# Replace with the name of the file
go tool pprof -http :8080 /tmp/profile4152748743/block.pprof
```