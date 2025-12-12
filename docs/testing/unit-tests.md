# Testing: Unit Tests

**Última atualização**: 2025-12-12  
**Foco**: Testes rápidos e isolados

---

## 🎯 O Que São Unit Tests

**Unit tests** testam componentes individuais (funções, métodos, structs) de forma **isolada**, sem dependências externas.

**Equivalente Node.js**: Jest, Mocha, Vitest

```javascript
// Node.js - Jest
describe('Client', () => {
    it('should create GET request', () => {
        const client = axios.create();
        const config = { method: 'GET', url: 'https://api.example.com' };
        expect(config.method).toBe('GET');
    });
});
```

```go
// Go - Testing padrão
func TestClientGet(t *testing.T) {
    client := surf.NewClient()
    req := client.Get("https://api.example.com")
    
    if req.GetRequest().Method != "GET" {
        t.Errorf("Expected GET, got %s", req.GetRequest().Method)
    }
}
```

---

## 📂 Estrutura

```
tests/
├── client_test.go          # Testa client.go
├── builder_test.go         # Testa builder.go
├── request_test.go         # Testa request.go
├── response_test.go        # Testa response.go
├── middleware_test.go      # Testa middleware.go
├── impersonate_test.go     # Testa impersonate.go
└── ...
```

**Convenção**: Arquivo `xyz.go` → Teste `xyz_test.go`

---

## ✍️ Criando Unit Tests

### Estrutura Básica

```go
package tests

import (
    "testing"
    "github.com/enetx/surf"
)

func TestFunctionName(t *testing.T) {
    // Arrange - Preparar
    input := "test"
    expected := "TEST"
    
    // Act - Executar
    result := strings.ToUpper(input)
    
    // Assert - Verificar
    if result != expected {
        t.Errorf("Expected %s, got %s", expected, result)
    }
}
```

### Table-Driven Tests (Recomendado)

```go
func TestStatusCodeIsSuccess(t *testing.T) {
    tests := []struct {
        name     string
        code     int
        expected bool
    }{
        {"OK", 200, true},
        {"Created", 201, true},
        {"No Content", 204, true},
        {"Bad Request", 400, false},
        {"Not Found", 404, false},
        {"Server Error", 500, false},
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            status := surf.StatusCode(tt.code)
            
            if status.IsSuccess() != tt.expected {
                t.Errorf("StatusCode(%d).IsSuccess() = %v, expected %v",
                    tt.code, status.IsSuccess(), tt.expected)
            }
        })
    }
}
```

---

## 🧪 Exemplos Reais

### Teste de Client

```go
func TestClientGetRequest(t *testing.T) {
    client := surf.NewClient()
    url := "https://httpbin.org/get"
    
    req := client.Get(url)
    
    if req == nil {
        t.Fatal("Expected request, got nil")
    }
    
    if req.GetRequest().URL.String() != url {
        t.Errorf("Expected URL %s, got %s", 
            url, req.GetRequest().URL.String())
    }
    
    if req.GetRequest().Method != "GET" {
        t.Errorf("Expected method GET, got %s", 
            req.GetRequest().Method)
    }
}
```

### Teste de Builder

```go
func TestBuilderTimeout(t *testing.T) {
    timeout := 5 * time.Second
    
    client := surf.NewClient().
        Builder().
        Timeout(timeout).
        Build()
    
    // Verificar que timeout foi configurado
    // (Acesso interno via reflection ou método público)
    // ...
}
```

### Teste de Headers

```go
func TestHeadersSetGet(t *testing.T) {
    req := surf.NewClient().Get("https://example.com")
    
    // Set header
    req.SetHeader("X-Custom-Header", "test-value")
    
    // Get header
    value := req.GetRequest().Header.Get("X-Custom-Header")
    
    if value != "test-value" {
        t.Errorf("Expected 'test-value', got '%s'", value)
    }
}
```

### Teste de Error Handling

```go
func TestClientInvalidURL(t *testing.T) {
    client := surf.NewClient()
    
    // URL inválida
    req := client.Get("://invalid-url")
    resp := req.Do()
    
    if resp.IsOk() {
        t.Error("Expected error for invalid URL, got success")
    }
}
```

### Teste de Middleware

```go
func TestMiddlewareExecution(t *testing.T) {
    executed := false
    
    middleware := func(req *surf.Request) error {
        executed = true
        return nil
    }
    
    client := surf.NewClient().
        Builder().
        With(middleware, 10).
        Build()
    
    // Executar request
    client.Get("https://httpbin.org/get").Do()
    
    if !executed {
        t.Error("Middleware was not executed")
    }
}
```

### Teste com Subtests

