# Testing: Integration Tests

**Última atualização**: 2025-12-12  
**Status**: Planejado (não implementado ainda)

---

## 🎯 O Que São Integration Tests

**Integration tests** testam múltiplos componentes trabalhando juntos, frequentemente com dependências externas reais ou simuladas.

**Diferença de Unit Tests**:
- **Unit**: Testa uma função isolada
- **Integration**: Testa fluxo completo (client → request → response)

**Equivalente Node.js**: Supertest, Playwright End-to-End

```javascript
// Node.js - Supertest
const request = require('supertest');

describe('GET /api/users', () => {
    it('should return users list', async () => {
        const res = await request(app)
            .get('/api/users')
            .expect(200)
            .expect('Content-Type', /json/);
        
        expect(res.body).toHaveLength(10);
    });
});
```

```go
// Go Surf - Integration test (futuro)
func TestIntegrationGetUsers(t *testing.T) {
    if testing.Short() {
        t.Skip("Skipping integration test in short mode")
    }
    
    client := surf.NewClient()
    resp := client.Get("https://api.example.com/users").Do()
    
    if !resp.Unwrap().StatusCode.IsSuccess() {
        t.Fatalf("Expected success, got %d", resp.Unwrap().StatusCode)
    }
    
    // Parse JSON
    var users []User
    if err := resp.Unwrap().Body.JSON(&users); err != nil {
        t.Fatalf("Failed to parse JSON: %v", err)
    }
    
    if len(users) == 0 {
        t.Error("Expected users, got empty list")
    }
}
```

---

## 📂 Estrutura Planejada

```
tests/
├── integration/
│   ├── README.md
│   ├── api_test.go          # Testes de API real
│   ├── retry_test.go        # Testes de retry com servidor mock
│   ├── middleware_test.go   # Testes de middleware pipeline
│   ├── impersonate_test.go  # Testes de impersonation
│   └── helpers.go           # Funções auxiliares
└── mocks/
    ├── server.go            # Mock HTTP server
    └── handlers.go          # Mock handlers
```

---

## 🧪 Tipos de Integration Tests

### 1. Mock Server Tests

Usar `httptest` para criar servidor mock:

```go
func TestIntegrationRetry(t *testing.T) {
    attempts := 0
    
    // Mock server que falha 2x e depois sucede
    server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        attempts++
        if attempts < 3 {
            w.WriteHeader(http.StatusInternalServerError)
            return
        }
        w.WriteHeader(http.StatusOK)
        w.Write([]byte("success"))
    }))
    defer server.Close()
    
    // Client com retry
    client := surf.NewClient().
        Builder().
        Retry(3, []int{500}, 1*time.Second).
        Build()
    
    resp := client.Get(server.URL).Do()
    
    if !resp.IsOk() {
        t.Fatalf("Expected success after retries, got error: %v", resp.Err())
    }
    
    if attempts != 3 {
        t.Errorf("Expected 3 attempts, got %d", attempts)
    }
}
```

### 2. Real API Tests

Testar contra APIs reais (HTTPBin, etc):

```go
func TestIntegrationHTTPBin(t *testing.T) {
    if testing.Short() {
        t.Skip("Skipping integration test")
    }
    
    client := surf.NewClient()
    
    t.Run("GET request", func(t *testing.T) {
        resp := client.Get("https://httpbin.org/get").Do()
        
        if !resp.IsOk() {
            t.Fatalf("Expected success, got: %v", resp.Err())
        }
        
        if !resp.Unwrap().StatusCode.IsSuccess() {
            t.Errorf("Expected 2xx status, got %d", resp.Unwrap().StatusCode)
        }
    })
    
    t.Run("POST with JSON", func(t *testing.T) {
        data := map[string]string{"key": "value"}
        
        req := client.Post("https://httpbin.org/post")
        req.JSONBody(data)
        resp := req.Do()
        
        if !resp.IsOk() {
            t.Fatalf("Expected success, got: %v", resp.Err())
        }
    })
}
```

