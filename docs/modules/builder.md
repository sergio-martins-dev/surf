# Módulo: Builder

**Arquivo**: [builder.go](../../builder.go)  
**Última atualização**: 2025-12-12  
**Nível de Criticidade**: 🟡 Médio (Modificar com cuidado)

---

## 🎯 O Que É

O **Builder** implementa o padrão Builder para configurar clientes HTTP de forma fluente e intuitiva. Permite configurar timeout, proxy, retry, HTTP/2, HTTP/3, impersonation e muito mais.

**Equivalente Node.js**: Objeto de configuração do Axios

```javascript
// Node.js
const client = axios.create({
    timeout: 5000,
    baseURL: '...',
    headers: {...}
});
```

```go
// Go Surf
client := surf.NewClient().
    Builder().
    Timeout(5 * time.Second).
    SetHeaders(headers).
    Build()
```

---

## 🏗️ Estrutura

```go
type Builder struct {
    cli                      *Client
    proxy                    any
    checkRedirect            func(*http.Request, []*http.Request) error
    http2settings            *HTTP2Settings
    http3settings            *HTTP3Settings
    retryCodes               g.Slice[int]
    cliMWs                   *middleware[*Client]
    retryWait                time.Duration
    retryMax                 int
    maxRedirects             int
    forceHTTP1               bool
    cacheBody                bool
    followOnlyHostRedirects  bool
    forwardHeadersOnRedirect bool
    ja                       bool
    singleton                bool
    browser                  browser
    http3                    bool
}
```

---

## 🔧 Configurações Disponíveis

### Timeout

```go
// Timeout de 10 segundos
client := surf.NewClient().
    Builder().
    Timeout(10 * time.Second).
    Build()
```

### Proxy

```go
// Proxy estático
client := surf.NewClient().
    Builder().
    Proxy("http://proxy:8080").
    Build()

// Proxy dinâmico (rotação)
proxies := []string{"http://proxy1:8080", "http://proxy2:8080"}
client := surf.NewClient().
    Builder().
    Proxy(func() string {
        return proxies[rand.Intn(len(proxies))]
    }).
    Build()
```

### Retry com Backoff

```go
// 3 tentativas, códigos 429 e 5xx, 2s de espera
client := surf.NewClient().
    Builder().
    Retry(3, []int{429, 500, 502, 503}, 2*time.Second).
    Build()
```

### Redirects

```go
// Máximo de 5 redirects
client := surf.NewClient().
    Builder().
    MaxRedirects(5).
    Build()

// Seguir apenas redirects do mesmo host
client := surf.NewClient().
    Builder().
    FollowOnlyHostRedirects().
    Build()

// Não seguir redirects
client := surf.NewClient().
    Builder().
    NoRedirect().
    Build()
```

### Headers

```go
headers := g.NewMapOrd[g.String, g.String]()
headers.Set("User-Agent", "MyApp/1.0")
headers.Set("Accept", "application/json")

client := surf.NewClient().
    Builder().
    SetHeaders(headers).
    Build()
```

### HTTP/2 Settings

```go
client := surf.NewClient().
    Builder().
    HTTP2Settings().
        HeaderTableSize(65536).
        InitialWindowSize(6291456).
        MaxHeaderListSize(262144).
        Set().
    Build()
```

### HTTP/3 (QUIC)

```go
// HTTP/3 com fingerprint do Chrome
client := surf.NewClient().
    Builder().
    HTTP3Settings().
        Chrome().
        Set().
    Build()

// HTTP/3 com fingerprint do Firefox
client := surf.NewClient().
    Builder().
    HTTP3Settings().
        Firefox().
        Set().
    Build()
```

### Impersonation

```go
// Impersonar Chrome no Windows
client := surf.NewClient().
    Builder().
    Impersonate().Chrome().Windows().
    Build()

// Impersonar Firefox no Linux
client := surf.NewClient().
    Builder().
    Impersonate().Firefox().Linux().
    Build()
```

### JA3/JA4 TLS Fingerprinting

