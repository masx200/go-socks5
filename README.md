# go-socks5 [![Build Status](https://travis-ci.org/armon/go-socks5.png)](https://travis-ci.org/armon/go-socks5)

Provides the `socks5` package that implements a
[SOCKS5 server](http://en.wikipedia.org/wiki/SOCKS). SOCKS (Secure Sockets) is
used to route traffic between a client and server through an intermediate proxy
layer. This can be used to bypass firewalls or NATs.

## Recent Updates
- **格式化** - Code formatting improvements
- **Update request.go implementation** - Enhanced request handling implementation
- **feat(resolver): 添加LookupIP方法到NameResolver接口** - Added LookupIP method to NameResolver interface

# Feature

The package has the following features:

- "No Auth" mode
- User/Password authentication
- Support for the CONNECT command
- Rules to do granular filtering of commands
- Custom DNS resolution
- Unit tests

# TODO

The package still needs the following:

- Support for the BIND command
- Support for the ASSOCIATE command

# Example

Below is a simple example of usage

```go
// Create a SOCKS5 server
conf := &socks5.Config{}
server, err := socks5.New(conf)
if err != nil {
  panic(err)
}

// Create SOCKS5 proxy on localhost port 8000
if err := server.ListenAndServe("tcp", "127.0.0.1:8000"); err != nil {
  panic(err)
}
```

# NameResolver Usage

The `NameResolver` interface allows you to implement custom DNS resolution for your SOCKS5 proxy server.

## Interface Definition

```go
type NameResolver interface {
    Resolve(ctx context.Context, name string) (context.Context, net.IP, error)
    LookupIP(ctx context.Context, network, host string) ([]net.IP, error)
}
```

## Using Custom NameResolver

### Example: Custom DNS Resolver

```go
import (
    "context"
    "net"
    "golang.org/x/net/context"
)

// CustomResolver implements NameResolver interface
type CustomResolver struct{}

func (c CustomResolver) Resolve(ctx context.Context, name string) (context.Context, net.IP, error) {
    // Custom resolution logic
    addr, err := net.ResolveIPAddr("ip", name)
    if err != nil {
        return ctx, nil, err
    }
    return ctx, addr.IP, err
}

func (c CustomResolver) LookupIP(ctx context.Context, network, host string) ([]net.IP, error) {
    // Custom IP lookup logic
    return net.DefaultResolver.LookupIP(ctx, network, host)
}

// Usage with SOCKS5 server
func main() {
    conf := &socks5.Config{
        Resolver: CustomResolver{},
    }
    server, err := socks5.New(conf)
    if err != nil {
        panic(err)
    }
    
    if err := server.ListenAndServe("tcp", "127.0.0.1:8000"); err != nil {
        panic(err)
    }
}
```

### Using Default DNS Resolver

The built-in `DNSResolver` uses the system's default DNS resolver:

```go
conf := &socks5.Config{
    Resolver: &socks5.DNSResolver{},
}
```

The `DNSResolver` provides standard DNS resolution using Go's `net.DefaultResolver` for the `LookupIP` method and traditional IP address resolution for the `Resolve` method.
