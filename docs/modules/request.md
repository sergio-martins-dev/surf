# Módulo: Request

**Arquivo**: [request.go](../../request.go)  
**Última atualização**: 2025-12-12  
**Nível de Criticidade**: 🟢 Seguro (Pode modificar com testes)

---

## 🎯 O Que É

**Request** representa uma requisição HTTP com funcionalidades adicionais do Surf. Wrappeia `http.Request` padrão e adiciona suporte para middlewares, retry, tracking de endereço remoto e error handling estruturado.

**Equivalente Node.js**: Objeto de config do Axios antes de enviar

---

## 🏗️ Estrutura

```go
type Request struct {
    request    *http.Request // Request HTTP padrão
    cli        *Client       // Cliente associado
    werr       *error        // Erro durante escrita/preparação
    err        error         // Erro geral
    remoteAddr net.Addr      // Endereço remoto do servidor
    body       io.ReadCloser // Body (para retry)
}
```

---

## 🔧 API Principal

### Executar Request

```go
// Do() executa a requisição e retorna Response
resp := client.Get("https://api.example.com").Do()

// Verificar erro
if resp.IsErr() {
    log.Fatal(resp.Err())
}
defer resp.Unwrap().Body.Close()
```

### Configurar Headers

```go
req := client.Get("https://api.example.com")

// Header individual
req.SetHeader("Authorization", "Bearer token")
req.SetHeader("Content-Type", "application/json")

// Múltiplos headers
headers := map[string]string{
    "X-API-Key": "key123",
    "Accept": "application/json",
}
req.SetHeaders(headers)

// Executar
resp := req.Do()
```

### Query Parameters

```go
// Adicionar query params
req := client.Get("https://api.example.com/search")
req.AddQueryParam("q", "golang")
req.AddQueryParam("limit", "10")

// URL final: https://api.example.com/search?q=golang&limit=10
resp := req.Do()
```

### Contexto e Cancelamento

```go
// Com timeout
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

resp := client.Get("https://api.example.com").
    WithContext(ctx).
    Do()

// Com cancelamento manual
ctx, cancel := context.WithCancel(context.Background())
go func() {
    time.Sleep(2 * time.Second)
    cancel() // Cancela após 2s
}()

resp := client.Get("https://api.example.com").
    WithContext(ctx).
    Do()
```

### Acesso ao Request Interno

```go
req := client.Get("https://api.example.com")

// Obter *http.Request padrão
httpReq := req.GetRequest()

// Modificar diretamente se necessário
httpReq.Header.Set("X-Custom", "value")

resp := req.Do()
```

---

## 💡 Exemplos Práticos

### GET com Query Params

```go
resp := client.
    Get("https://api.github.com/search/repositories").
    AddQueryParam("q", "language:go").
    AddQueryParam("sort", "stars").
    AddQueryParam("order", "desc").
    Do()

if resp.IsErr() {
    log.Fatal(resp.Err())
}
defer resp.Unwrap().Body.Close()

fmt.Println(resp.Unwrap().Body.String())
```

### POST com JSON

```go
data := map[string]any{
    "name": "John Doe",
    "email": "john@example.com",
    "age": 30,
}

resp := client.
    Post("https://api.example.com/users", data).
    SetHeader("Authorization", "Bearer token123").
    Do()

if resp.IsErr() {
    log.Fatal(resp.Err())
}
defer resp.Unwrap().Body.Close()

fmt.Println("Created:", resp.Unwrap().StatusCode)
```

### PUT com Autenticação

```go
updates := map[string]any{
    "name": "Jane Doe",
    "status": "active",
}

resp := client.
    Put("https://api.example.com/users/123", updates).
    SetHeader("Authorization", "Bearer token123").
    SetHeader("Content-Type", "application/json").
    Do()
```

### DELETE

```go
resp := client.
    Delete("https://api.example.com/users/123").
    SetHeader("Authorization", "Bearer token123").
    Do()

if resp.IsErr() {
    log.Fatal(resp.Err())
}

if resp.Unwrap().StatusCode.Int() == 204 {
    fmt.Println("Deleted successfully")
}
```

### Request com Timeout

```go
ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()

resp := client.
    Get("https://slow-api.example.com").
    WithContext(ctx).
    Do()

if resp.IsErr() {
    if errors.Is(resp.Err(), context.DeadlineExceeded) {
        fmt.Println("Request timed out")
    }
}
```

---

## 🔄 Retry Automático

Request suporta retry automático se configurado no Builder:

```go
// Configurar retry no cliente
client := surf.NewClient().
    Builder().
    Retry(3, []int{429, 500, 502, 503}, 2*time.Second).
    Build()

// Qualquer request deste cliente terá retry automático
resp := client.Get("https://api.example.com").Do()
// Se retornar 429 ou 5xx, tenta até 3 vezes com 2s de espera
```

**Como funciona**:
1. Request preserva body para poder tentar novamente
2. Se status code está em `retryCodes`, aguarda `retryWait`
3. Tenta novamente até `retryMax` vezes
4. Retorna última resposta (sucesso ou falha)

---

## 📊 Tracking

### Endereço Remoto

```go
resp := client.Get("https://api.example.com").Do()
if !resp.IsErr() {
    // Obter endereço do servidor que respondeu
    remoteAddr := resp.Unwrap().RemoteAddress()
    fmt.Println("Connected to:", remoteAddr)
}
```

### Número de Tentativas

```go
client := surf.NewClient().
    Builder().
    Retry(3, []int{500}, 1*time.Second).
    Build()

resp := client.Get("https://api.example.com").Do()
if !resp.IsErr() {
    fmt.Printf("Took %d attempts\n", resp.Unwrap().Attempts)
}
```

---

## ⚠️ Notas para IA

### Body Preservation

Request preserva body para permitir retry:
- Body é "drenado" (lido completamente) antes da primeira tentativa
- Cópia é mantida em memória
- A cada retry, body é "recriado" a partir da cópia
- Isso permite tentar novamente com mesmo body

### Error Handling

Request usa `g.Result[*Response]`:

```go
// Padrão Result (Option monad)
resp := client.Get("url").Do()

if resp.IsErr() {
    err := resp.Err()     // Obter erro
    return
}

response := resp.Unwrap() // Obter Response (panic se erro!)

// Ou com default
response := resp.UnwrapOrDefault() // Retorna zero value se erro
```

### Thread-Safety

Requests **NÃO** são thread-safe. Não compartilhe Request entre goroutines:

```go
// ❌ ERRADO
req := client.Get("url")
go func() { req.SetHeader("X", "1") }()
go func() { req.SetHeader("Y", "2") }()

// ✅ CORRETO - Criar request por goroutine
go func() {
    client.Get("url").SetHeader("X", "1").Do()
}()
go func() {
    client.Get("url").SetHeader("Y", "2").Do()
}()
```

---

## 🧪 Testes

**Arquivo**: [tests/request_test.go](../../tests/request_test.go)

```bash
# Rodar testes
go test ./tests/request_test.go -v
```

---

## 🔗 Ver Também

- [Client](client.md) - Cliente HTTP
- [Response](response.md) - Objeto de resposta
- [Builder](builder.md) - Configuração de retry
