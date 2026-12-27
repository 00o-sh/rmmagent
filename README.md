### Tactical RMM Agent
https://github.com/amidaware/tacticalrmm

#### building the agent
```
env CGO_ENABLED=0 GOOS=<GOOS> GOARCH=<GOARCH> go build -ldflags "-s -w"
```

#### two versions
| Branch | Built with | Windows it runs on |
|---|---|---|
| `master` (current) | Go 1.26 | Windows 10, Server 2016 and newer |
| `compatible` | Go 1.20 | also Windows 7, 8, 8.1, Server 2008, 2012 and 2012 R2 |

Go 1.20 is the last Go release that runs on those older Windows versions. It no longer gets security fixes, so use `compatible` only where you need it. Make changes on `master` first, then bring them to `compatible`.