### 3. Middleware Pipeline Tests

Testar múltiplos middlewares juntos:

```go
func TestIntegrationMiddlewarePipeline(t *testing.T) {
    var executionOrder []string
    
    // Request middleware
    requestMW := func(req *surf.Request) error {
        executionOrder = append(executionOrder, "request")
        req.SetHeader("X-Request", "true")
        return nil
    }
    
    // Response middleware
    responseMW := func(resp *surf.Response) error {
        executionOrder = append(executionOrder, "response")
        return nil
    }
    
    // Mock server
    server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        if r.Header.Get("X-Request") != "true" {
            t.Error("Request middleware didn't execute")
        }
        w.WriteHeader(http.StatusOK)
    }))
    defer server.Close()
    
    // Client com middlewares
    client := surf.NewClient().
        Builder().
        With(requestMW, 10).
        With(responseMW, 10).
        Build()
    
    resp := client.Get(server.URL).Do()
    
    if !resp.IsOk() {
        t.Fatalf("Request failed: %v", resp.Err())
    }
    
    expectedOrder := []string{"request", "response"}
    if !reflect.DeepEqual(executionOrder, expectedOrder) {
        t.Errorf("Expected order %v, got %v", expectedOrder, executionOrder)
    }
}
```

### 4. Impersonation Tests

Testar impersonation completo:

```go
func TestIntegrationImpersonation(t *testing.T) {
    if testing.Short() {
        t.Skip("Skipping impersonation test")
    }
    
    client := surf.NewClient().
        Builder().
        Impersonate(surf.Chrome130). // Simular Chrome
        Build()
    
    resp := client.Get("https://tls.browserleaks.com/json").Do()
    
    if !resp.IsOk() {
        t.Fatalf("Request failed: %v", resp.Err())
    }
    
    // Verificar que TLS fingerprint corresponde ao Chrome
    // (implementação específica depende do endpoint)
}
```

---

## 🛠️ Helpers para Integration Tests

### Mock HTTP Server

```go
// tests/integration/helpers.go

// Criar server mock customizado
func NewMockServer(handler http.HandlerFunc) *httptest.Server {
    return httptest.NewServer(handler)
}

// Server que retorna JSON
func NewJSONServer(data interface{}) *httptest.Server {
    return httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        w.Header().Set("Content-Type", "application/json")
        json.NewEncoder(w).Encode(data)
    }))
}

// Server que simula rate limit
func NewRateLimitServer(limit int) *httptest.Server {
    var requests int
    
    return httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        requests++
        
        if requests > limit {
            w.Header().Set("X-RateLimit-Remaining", "0")
            w.WriteHeader(http.StatusTooManyRequests)
            return
        }
        
        w.Header().Set("X-RateLimit-Remaining", fmt.Sprintf("%d", limit-requests))
        w.WriteHeader(http.StatusOK)
    }))
}

// Server que falha N vezes antes de suceder
func NewFlakeyServer(failures int) *httptest.Server {
    var attempts int
    
    return httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        attempts++
        
        if attempts <= failures {
            w.WriteHeader(http.StatusInternalServerError)
            return
        }
        
        w.WriteHeader(http.StatusOK)
        w.Write([]byte("success"))
    }))
}
```

### Assertion Helpers

```go
// Verificar status code
func assertStatus(t *testing.T, resp surf.Result[*surf.Response], expected int) {
    t.Helper()
    
    if !resp.IsOk() {
        t.Fatalf("Request failed: %v", resp.Err())
    }
    
    if int(resp.Unwrap().StatusCode) != expected {
        t.Errorf("Expected status %d, got %d", expected, resp.Unwrap().StatusCode)
    }
}

// Verificar header
func assertHeader(t *testing.T, resp *surf.Response, key, expected string) {
    t.Helper()
    
    value := resp.Headers.Get(key)
    if value != expected {
        t.Errorf("Expected header %s=%s, got %s", key, expected, value)
    }
}

// Verificar body contém string
func assertBodyContains(t *testing.T, resp *surf.Response, substring string) {
    t.Helper()
    
    body := resp.Body.String()
    if !strings.Contains(body, substring) {
        t.Errorf("Expected body to contain '%s', but it didn't", substring)
    }
}
```

