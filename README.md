# go-socks5 [![Build Status](https://travis-ci.org/armon/go-socks5.png)](https://travis-ci.org/armon/go-socks5)

## 项目简介

go-socks5 是一个用 Go 语言实现的 SOCKS5 代理服务器库。它提供了完整的 SOCKS5
协议支持，使您能够轻松构建功能强大的代理服务器。

SOCKS5 是一种网络代理协议，位于 OSI
模型的会话层，允许客户端通过代理服务器与目标服务器建立连接。与 HTTP
代理不同，SOCKS5 代理可以处理任何类型的网络流量，包括 TCP 和
UDP，使其成为网络穿透、隐私保护和流量路由的理想选择。

### 核心特性

- **完整的 SOCKS5 协议支持** - 支持 SOCKS5 协议的所有核心功能
- **多种认证方式** - 支持无认证和用户名/密码认证
- **自定义 DNS 解析** - 通过 NameResolver 接口实现灵活的域名解析
- **访问控制规则** - 通过 RuleSet 接口实现细粒度的访问控制
- **地址重写功能** - 支持透明的地址重写
- **高并发处理** - 基于 Go 协程的高性能并发处理
- **完整的单元测试** - 提供全面的测试覆盖

### 应用场景

- **网络穿透** - 绕过防火墙和 NAT 限制
- **隐私保护** - 隐藏真实 IP 地址
- **流量路由** - 实现复杂的网络路由策略
- **开发调试** - 网络请求的调试和监控
- **负载均衡** - 作为反向代理实现负载分配

## 最近更新

- **格式化** - 代码格式化改进
- **Update request.go implementation** - 增强请求处理实现
- **feat(resolver): 添加LookupIP方法到NameResolver接口** -
  为NameResolver接口添加LookupIP方法

## 功能特性

### 支持的协议功能

- **无认证模式** - 支持无需身份验证的连接
- **用户名/密码认证** - 基于用户名和密码的身份验证
- **CONNECT 命令** - 支持 TCP 连接代理
- **BIND 命令** - 支持反向连接（待实现）
- **ASSOCIATE 命令** - 支持 UDP 关联（待实现）

### 扩展功能

- **自定义 DNS 解析** - 通过 NameResolver 接口实现灵活的域名解析策略
- **访问控制规则** - 通过 RuleSet 接口实现细粒度的访问控制
- **地址重写** - 支持透明的地址重写和转换
- **自定义拨号** - 支持自定义网络拨号函数
- **灵活配置** - 提供丰富的配置选项

## 待开发功能

- **BIND 命令支持** - 完整的反向连接实现
- **ASSOCIATE 命令支持** - UDP 代理功能实现

## 使用示例

### 基础用法

以下是最简单的使用示例：

```go
package main

import (
    "log"
    
    "gitee.com/masx200/go-socks5"
)

func main() {
    // 创建 SOCKS5 服务器配置
    conf := &socks5.Config{}
    
    // 创建服务器实例
    server, err := socks5.New(conf)
    if err != nil {
        log.Fatalf("Failed to create SOCKS5 server: %v", err)
    }

    // 在本地端口 8000 启动 SOCKS5 代理
    if err := server.ListenAndServe("tcp", "127.0.0.1:8000"); err != nil {
        log.Fatalf("Failed to start server: %v", err)
    }
}
```

### 带认证的服务器

```go
package main

import (
    "log"
    
    "gitee.com/masx200/go-socks5"
)

func main() {
    // 创建认证配置
    cred := socks5.StaticCredentials{
        "username1": "password1",
        "username2": "password2",
    }
    
    // 创建带认证的服务器配置
    conf := &socks5.Config{
        Credentials: cred,
    }
    
    server, err := socks5.New(conf)
    if err != nil {
        log.Fatalf("Failed to create SOCKS5 server: %v", err)
    }

    // 启动服务器
    if err := server.ListenAndServe("tcp", "0.0.0.0:1080"); err != nil {
        log.Fatalf("Failed to start server: %v", err)
    }
}
```

### 带访问控制的服务器

```go
package main

import (
    "context"
    "log"
    "regexp"
    
    "gitee.com/masx200/go-socks5"
)

// 自定义规则集：只允许访问特定域名
type DomainFilter struct {
    allowedDomains map[string]bool
}

func (d *DomainFilter) Allow(ctx context.Context, req *socks5.Request) (context.Context, bool) {
    if req.DestAddr.FQDN != "" {
        return ctx, d.allowedDomains[req.DestAddr.FQDN]
    }
    return ctx, true // 允许所有 IP 地址
}

func main() {
    // 创建域名过滤器
    filter := &DomainFilter{
        allowedDomains: map[string]bool{
            "example.com":  true,
            "github.com":   true,
            "golang.org":   true,
        },
    }
    
    conf := &socks5.Config{
        Rules: filter,
    }
    
    server, err := socks5.New(conf)
    if err != nil {
        log.Fatalf("Failed to create SOCKS5 server: %v", err)
    }

    // 启动服务器
    if err := server.ListenAndServe("tcp", "0.0.0.0:1080"); err != nil {
        log.Fatalf("Failed to start server: %v", err)
    }
}
```

## NameResolver 使用指南

