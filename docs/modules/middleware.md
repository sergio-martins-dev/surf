# Módulo: Middleware

**Arquivo**: [middleware.go](../../middleware.go)  
**Última atualização**: 2025-12-12  
**Nível de Criticidade**: 🔴 PROIBIDO (NÃO MODIFICAR sem processo)

---

## 🎯 O Que É

**Middleware** é um sistema de interceptação de requisições/respostas com **suporte a prioridades**. Usa um heap para ordenar middlewares por prioridade, garantindo execução na ordem correta.

**Equivalente Node.js**: Axios interceptors ou Express middleware

```javascript
// Node.js - Axios
axios.interceptors.request.use(config => {
    config.headers['X-Time'] = Date.now();
    return config;
});
```

```go
// Go Surf
client.Builder().
    With(func(req *surf.Request) error {
        req.SetHeader("X-Time", time.Now().String())
        return nil
    }, 10). // Prioridade 10
    Build()
```

---

## 🏗️ Arquitetura

### Sistema de Prioridades

Middlewares são executados em **ordem de prioridade** (menor = primeiro):

```
Priority 0  ────┐
Priority 5  ────┤
Priority 10 ────┼──> Ordem de Execução
Priority 20 ────┤
Priority 50 ────┘
```

**Convenções de Prioridade**:
- **0-10**: Críticos (auth, validation, setup)
- **10-50**: Normal (logging, metrics, transformação)
- **50-100**: Post-processing (cleanup, caching)

### Estrutura Interna

```go
type middleware[T any] struct {
    heap    *g.Heap[mw[T]] // Min-heap ordenado por prioridade
    counter g.Int          // Contador para ordem de inserção
}

type mw[T any] struct {
    fn       func(T) error // Função do middleware
    priority g.Int         // Prioridade (menor = primeiro)
    order    g.Int         // Ordem de inserção (desempate)
}
```

---

## 🔧 Tipos de Middleware

### 1. Request Middleware

Intercepta requisições **ANTES** de serem enviadas:

```go
client := surf.NewClient().
    Builder().
    With(func(req *surf.Request) error {
        // Modificar request antes de enviar
        req.SetHeader("X-Request-ID", uuid.New().String())
        req.SetHeader("X-Timestamp", time.Now().String())
        return nil
    }, 10).
    Build()
```

**Casos de uso**:
- Adicionar headers de autenticação
- Adicionar timestamps/request IDs
- Logging de requests
- Validação de input
- Rate limiting

### 2. Response Middleware

Intercepta respostas **DEPOIS** de recebidas:

```go
client := surf.NewClient().
    Builder().
    With(func(resp *surf.Response) error {
        // Processar response
        fmt.Printf("Status: %d, Time: %v\n", resp.StatusCode, resp.Time)
        
        // Verificar rate limit
        if resp.Headers.Has("X-RateLimit-Remaining") {
            remaining := resp.Headers.Get("X-RateLimit-Remaining")
            if remaining == "0" {
                return errors.New("rate limit exceeded")
            }
        }
        return nil
    }, 10).
    Build()
```

**Casos de uso**:
- Logging de responses
- Métricas (latência, status codes)
- Verificação de rate limits
- Decompressão de body
- Caching

### 3. Client Middleware

Configura o cliente durante `Build()`:

```go
client := surf.NewClient().
    Builder().
    With(func(c *surf.Client) error {
        // Configurar cliente
        // Exemplo: customizar transport, dialer, etc
        return nil
    }, 10).
    Build()
```

**Casos de uso**:
- Configuração de DNS customizado
- Configuração de transport
- Configuração de TLS
- Setup de connection pooling

---

## 📊 Ordem de Execução

### Request Flow

```
Request criado
    ↓
[Priority 0 ] Request MW 1 ──> Executa primeiro
    ↓
[Priority 10] Request MW 2
    ↓
[Priority 20] Request MW 3
    ↓
HTTP Request enviado
    ↓
HTTP Response recebido
    ↓
[Priority 0 ] Response MW 1 ──> Executa primeiro
    ↓
[Priority 10] Response MW 2
    ↓
[Priority 20] Response MW 3
    ↓
Response retornado
```

### Mesma Prioridade

Se múltiplos middlewares têm mesma prioridade, executam na **ordem de inserção** (FIFO):

```go
// Executam na ordem: MW1, MW2, MW3 (todos priority 10)
client := surf.NewClient().
    Builder().
    With(MW1, 10). // 1º
    With(MW2, 10). // 2º
    With(MW3, 10). // 3º
    Build()
```