---

## 🚀 Executando Integration Tests

### Com Flag -short

```bash
# Rodar apenas unit tests (pula integration)
go test ./... -short

# Rodar todos (incluindo integration)
go test ./...
```

### Pattern Matching

```bash
# Rodar apenas integration tests
go test ./tests/integration/ -v

# Rodar teste específico
go test ./tests/integration/ -v -run TestIntegrationRetry
```

### Com Timeout

```bash
# Integration tests podem ser lentos
go test ./tests/integration/ -v -timeout 60s
```

---

## ⚠️ Boas Práticas

### ✅ Fazer

1. **Skip em -short** - Permitir rodar apenas unit tests rápidos
   ```go
   if testing.Short() {
       t.Skip("Skipping integration test")
   }
   ```

2. **Cleanup** - Sempre fechar servidores mock
   ```go
   server := httptest.NewServer(...)
   defer server.Close()
   ```

3. **Timeout** - Definir timeouts razoáveis
   ```go
   client := surf.NewClient().
       Builder().
       Timeout(10 * time.Second).
       Build()
   ```

4. **Isolamento** - Cada teste deve ser independente

5. **Retry logic** - Para APIs reais, considerar retries

### ❌ Evitar

1. **Dependências frágeis** - Não depender de APIs externas instáveis
2. **Dados reais** - Não usar dados de produção
3. **Estado compartilhado** - Não compartilhar estado entre testes
4. **Testes lentos** - Otimizar para < 5s por teste
5. **Sem cleanup** - Sempre limpar recursos

---

## 📊 Exemplo Completo

```go
package integration

import (
    "net/http"
    "net/http/httptest"
    "testing"
    "time"
    
    "github.com/enetx/surf"
)

func TestIntegrationFullFlow(t *testing.T) {
    if testing.Short() {
        t.Skip("Skipping integration test")
    }
    
    // Mock server
    server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // Verificar headers
        if r.Header.Get("Authorization") == "" {
            w.WriteHeader(http.StatusUnauthorized)
            return
        }
        
        // Verificar method
        if r.Method != "POST" {
            w.WriteHeader(http.StatusMethodNotAllowed)
            return
        }
        
        // Responder com JSON
        w.Header().Set("Content-Type", "application/json")
        w.WriteHeader(http.StatusCreated)
        w.Write([]byte(`{"id": 123, "status": "created"}`))
    }))
    defer server.Close()
    
    // Setup client
    client := surf.NewClient().
        Builder().
        Timeout(5 * time.Second).
        With(func(req *surf.Request) error {
            req.SetHeader("Authorization", "Bearer token")
            return nil
        }, 10).
        Build()
    
    // Execute request
    req := client.Post(server.URL)
    req.JSONBody(map[string]string{"name": "test"})
    resp := req.Do()
    
    // Assertions
    if !resp.IsOk() {
        t.Fatalf("Request failed: %v", resp.Err())
    }
    
    r := resp.Unwrap()
    
    if r.StatusCode != 201 {
        t.Errorf("Expected status 201, got %d", r.StatusCode)
    }
    
    if r.Headers.Get("Content-Type") != "application/json" {
        t.Errorf("Expected JSON content type")
    }
    
    // Parse response
    var result map[string]interface{}
    if err := r.Body.JSON(&result); err != nil {
        t.Fatalf("Failed to parse JSON: %v", err)
    }
    
    if result["status"] != "created" {
        t.Errorf("Expected status 'created', got '%v'", result["status"])
    }
}
```

---

## 🔗 Ver Também

- [Overview](overview.md) - Estratégia geral de testes
- [Unit Tests](unit-tests.md) - Testes unitários
- [Creating Tests](creating-tests.md) - Como criar testes
