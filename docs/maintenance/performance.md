# Maintenance: Performance

**Última atualização**: 2025-12-12  
**Objetivo**: Otimização e considerações de performance

---

## 🎯 Performance Overview

Surf é projetado para **alta performance** com:
- Connection pooling automático
- HTTP/2 multiplexing
- HTTP/3 QUIC (0-RTT)
- Compressão automática
- Reuso de conexões

**Equivalente Node.js**: axios + keep-alive agent + http2

---

## ⚡ Benchmarks

### Comparação com net/http

```bash
# Rodar benchmarks
go test -bench=. -benchmem

# Exemplo de resultado:
# BenchmarkSurf-8      1000   1234567 ns/op   4096 B/op   10 allocs/op
# BenchmarkNetHTTP-8    800   1456789 ns/op   5120 B/op   15 allocs/op
```

### Métricas Típicas

| Operação | Tempo | Alocações |
|----------|-------|-----------|
| GET simples | ~50-100ms | ~4KB |
| POST com JSON | ~60-120ms | ~6KB |
| HTTP/2 request | ~30-80ms | ~3KB |
| HTTP/3 request | ~20-60ms | ~3KB |

---

## 🚀 Otimizações Built-in

### 1. Connection Pooling

**O que é**: Reutilizar conexões TCP ao invés de criar novas

```go
// ✅ Automático no Surf
client := surf.NewClient()

// Faz 100 requests reutilizando conexões
for i := 0; i < 100; i++ {
    client.Get("https://api.example.com").Do()
}
// Mesma conexão TCP reutilizada
```

**Equivalente Node.js**:
```javascript
const axios = require('axios');
const http = require('http');

const agent = new http.Agent({ keepAlive: true });
const client = axios.create({ httpAgent: agent });
```

### 2. HTTP/2 Multiplexing

**O que é**: Múltiplos requests em uma conexão

```go
// HTTP/2 automático quando disponível
client := surf.NewClient().Builder().HTTP2().Build()

// Múltiplos requests na mesma conexão
resp1 := client.Get("https://example.com/1").Do()
resp2 := client.Get("https://example.com/2").Do()
resp3 := client.Get("https://example.com/3").Do()
```

**Vantagem**: Reduz latência e overhead de conexões

### 3. Compression

**O que é**: Reduz tamanho dos dados transferidos

```go
// Automático - aceita brotli, gzip, deflate, zstd
client := surf.NewClient()
resp := client.Get("https://api.example.com").Do()

// Se servidor responder com Content-Encoding: br
// Body é automaticamente descomprimido
```

**Economia**: 60-80% de redução de banda

### 4. DNS Caching

**O que é**: Cache de DNS lookups

```go
// DNS over TLS com cache
client := surf.NewClient().
    Builder().
    DNSOverTLS("1.1.1.1", "cloudflare-dns.com").
    Build()
```

**Vantagem**: Evita lookup repetido para mesmo host

---

## 📊 Profiling

### CPU Profiling

```bash
# Gerar profile
go test -cpuprofile=cpu.prof -bench=BenchmarkGet

# Analisar
go tool pprof cpu.prof

# No pprof:
(pprof) top 10        # Top 10 funções
(pprof) list FuncName # Ver código
(pprof) web           # Visualizar grafo
```

### Memory Profiling

```bash
# Gerar profile
go test -memprofile=mem.prof -bench=BenchmarkGet

# Analisar
go tool pprof mem.prof

# No pprof:
(pprof) top 10
(pprof) list FuncName
```

### Heap Analysis

```bash
# Heap snapshot
go test -memprofile=heap.prof
go tool pprof -alloc_space heap.prof  # Total alocado
go tool pprof -inuse_space heap.prof  # Em uso agora
```

---

## 🔧 Otimizações Manuais

### 1. Limitar Concorrência

```go
// ❌ RUIM: Muitas goroutines simultâneas
for i := 0; i < 10000; i++ {
    go func() {
        client.Get(url).Do()
    }()
}

// ✅ BOM: Limitar concorrência
semaphore := make(chan struct{}, 50) // Max 50 simultâneas

for i := 0; i < 10000; i++ {
    semaphore <- struct{}{} // Acquire
    
    go func() {
        defer func() { <-semaphore }() // Release
        client.Get(url).Do()
    }()
}
```

**Ver**: [examples/limiter.go](../../examples/limiter.go)

### 2. Reuso de Buffers

```go
// ✅ Pool de buffers
var bufferPool = sync.Pool{
    New: func() interface{} {
        return new(bytes.Buffer)
    },
}

// Usar
buf := bufferPool.Get().(*bytes.Buffer)
defer bufferPool.Put(buf)
buf.Reset()

// Usar buffer...
```

### 3. Batch Requests