---

## 💡 Exemplos Práticos

### Authentication Middleware

```go
func authMiddleware(token string) func(*surf.Request) error {
    return func(req *surf.Request) error {
        req.SetHeader("Authorization", "Bearer " + token)
        return nil
    }
}

client := surf.NewClient().
    Builder().
    With(authMiddleware("my-token"), 0). // Priority 0 = primeiro
    Build()
```

### Logging Middleware

```go
func loggingMiddleware(req *surf.Request) error {
    log.Printf("→ %s %s", req.GetRequest().Method, req.GetRequest().URL)
    return nil
}

func responseLoggingMiddleware(resp *surf.Response) error {
    log.Printf("← %d in %v", resp.StatusCode, resp.Time)
    return nil
}

client := surf.NewClient().
    Builder().
    With(loggingMiddleware, 20).
    With(responseLoggingMiddleware, 20).
    Build()
```

### Retry com Custom Logic

```go
func customRetryMiddleware(resp *surf.Response) error {
    if resp.StatusCode == 429 {
        // Rate limited - esperar
        retryAfter := resp.Headers.Get("Retry-After")
        if retryAfter != "" {
            seconds, _ := strconv.Atoi(retryAfter)
            time.Sleep(time.Duration(seconds) * time.Second)
        }
    }
    return nil
}

client := surf.NewClient().
    Builder().
    With(customRetryMiddleware, 50).
    Build()
```

### Metrics Middleware

```go
type Metrics struct {
    TotalRequests int64
    TotalErrors   int64
    TotalTime     time.Duration
    mu            sync.Mutex
}

func (m *Metrics) RequestMiddleware(req *surf.Request) error {
    m.mu.Lock()
    m.TotalRequests++
    m.mu.Unlock()
    return nil
}

func (m *Metrics) ResponseMiddleware(resp *surf.Response) error {
    m.mu.Lock()
    m.TotalTime += resp.Time
    if !resp.StatusCode.IsSuccess() {
        m.TotalErrors++
    }
    m.mu.Unlock()
    return nil
}

metrics := &Metrics{}

client := surf.NewClient().
    Builder().
    With(metrics.RequestMiddleware, 30).
    With(metrics.ResponseMiddleware, 30).
    Build()
```

### Error Handling Middleware

```go
func errorHandlerMiddleware(resp *surf.Response) error {
    if resp.StatusCode.IsServerError() {
        // Log erro do servidor
        log.Printf("Server error %d: %s", 
            resp.StatusCode, 
            resp.Body.String())
        
        // Poderia retornar erro customizado
        return fmt.Errorf("server error: %d", resp.StatusCode)
    }
    return nil
}

client := surf.NewClient().
    Builder().
    With(errorHandlerMiddleware, 50).
    Build()
```

---

## ⚠️ Notas para IA - CRÍTICAS

### NÃO MODIFICAR middleware.go

Este arquivo usa **min-heap com prioridades** e qualquer erro pode:
- Quebrar ordem de execução
- Causar race conditions
- Criar memory leaks
- Quebrar TODOS os requests

**Se REALMENTE precisar modificar**:
1. Leia [critical-files.md](../ai-guides/critical-files.md)
2. Siga [modification-workflow.md](../ai-guides/modification-workflow.md)
3. Entenda completamente g.Heap
4. Teste extensivamente com `-race`

### Thread-Safety

- Middleware list é thread-safe (heap é clonado em `run()`)
- Não modifique middlewares após `Build()`
- Cada execução usa clone do heap (não muta original)

### Performance

- Clone de heap a cada execução tem custo
- Para máxima performance, minimize número de middlewares
- Middlewares são executados sequencialmente (não paralelo)

### Error Propagation

```go
// Se middleware retorna erro, execução PARA
func failingMiddleware(req *surf.Request) error {
    return errors.New("failed")  // PARA AQUI!
}
// Próximos middlewares NÃO executam
```

---

## 🧪 Testes

**Arquivo**: [tests/middleware_test.go](../../tests/middleware_test.go)

```bash
# Testes normais
go test ./tests/middleware_test.go -v

# Com race detector
go test ./tests/middleware_test.go -race -v
```

---

## 🔗 Ver Também

- [Builder](builder.md) - Como adicionar middlewares
- [Request](request.md) - Request middleware
- [Response](response.md) - Response middleware
- [Critical Files](../ai-guides/critical-files.md) - Por que não modificar
