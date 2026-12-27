### Tactical RMM Agent
https://github.com/amidaware/tacticalrmm

#### two versions
Both versions are built from the same code on `master`. Only the Go release and the module file differ.

| Version | Go | Module file | Windows it runs on |
|---|---|---|---|
| current | 1.26 | `go.mod` | Windows 10, Server 2016 and newer |
| compatible | 1.20 | `go.compatible.mod` | also Windows 7, 8, 8.1, Server 2008, 2012 and 2012 R2 |

Go 1.20 is the last Go release that runs on those older Windows versions. It no longer gets security fixes, so use the compatible version only where you need it.

#### building the agent
Current:
```
env CGO_ENABLED=0 GOOS=<GOOS> GOARCH=<GOARCH> go build -ldflags "-s -w"
```

Compatible:
```
env GOTOOLCHAIN=go1.20.14 CGO_ENABLED=0 GOOS=<GOOS> GOARCH=<GOARCH> go build -modfile=go.compatible.mod -ldflags "-s -w"
```

#### changing dependencies
Update both module files. In `go.compatible.mod`, keep `go 1.20` and pick versions that still allow it. Code has to build with both Go releases; CI checks each one.