`NameResolver` 接口允许您为 SOCKS5 代理服务器实现自定义的 DNS
解析功能。这对于需要特殊域名解析策略、DNS
缓存或其他自定义解析逻辑的场景非常有用。

### 接口定义

```go
type NameResolver interface {
    Resolve(ctx context.Context, name string) (context.Context, net.IP, error)
    LookupIP(ctx context.Context, network, host string) ([]net.IP, error)
}
```

### 方法说明

- **Resolve(ctx, name)**: 将域名解析为 IP 地址，主要用于传统的域名解析
- **LookupIP(ctx, network, host)**:
  根据网络类型（"tcp"、"udp"、"ip"等）查找主机的所有 IP 地址

### 自定义 NameResolver 示例

#### 1. 带缓存的 DNS 解析器

```go
package main

import (
    "context"
    "net"
    "sync"
    "time"
    
    "gitee.com/masx200/go-socks5"
)

// CachedResolver 实现带缓存的 DNS 解析器
type CachedResolver struct {
    cache map[string]cacheEntry
    mu    sync.RWMutex
    ttl   time.Duration
}

type cacheEntry struct {
    ips      []net.IP
    deadline time.Time
}

func NewCachedResolver(ttl time.Duration) *CachedResolver {
    return &CachedResolver{
        cache: make(map[string]cacheEntry),
        ttl:   ttl,
    }
}

func (c *CachedResolver) Resolve(ctx context.Context, name string) (context.Context, net.IP, error) {
    addr, err := net.ResolveIPAddr("ip", name)
    if err != nil {
        return ctx, nil, err
    }
    return ctx, addr.IP, nil
}

func (c *CachedResolver) LookupIP(ctx context.Context, network, host string) ([]net.IP, error) {
    c.mu.RLock()
    if entry, found := c.cache[host]; found && time.Now().Before(entry.deadline) {
        c.mu.RUnlock()
        return entry.ips, nil
    }
    c.mu.RUnlock()

    // 缓存过期或不存在，进行新的查询
    ips, err := net.DefaultResolver.LookupIP(ctx, network, host)
    if err != nil {
        return nil, err
    }

    // 更新缓存
    c.mu.Lock()
    c.cache[host] = cacheEntry{
        ips:      ips,
        deadline: time.Now().Add(c.ttl),
    }
    c.mu.Unlock()

    return ips, nil
}

func main() {
    // 创建带 5 分钟缓存的解析器
    resolver := NewCachedResolver(5 * time.Minute)
    
    conf := &socks5.Config{
        Resolver: resolver,
    }
    
    server, err := socks5.New(conf)
    if err != nil {
        panic(err)
    }
    
    // 启动服务器
    if err := server.ListenAndServe("tcp", "0.0.0.0:1080"); err != nil {
        panic(err)
    }
}
```

#### 2. 域名过滤解析器

```go
package main

import (
    "context"
    "net"
    "strings"
    
    "gitee.com/masx200/go-socks5"
)

// FilteredResolver 实现域名过滤的 DNS 解析器
type FilteredResolver struct {
    blockedDomains map[string]bool
    defaultResolver NameResolver
}

func NewFilteredResolver(blocked []string) *FilteredResolver {
    blockedMap := make(map[string]bool)
    for _, domain := range blocked {
        blockedMap[strings.ToLower(domain)] = true
    }
    
    return &FilteredResolver{
        blockedDomains: blockedMap,
        defaultResolver: &socks5.DNSResolver{},
    }
}

func (f *FilteredResolver) isBlocked(host string) bool {
    // 检查域名及其父域名是否被阻止
    parts := strings.Split(host, ".")
    for i := 0; i < len(parts); i++ {
        domain := strings.Join(parts[i:], ".")
        if f.blockedDomains[strings.ToLower(domain)] {
            return true
        }
    }
    return false
}

func (f *FilteredResolver) Resolve(ctx context.Context, name string) (context.Context, net.IP, error) {
    if f.isBlocked(name) {
        return ctx, nil, net.UnknownNetworkError("domain blocked")
    }
    return f.defaultResolver.Resolve(ctx, name)
}

func (f *FilteredResolver) LookupIP(ctx context.Context, network, host string) ([]net.IP, error) {
    if f.isBlocked(host) {
        return nil, net.UnknownNetworkError("domain blocked")
    }
    return f.defaultResolver.LookupIP(ctx, network, host)
}

func main() {
    // 创建阻止特定域名的解析器
    blockedDomains := []string{
        "malicious.com",
        "ads.example.com",
    }
    
    resolver := NewFilteredResolver(blockedDomains)
    
    conf := &socks5.Config{
        Resolver: resolver,
    }
    
    server, err := socks5.New(conf)
    if err != nil {
        panic(err)
    }
    
    // 启动服务器
    if err := server.ListenAndServe("tcp", "0.0.0.0:1080"); err != nil {
        panic(err)
    }
}
```

### 使用默认 DNS 解析器

内置的 `DNSResolver` 使用系统默认的 DNS 解析器：

```go
conf := &socks5.Config{
    Resolver: &socks5.DNSResolver{},
}
```

`DNSResolver` 为 `LookupIP` 方法使用 Go 的 `net.DefaultResolver`，为 `Resolve`
方法使用传统的 IP 地址解析。