```go
// JA3 do Chrome 142
client := surf.NewClient().
    Builder().
    JA().Chrome142().
    Build()

// JA3 customizado
client := surf.NewClient().
    Builder().
    JA().SetHelloID(utls.HelloChrome_Auto).
    Build()
```

### Session (Cookies)

```go
// Gerenciamento automático de cookies
client := surf.NewClient().
    Builder().
    Session().
    Build()
```

### Singleton (Reutilizar Cliente)

```go
// Para JA3/Impersonate, use singleton para reutilizar conexões
client := surf.NewClient().
    Builder().
    Singleton().
    Impersonate().Chrome().
    Build()
```

### Middlewares

```go
// Middleware de requisição
client := surf.NewClient().
    Builder().
    With(func(req *surf.Request) error {
        req.SetHeader("X-Request-ID", uuid.New().String())
        return nil
    }, 10). // Prioridade 10
    Build()

// Middleware de resposta
client := surf.NewClient().
    Builder().
    With(func(resp *surf.Response) error {
        fmt.Println("Took:", resp.Time)
        return nil
    }, 10).
    Build()

// Middleware de cliente (configuração)
client := surf.NewClient().
    Builder().
    With(func(c *surf.Client) error {
        // Configurar cliente
        return nil
    }, 10).
    Build()
```

---

## 🎯 Padrões Comuns

### Cliente Completo para Web Scraping

```go
client := surf.NewClient().
    Builder().
    Timeout(30 * time.Second).
    Proxy("http://proxy:8080").
    Retry(3, []int{429, 503}, 2*time.Second).
    Impersonate().Chrome().Windows().
    Session().
    Singleton().
    MaxRedirects(5).
    Build()
```

### Cliente para APIs

```go
client := surf.NewClient().
    Builder().
    Timeout(10 * time.Second).
    Retry(3, []int{429, 500, 502, 503}, 1*time.Second).
    Session().
    Build()
```

### Cliente com Logging

```go
client := surf.NewClient().
    Builder().
    With(func(req *surf.Request) error {
        log.Printf("→ %s %s", req.GetRequest().Method, req.GetRequest().URL)
        return nil
    }, 5).
    With(func(resp *surf.Response) error {
        log.Printf("← %d in %v", resp.StatusCode, resp.Time)
        return nil
    }, 5).
    Build()
```

---

## 🧪 Exemplos

### Exemplo: Cliente Anti-Bot

```go
package main

import (
    "github.com/enetx/surf"
    "time"
)

func main() {
    client := surf.NewClient().
        Builder().
        Impersonate().Chrome().Windows().
        Session().
        Singleton().
        Retry(3, []int{429}, 5*time.Second).
        Build()
    
    resp := client.Get("https://protected-site.com").Do()
    // Site vê como Chrome real, com sessão e retry automático
}
```

---

## ⚠️ Notas para IA

### Ordem de Execução

A ordem no `Build()` é importante:

1. HTTP/3 settings (se ativado)
2. Client middlewares (em ordem de prioridade)
3. Retorna cliente configurado

### Imutabilidade

Builder é **imutável** - cada método retorna novo builder:

```go
// ❌ ERRADO
builder := surf.NewClient().Builder()
builder.Timeout(5 * time.Second)
builder.Proxy("...")
client := builder.Build()

// ✅ CORRETO
client := surf.NewClient().
    Builder().
    Timeout(5 * time.Second).
    Proxy("...").
    Build()
```

### Singleton vs Normal

- **Normal**: Cria nova conexão a cada request (ou usa pool)
- **Singleton**: Reutiliza mesma conexão
- **Use Singleton com**: JA3, Impersonate, HTTP/3
- **Não use Singleton com**: Proxies rotativos

### HTTP/3 Auto-Detection

Se usar `Impersonate().Chrome()` ou `.Firefox()`, HTTP/3 é ativado automaticamente com fingerprint correto.

---

## 🔗 Ver Também

- [Client](client.md) - Cliente HTTP
- [Impersonate](impersonate.md) - Browser impersonation
- [HTTP2](http2.md) - Configuração HTTP/2
- [HTTP3](http3.md) - Configuração HTTP/3
- [JA Fingerprinting](ja-fingerprinting.md) - TLS fingerprinting
