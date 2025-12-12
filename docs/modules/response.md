# Módulo: Response

**Arquivo**: [response.go](../../response.go)  
**Última atualização**: 2025-12-12  
**Nível de Criticidade**: 🟢 Seguro (Pode modificar com testes)

---

## 🎯 O Que É

**Response** representa uma resposta HTTP com funcionalidades adicionais. Wrappeia `http.Response` padrão e adiciona acesso conveniente a headers, cookies, body, métricas de tempo e informações TLS.

**Equivalente Node.js**: Objeto `response` do Axios

---

## 🏗️ Estrutura

```go
type Response struct {
    *Client                      // Cliente embutido
    remoteAddr    net.Addr       // Endereço remoto do servidor
    URL           *url.URL       // URL final (após redirects)
    response      *http.Response // Response HTTP padrão
    Body          *Body          // Body com suporte a cache/compressão
    request       *Request       // Request que gerou esta response
    Headers       Headers        // Headers de resposta
    UserAgent     g.String       // User-Agent usado
    Proto         g.String       // Protocolo (HTTP/1.1, HTTP/2, HTTP/3)
    Cookies       Cookies        // Cookies da resposta
    Time          time.Duration  // Tempo total da requisição
    ContentLength int64          // Content-Length (-1 se não especificado)
    StatusCode    StatusCode     // Status code HTTP
    Attempts      int            // Número de tentativas (com retry)
}
```

---

## 🔧 API Principal

### Status Code

```go
resp := client.Get("https://api.example.com").Do().Unwrap()

// Como int
status := resp.StatusCode.Int()

// Verificações convenientes
if resp.StatusCode.IsSuccess() {      // 2xx
    fmt.Println("Success!")
}

if resp.StatusCode.IsRedirect() {     // 3xx
    fmt.Println("Redirect to:", resp.Location())
}

if resp.StatusCode.IsClientError() {  // 4xx
    fmt.Println("Client error")
}

if resp.StatusCode.IsServerError() {  // 5xx
    fmt.Println("Server error")
}

// Comparação direta
if resp.StatusCode == 200 {
    fmt.Println("OK")
}
```

### Headers

```go
resp := client.Get("https://api.example.com").Do().Unwrap()

// Header individual
contentType := resp.Headers.Get("Content-Type")
fmt.Println("Type:", contentType)

// Verificar existência
if resp.Headers.Has("X-Rate-Limit") {
    limit := resp.Headers.Get("X-Rate-Limit")
    fmt.Println("Rate limit:", limit)
}

// Iterar headers
for name, values := range resp.GetResponse().Header {
    fmt.Printf("%s: %v\n", name, values)
}
```

### Body

```go
resp := client.Get("https://api.example.com").Do().Unwrap()
defer resp.Body.Close() // SEMPRE fechar!

// Como string
text := resp.Body.String()
fmt.Println(text)

// Como bytes
data := resp.Body.Bytes()
fmt.Printf("Received %d bytes\n", len(data))

// Como JSON
var result map[string]any
if err := resp.Body.JSON(&result); err != nil {
    log.Fatal(err)
}
fmt.Println(result)

// Como XML
var result struct {
    Name string `xml:"name"`
}
if err := resp.Body.XML(&result); err != nil {
    log.Fatal(err)
}
```

### Cookies

```go
resp := client.Get("https://api.example.com").Do().Unwrap()

// Obter todos os cookies
cookies := resp.Cookies.All()
for _, cookie := range cookies {
    fmt.Printf("%s = %s\n", cookie.Name, cookie.Value)
}

// Obter cookie específico
sessionCookie := resp.Cookies.Get("session")
if sessionCookie != nil {
    fmt.Println("Session:", sessionCookie.Value)
}

// Definir cookies (para próximas requests)
resp.SetCookies("https://api.example.com", []*http.Cookie{
    {Name: "custom", Value: "value"},
})
```

---

## 📊 Métricas e Informações

### Tempo de Execução

```go
resp := client.Get("https://api.example.com").Do().Unwrap()

// Tempo total (incluindo retries)
fmt.Printf("Took: %v\n", resp.Time)

// Número de tentativas (se retry ativado)
fmt.Printf("Attempts: %d\n", resp.Attempts)
```

### Protocolo e Conexão

```go
resp := client.Get("https://api.example.com").Do().Unwrap()

// Protocolo usado
fmt.Println("Protocol:", resp.Proto) // HTTP/1.1, HTTP/2, HTTP/3

// Endereço remoto
fmt.Println("Server:", resp.RemoteAddress())

// URL final (após redirects)
fmt.Println("Final URL:", resp.URL)
```

### TLS Information