```go
func TestRequest(t *testing.T) {
    client := surf.NewClient()
    
    t.Run("GET method", func(t *testing.T) {
        req := client.Get("https://example.com")
        if req.GetRequest().Method != "GET" {
            t.Error("Expected GET method")
        }
    })
    
    t.Run("POST method", func(t *testing.T) {
        req := client.Post("https://example.com")
        if req.GetRequest().Method != "POST" {
            t.Error("Expected POST method")
        }
    })
    
    t.Run("Custom headers", func(t *testing.T) {
        req := client.Get("https://example.com")
        req.SetHeader("X-Test", "value")
        
        if req.GetRequest().Header.Get("X-Test") != "value" {
            t.Error("Header not set correctly")
        }
    })
}
```

---

## 🛡️ Assertions

### Básicas

```go
// Igualdade
if got != expected {
    t.Errorf("Expected %v, got %v", expected, got)
}

// Nil check
if result == nil {
    t.Error("Expected non-nil result")
}

// Fatal (para imediatamente)
if err != nil {
    t.Fatalf("Fatal error: %v", err)
}
```

### Strings

```go
if !strings.Contains(output, "expected substring") {
    t.Errorf("Output doesn't contain expected substring")
}

if strings.HasPrefix(output, "ERROR:") {
    t.Errorf("Unexpected error prefix in output")
}
```

### Slices/Arrays

```go
if len(items) != expected {
    t.Errorf("Expected %d items, got %d", expected, len(items))
}

if !reflect.DeepEqual(got, expected) {
    t.Errorf("Slices not equal:\nGot:      %v\nExpected: %v", got, expected)
}
```

### Maps

```go
if value, ok := myMap["key"]; !ok {
    t.Error("Key 'key' not found in map")
} else if value != expected {
    t.Errorf("Expected %v, got %v", expected, value)
}
```

---

## 🚀 Executando

### Todos os Testes

```bash
go test ./tests/
```

### Arquivo Específico

```bash
go test ./tests/client_test.go -v
```

### Função Específica

```bash
go test ./tests/client_test.go -v -run TestClientGet
```

### Com Pattern

```bash
# Roda todos os testes que começam com "TestClient"
go test ./tests/ -v -run "^TestClient"
```

### Com Timeout

```bash
go test ./tests/ -v -timeout 10s
```

---

## ⚡ Boas Práticas

### ✅ Fazer

1. **Testes independentes** - Cada teste deve poder rodar sozinho
2. **Nomenclatura clara** - `TestFunctionName_Scenario`
3. **AAA Pattern** - Arrange, Act, Assert
4. **Table-driven** - Para múltiplos casos
5. **Subtests** - Agrupar casos relacionados

```go
// ✅ BOM
func TestStatusCode_IsSuccess(t *testing.T) {
    // Arrange
    status := surf.StatusCode(200)
    
    // Act
    result := status.IsSuccess()
    
    // Assert
    if !result {
        t.Error("Expected 200 to be success")
    }
}
```

### ❌ Evitar

1. **Testes dependentes** - Não depender de ordem de execução
2. **Hardcoded values** - Usar variáveis com nomes descritivos
3. **Testes longos** - Quebrar em subtests
4. **Dependências externas** - Não depender de rede/disco
5. **Sleep** - Não usar `time.Sleep()` em testes

```go
// ❌ RUIM
func TestSomething(t *testing.T) {
    time.Sleep(5 * time.Second) // ❌
    result := doSomething()
    if result != 123 { // ❌ Magic number
        t.Error("fail") // ❌ Mensagem não descritiva
    }
}
```

---

## 🎯 Cobertura

### Medir Cobertura

```bash
# Básica
go test ./tests/ -cover

# Detalhada
go test ./tests/ -coverprofile=coverage.out
go tool cover -html=coverage.out
```

### Meta de Cobertura

- **Core modules**: > 90%
- **Features**: > 80%
- **Utilities**: > 70%

---

## 🔧 Mocking (Avançado)

### Manual Mock

```go
// Interface
type HTTPClient interface {
    Do(req *http.Request) (*http.Response, error)
}

// Mock implementation
type MockHTTPClient struct {
    DoFunc func(req *http.Request) (*http.Response, error)
}

func (m *MockHTTPClient) Do(req *http.Request) (*http.Response, error) {
    return m.DoFunc(req)
}

// Teste
func TestWithMock(t *testing.T) {
    mock := &MockHTTPClient{
        DoFunc: func(req *http.Request) (*http.Response, error) {
            return &http.Response{StatusCode: 200}, nil
        },
    }
    
    // Usar mock...
}
```

---

## 🔗 Ver Também

- [Overview](overview.md) - Estratégia geral de testes
- [Creating Tests](creating-tests.md) - Como criar novos testes
- [Integration Tests](integration-tests.md) - Testes de integração
