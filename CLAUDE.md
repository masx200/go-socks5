# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with
code in this repository.

## Project Overview

This is a Go implementation of a SOCKS5 proxy server. The package provides a
configurable SOCKS5 server that supports authentication, custom DNS resolution,
and rule-based access control.

## Development Commands

### Building and Testing

```bash
# Run all tests
go test ./...

# Run tests with verbose output
go test -v ./...

# Run specific test file
go test -v ./socks5_test.go

# Run tests with coverage
go test -cover ./...

# Build the project
go build ./...

# Format code
go fmt ./...
```

### Dependencies

- Go 1.24.0+ (toolchain go1.24.7)
- golang.org/x/net v0.44.0

## Architecture Overview

### Core Components

1. **Server (`socks5.go`)**: Main SOCKS5 server implementation
   - Handles connection acceptance and protocol negotiation
   - Manages authentication, request processing, and proxying

2. **Authentication (`auth.go`, `credentials.go`)**: Authentication system
   - `Authenticator` interface for custom auth methods
   - Built-in: NoAuth and UserPass authentication
   - `CredentialStore` interface for credential management

3. **Request Handling (`request.go`)**: SOCKS5 request parsing and processing
   - Supports CONNECT, BIND, and ASSOCIATE commands
   - Address resolution and proxy connection establishment

4. **Name Resolution (`resolver.go`)**: Custom DNS resolution
   - `NameResolver` interface with `Resolve` and `LookupIP` methods
   - Built-in `DNSResolver` using system DNS

5. **Rules (`ruleset.go`)**: Access control and filtering
   - `RuleSet` interface for custom access rules
   - Built-in `PermitCommand` for command-based filtering

### Key Interfaces

```go
// Authentication
type Authenticator interface {
    Authenticate(reader io.Reader, writer io.Writer) (*AuthContext, error)
    GetCode() uint8
}

// Name Resolution
type NameResolver interface {
    Resolve(ctx context.Context, name string) (context.Context, net.IP, error)
    LookupIP(ctx context.Context, network, host string) ([]net.IP, error)
}

// Access Control
type RuleSet interface {
    Allow(ctx context.Context, req *Request) (context.Context, bool)
}

// Address Rewriting
type AddressRewriter interface {
    Rewrite(ctx context.Context, request *Request) (context.Context, *AddrSpec)
}
```

### Configuration

The `Config` struct in `socks5.go` is the main configuration object:

```go
type Config struct {
    AuthMethods []Authenticator
    Credentials CredentialStore
    Resolver NameResolver           // Defaults to DNSResolver
    Rules RuleSet                   // Defaults to PermitAll
    Rewriter AddressRewriter       // Defaults to NoRewrite
    BindIP net.IP
    Logger *log.Logger             // Defaults to stdout
    Dial func(ctx context.Context, network, addr string) (net.Conn, error)
}
```

### Request Flow

1. **Connection Accept**: Server accepts TCP connection
2. **Version Negotiation**: Client sends SOCKS version (must be 5)
3. **Authentication**: Client selects auth method, server authenticates
4. **Request Processing**: Client sends target address and command
5. **Rule Evaluation**: Server checks if request is allowed
6. **Address Resolution**: Server resolves target address using NameResolver
7. **Connection Establishment**: Server connects to target or returns bind info
8. **Proxying**: Data flows between client and target

## Important Implementation Details

- **Default Behavior**: If no auth methods are provided, defaults to NoAuth. If
  no resolver provided, uses DNSResolver. If no rules provided, uses PermitAll.
- **Concurrency**: Each connection is handled in a separate goroutine in
  `Serve()`
- **Error Handling**: Errors are logged using the configured logger before being
  returned
- **Context Support**: Uses `golang.org/x/net/context` throughout for
  cancellation and timeouts
- **Address Types**: Supports IPv4, IPv6, and FQDN address types in SOCKS5
  requests

## Testing

Test files follow the pattern `*_test.go` and cover:

- Unit tests for all major components
- Authentication testing
- Request parsing and validation
- Rule evaluation
- Name resolution

## Future Enhancements

The TODO list mentions missing support for:

- BIND command implementation
- ASSOCIATE command implementation