```go
resp := client.Get("https://api.example.com").Do().Unwrap()

// Dados TLS (se HTTPS)
tlsData := resp.TLSGrabber()
if tlsData != nil {
    fmt.Println("TLS Version:", tlsData.Version)
    fmt.Println("Cipher Suite:", tlsData.CipherSuite)
    fmt.Println("Server Name:", tlsData.ServerName)
    
    // Certificados
    for _, cert := range tlsData.PeerCertificates {
        fmt.Println("Cert Subject:", cert.Subject)
    }
}
```

---

## 💡 Exemplos Práticos

### Processar JSON API

```go
resp := client.Get("https://api.github.com/users/octocat").Do()

if resp.IsErr() {
    log.Fatal(resp.Err())
}
defer resp.Unwrap().Body.Close()

var user struct {
    Login     string `json:"login"`
    Name      string `json:"name"`
    Followers int    `json:"followers"`
}

if err := resp.Unwrap().Body.JSON(&user); err != nil {
    log.Fatal(err)
}

fmt.Printf("%s (%s) has %d followers\n", user.Name, user.Login, user.Followers)
```

### Download de Arquivo

```go
resp := client.Get("https://example.com/file.zip").Do()

if resp.IsErr() {
    log.Fatal(resp.Err())
}
defer resp.Unwrap().Body.Close()

// Salvar em arquivo
file, err := os.Create("downloaded.zip")
if err != nil {
    log.Fatal(err)
}
defer file.Close()

written, err := io.Copy(file, resp.Unwrap().Body)
if err != nil {
    log.Fatal(err)
}

fmt.Printf("Downloaded %d bytes\n", written)
```

### Verificar Rate Limiting

```go
resp := client.Get("https://api.github.com").Do().Unwrap()
defer resp.Body.Close()

if resp.Headers.Has("X-RateLimit-Remaining") {
    remaining := resp.Headers.Get("X-RateLimit-Remaining")
    reset := resp.Headers.Get("X-RateLimit-Reset")
    
    fmt.Printf("Rate limit: %s remaining, resets at %s\n", remaining, reset)
}
```

### Seguir Redirect Manual

```go
// Cliente sem redirect automático
client := surf.NewClient().Builder().NoRedirect().Build()

resp := client.Get("https://short.link/abc").Do().Unwrap()

if resp.StatusCode.IsRedirect() {
    location := resp.Location()
    fmt.Println("Redirects to:", location)
    
    // Seguir manualmente se quiser
    finalResp := client.Get(location).Do()
}
```

---

## 🔄 Body Caching

```go
// Ativar cache de body no builder
client := surf.NewClient().Builder().CacheBody().Build()

resp := client.Get("https://api.example.com").Do().Unwrap()
defer resp.Body.Close()

// Ler body múltiplas vezes (sem erro)
text1 := resp.Body.String()
text2 := resp.Body.String()
bytes := resp.Body.Bytes()

// Todos retornam mesma coisa (body em cache)
```

---

## ⚠️ Notas para IA

### SEMPRE Fechar Body

```go
// ❌ ERRADO - Memory leak!
resp := client.Get("url").Do().Unwrap()
text := resp.Body.String()

// ✅ CORRETO
resp := client.Get("url").Do().Unwrap()
defer resp.Body.Close()
text := resp.Body.String()
```

### Body.Close() é Idempotente

```go
// OK chamar múltiplas vezes
resp.Body.Close()
resp.Body.Close() // Não faz nada, não retorna erro
```

### Body Só Pode Ser Lido Uma Vez (Sem Cache)

```go
// Sem CacheBody()
resp := client.Get("url").Do().Unwrap()
defer resp.Body.Close()

text1 := resp.Body.String() // OK
text2 := resp.Body.String() // VAZIO! (body já foi consumido)

// Com CacheBody()
client := surf.NewClient().Builder().CacheBody().Build()
resp := client.Get("url").Do().Unwrap()
defer resp.Body.Close()

text1 := resp.Body.String() // OK
text2 := resp.Body.String() // OK (mesmo conteúdo)
```

### StatusCode Type

```go
// StatusCode é tipo customizado, não int diretamente
resp.StatusCode           // Tipo StatusCode
resp.StatusCode.Int()     // int

// Mas pode comparar diretamente
if resp.StatusCode == 200 { } // OK!
```

---

## 🧪 Testes

**Arquivo**: [tests/response_test.go](../../tests/response_test.go)

```bash
# Rodar testes
go test ./tests/response_test.go -v
```

---

## 🔗 Ver Também

- [Client](client.md) - Cliente HTTP
- [Request](request.md) - Objeto de requisição
- [Body](body.md) - Processamento de body
- [StatusCode](status.md) - Status codes HTTP