```go
// ❌ RUIM: Sequential
for _, url := range urls {
    client.Get(url).Do() // Espera cada um
}

// ✅ BOM: Paralelo com limite
var wg sync.WaitGroup
sem := make(chan struct{}, 10) // Max 10 simultâneas

for _, url := range urls {
    wg.Add(1)
    sem <- struct{}{}
    
    go func(u string) {
        defer wg.Done()
        defer func() { <-sem }()
        
        client.Get(u).Do()
    }(url)
}

wg.Wait()
```

### 4. Context com Timeout

```go
// Evitar requests pendurados
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()

req := client.Get(url)
req.SetContext(ctx)
resp := req.Do()
```

### 5. Response Body Management

```go
// ❌ RUIM: Carregar tudo na memória
resp := client.Get(largeFileURL).Do()
data := resp.Unwrap().Body.Bytes() // Todo arquivo na memória!

// ✅ BOM: Stream para arquivo
resp := client.Get(largeFileURL).Do()
file, _ := os.Create("output.bin")
defer file.Close()

io.Copy(file, resp.Unwrap().Body.ToReader())
```

---

## 📉 Anti-Patterns (Evitar)

### ❌ 1. Criar Client por Request

```go
// ❌ MUITO RUIM
for i := 0; i < 100; i++ {
    client := surf.NewClient() // Novo client a cada vez!
    client.Get(url).Do()
}

// ✅ BOM
client := surf.NewClient()
for i := 0; i < 100; i++ {
    client.Get(url).Do() // Reutiliza client
}
```

**Impacto**: 10x mais lento, muito mais alocações

### ❌ 2. Não Ler Response Body

```go
// ❌ RUIM
resp := client.Get(url).Do()
// Não lê body = conexão não liberada

// ✅ BOM
resp := client.Get(url).Do()
_ = resp.Unwrap().Body.String() // Ou ToReader() e ler
```

### ❌ 3. Goroutines sem Limite

```go
// ❌ RUIM: 10000 goroutines simultâneas
for i := 0; i < 10000; i++ {
    go client.Get(url).Do()
}

// ✅ BOM: Usar semaphore ou worker pool
```

### ❌ 4. Timeouts Muito Curtos

```go
// ❌ RUIM
Builder().Timeout(100 * time.Millisecond) // Muito curto!

// ✅ BOM
Builder().Timeout(30 * time.Second) // Razoável
```

---

## 🎯 Best Practices

### ✅ 1. Reuso de Client

```go
// Client único para aplicação
var httpClient = surf.NewClient()

func makeRequest(url string) {
    httpClient.Get(url).Do()
}
```

### ✅ 2. Worker Pool Pattern

```go
type Job struct {
    URL string
}

func worker(id int, jobs <-chan Job, results chan<- Result) {
    client := surf.NewClient()
    
    for job := range jobs {
        resp := client.Get(job.URL).Do()
        results <- Result{/* ... */}
    }
}

// Criar workers
jobs := make(chan Job, 100)
results := make(chan Result, 100)

for w := 1; w <= 10; w++ {
    go worker(w, jobs, results)
}

// Enviar jobs
for _, url := range urls {
    jobs <- Job{URL: url}
}
close(jobs)
```

### ✅ 3. Timeout Apropriado

```go
// Por tipo de request
client := surf.NewClient().Builder()

// API rápida
.Timeout(5 * time.Second)

// Upload/download
.Timeout(5 * time.Minute)

// Background job
.Timeout(30 * time.Minute)
```

### ✅ 4. Retry com Backoff

```go
client := surf.NewClient().
    Builder().
    Retry(
        3,                        // 3 tentativas
        []int{500, 502, 503},     // Status codes
        2 * time.Second,          // Delay
    ).
    Build()
```

---

## 📊 Monitoring

### Métricas para Coletar

```go
type Metrics struct {
    TotalRequests   int64
    SuccessRequests int64
    FailedRequests  int64
    TotalTime       time.Duration
    AvgTime         time.Duration
    mu              sync.Mutex
}

func (m *Metrics) Record(resp *surf.Response) {
    m.mu.Lock()
    defer m.mu.Unlock()
    
    m.TotalRequests++
    m.TotalTime += resp.Time
    
    if resp.StatusCode.IsSuccess() {
        m.SuccessRequests++
    } else {
        m.FailedRequests++
    }
    
    m.AvgTime = time.Duration(int64(m.TotalTime) / m.TotalRequests)
}
```

### Alertas

Monitorar:
- **Latência média** > 1s
- **Taxa de erro** > 5%
- **Timeouts** > 2%
- **Memory usage** crescente (leak?)

---

## 🔗 Ver Também

- [Client](../modules/client.md) - Cliente HTTP
- [examples/limiter.go](../../examples/limiter.go) - Limitar concorrência
- [Troubleshooting](../development/troubleshooting.md) - Problemas comuns
