# Módulo: Client

**Arquivo**: [client.go](../../client.go)  
**Última atualização**: 2025-12-12  
**Nível de Criticidade**: 🟡 Médio (Modificar com cuidado)

---

## 🎯 O Que É

O **Client** é o componente central do Surf. Ele gerencia requisições HTTP, middlewares, configurações de transporte (HTTP/1.1, HTTP/2, HTTP/3) e fornece métodos convenientes para fazer requisições.

**Equivalente Node.js**: `axios.create()` ou instância de `got`

---

## 📦 Principais Responsabilidades

1. **Gerenciar Requisições**: Métodos GET, POST, PUT, PATCH, DELETE, HEAD
2. **Middleware Pipeline**: Aplicar middlewares em ordem de prioridade
3. **Transporte HTTP**: HTTP/1.1, HTTP/2 ou HTTP/3 conforme configuração
4. **Cookies**: Gerenciar jar de cookies para sessões
5. **TLS Config**: Configuração TLS personalizada
6. **Connection Pooling**: Reutilizar conexões quando possível

---

## 🏗️ Estrutura

```go
type Client struct {
    cli       *http.Client           // Cliente HTTP padrão
    dialer    *net.Dialer            // Dialer para conexões
    builder   *Builder               // Builder associado
    transport http.RoundTripper      // HTTP/1.1, HTTP/2 ou HTTP/3
    tlsConfig *tls.Config            // Configuração TLS
    reqMWs    *middleware[*Request]  // Middlewares de requisição
    respMWs   *middleware[*Response] // Middlewares de resposta
    boundary  func() g.String        // Gerador de boundary para multipart
    mwMutex   sync.Mutex             // Mutex para thread-safety
}
```

---

## 🔧 API Principal

### Criar Cliente

```go
// Cliente básico
client := surf.NewClient()

// Cliente configurado
client := surf.NewClient().
    Builder().
    Timeout(10 * time.Second).
    Impersonate().Chrome().
    Session().
    Build()
```

### Métodos HTTP

```go
// GET
resp := client.Get("https://api.example.com/users").Do()

// POST
resp := client.Post("https://api.example.com/users", map[string]any{
    "name": "John",
    "email": "john@example.com",
}).Do()

// PUT
resp := client.Put("https://api.example.com/users/1", data).Do()

// PATCH
resp := client.Patch("https://api.example.com/users/1", data).Do()

// DELETE
resp := client.Delete("https://api.example.com/users/1").Do()

// HEAD
resp := client.Head("https://api.example.com").Do()
```

### Métodos Especiais

```go
// Upload de arquivo
resp := client.FileUpload(
    "https://api.example.com/upload",
    "file",           // Nome do campo
    "/path/to/file",  // Caminho do arquivo
).Do()

// Multipart form
data := g.NewMapOrd[g.String, g.String]()
data.Set("field1", "value1")
data.Set("field2", "value2")
resp := client.Multipart("https://api.example.com/form", data).Do()

// Raw HTTP request
rawRequest := "GET /path HTTP/1.1\r\nHost: example.com\r\n\r\n"
resp := client.Raw(rawRequest, "https").Do()
```

---

## 🔍 Métodos de Acesso

```go
// Obter cliente HTTP padrão
httpClient := client.GetClient()

// Obter dialer
dialer := client.GetDialer()

// Obter transport
transport := client.GetTransport()

// Obter TLS config
tlsConfig := client.GetTLSConfig()

// Obter builder (para reconfigurar)
builder := client.Builder()

// Fechar conexões ociosas
client.CloseIdleConnections()
```

---

## 🍪 Gerenciamento de Cookies

```go
// Client com sessão automática
client := surf.NewClient().Builder().Session().Build()

// Cookies são gerenciados automaticamente
client.Get("https://site.com/login").Do()  // Define cookies
client.Get("https://site.com/profile").Do() // Envia cookies

// Obter cookies
cookies := client.GetCookies("https://site.com")

// Definir cookies manualmente
client.SetCookies("https://site.com", []*http.Cookie{
    {Name: "session", Value: "abc123"},
})
```

---

## 🔄 Conversão para Standard Library

```go
// Criar cliente Surf com features avançadas
surfClient := surf.NewClient().
    Builder().
    Impersonate().Chrome().
    JA().Chrome142().
    Build()

// Converter para *http.Client padrão
stdClient := surfClient.Std()

// Usar com qualquer biblioteca Go que aceita *http.Client
awsConfig := aws.Config{HTTPClient: stdClient}
```

---

## ⚙️ Middlewares

```go
// Adicionar middleware de requisição
client.AddRequestMW(10, func(req *surf.Request) error {
    req.SetHeader("X-Custom", "value")
    return nil
})

// Adicionar middleware de resposta
client.AddResponseMW(10, func(resp *surf.Response) error {
    fmt.Println("Status:", resp.StatusCode)
    return nil
})
```

---

## 💡 Exemplos Práticos

### Cliente Básico

```go
client := surf.NewClient()
resp := client.Get("https://api.github.com").Do()

if resp.IsErr() {
    log.Fatal(resp.Err())
}
defer resp.Unwrap().Body.Close()

fmt.Println(resp.Unwrap().Body.String())
```

### Cliente com Autenticação

```go
client := surf.NewClient()

resp := client.
    Get("https://api.example.com/users").
    SetHeader("Authorization", "Bearer token123").
    Do()
```

### Cliente Impersonando Chrome

```go
client := surf.NewClient().
    Builder().
    Impersonate().Chrome().Windows().
    Session().
    Build()

resp := client.Get("https://protected-site.com").Do()
// Site vê requisição como se viesse do Chrome real
```

---

## 🧪 Testes

**Arquivo**: [tests/client_test.go](../../tests/client_test.go)

```bash
# Rodar testes
go test ./tests/client_test.go -v

# Com coverage
go test ./tests/client_test.go -cover
```

---

## ⚠️ Notas para IA

### Thread-Safety

- Client é thread-safe para uso concorrente
- `mwMutex` protege modificações de middlewares
- Não modifique middlewares após `Build()` - crie novo cliente

### Gotchas

1. **Sempre fechar Body**: `defer resp.Unwrap().Body.Close()`
2. **Verificar erro**: `if resp.IsErr()` antes de usar resposta
3. **Builder é imutável**: Cada método retorna novo builder
4. **Middlewares têm ordem**: Prioridade menor executa primeiro

### Performance

- Connection pooling é automático
- Use `Singleton()` para reutilizar mesma conexão
- `CloseIdleConnections()` para liberar recursos

---

## 🔗 Ver Também

- [Builder](builder.md) - Como configurar cliente
- [Request](request.md) - Objeto de requisição
- [Response](response.md) - Objeto de resposta
- [Middleware](middleware.md) - Sistema de middleware
