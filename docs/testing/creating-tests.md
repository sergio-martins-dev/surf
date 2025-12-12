# Testing: Creating Tests

**Última atualização**: 2025-12-12  
**Objetivo**: Guia prático para criar novos testes

---

## 🚀 Quick Start

### 1. Criar Arquivo de Teste

```bash
# Padrão: nome_do_arquivo_test.go
touch tests/minha_feature_test.go
```

### 2. Template Básico

```go
package tests

import (
    "testing"
    "github.com/enetx/surf"
)

func TestMinhaFeature(t *testing.T) {
    // Arrange - Preparar
    client := surf.NewClient()
    
    // Act - Executar
    result := client.Get("https://example.com").Do()
    
    // Assert - Verificar
    if !result.IsOk() {
        t.Error("Expected success")
    }
}
```

### 3. Rodar

```bash
go test ./tests/minha_feature_test.go -v
```

---

## 📝 Checklist para Criar Teste

### Antes de Começar

- [ ] Identificar o que testar (função, método, comportamento)
- [ ] Definir casos de teste (happy path, edge cases, errors)
- [ ] Escolher tipo de teste (unit, integration, benchmark)
- [ ] Verificar se já existem testes similares

### Durante Criação

- [ ] Nomear teste claramente: `TestFunctionName_Scenario`
- [ ] Usar AAA pattern (Arrange, Act, Assert)
- [ ] Adicionar mensagens de erro descritivas
- [ ] Considerar table-driven tests para múltiplos casos
- [ ] Verificar que teste falha quando deveria

### Depois de Criar

- [ ] Rodar teste: `go test ./tests/arquivo_test.go -v`
- [ ] Verificar cobertura: `go test ./tests/arquivo_test.go -cover`
- [ ] Rodar com race detector: `go test ./tests/arquivo_test.go -race`
- [ ] Documentar teste se necessário

---

## 🎯 Tipos de Testes

### 1. Unit Test Simples

**Quando usar**: Testar função/método isolado

```go
func TestClientGetMethod(t *testing.T) {
    // Arrange
    client := surf.NewClient()
    expectedMethod := "GET"
    
    // Act
    req := client.Get("https://example.com")
    
    // Assert
    if req.GetRequest().Method != expectedMethod {
        t.Errorf("Expected method %s, got %s", 
            expectedMethod, 
            req.GetRequest().Method)
    }
}
```

### 2. Table-Driven Test

**Quando usar**: Múltiplos casos para mesma função

```go
func TestStatusCodeChecks(t *testing.T) {
    tests := []struct {
        name          string
        code          int
        isSuccess     bool
        isClientError bool
        isServerError bool
    }{
        {"OK", 200, true, false, false},
        {"Bad Request", 400, false, true, false},
        {"Server Error", 500, false, false, true},
        {"Not Found", 404, false, true, false},
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            status := surf.StatusCode(tt.code)
            
            if status.IsSuccess() != tt.isSuccess {
                t.Errorf("IsSuccess() = %v, expected %v", 
                    status.IsSuccess(), tt.isSuccess)
            }
            
            if status.IsClientError() != tt.isClientError {
                t.Errorf("IsClientError() = %v, expected %v",
                    status.IsClientError(), tt.isClientError)
            }
            
            if status.IsServerError() != tt.isServerError {
                t.Errorf("IsServerError() = %v, expected %v",
                    status.IsServerError(), tt.isServerError)
            }
        })
    }
}
```

### 3. Subtests

**Quando usar**: Agrupar testes relacionados

```go
func TestRequestMethods(t *testing.T) {
    client := surf.NewClient()
    url := "https://example.com"
    
    t.Run("GET", func(t *testing.T) {
        req := client.Get(url)
        if req.GetRequest().Method != "GET" {
            t.Error("Expected GET method")
        }
    })
    
    t.Run("POST", func(t *testing.T) {
        req := client.Post(url)
        if req.GetRequest().Method != "POST" {
            t.Error("Expected POST method")
        }
    })
    
    t.Run("PUT", func(t *testing.T) {
        req := client.Put(url)
        if req.GetRequest().Method != "PUT" {
            t.Error("Expected PUT method")
        }
    })
}
```

### 4. Error Test

**Quando usar**: Testar comportamento com erros

```go
func TestInvalidURL(t *testing.T) {
    client := surf.NewClient()
    
    // URL inválida
    req := client.Get("://invalid")
    resp := req.Do()
    
    if resp.IsOk() {
        t.Error("Expected error for invalid URL, got success")
    }
    
    if resp.Err() == nil {
        t.Error("Expected error to be set")
    }
}
```

### 5. Benchmark

**Quando usar**: Medir performance

```go
func BenchmarkClientGet(b *testing.B) {
    client := surf.NewClient()
    url := "https://httpbin.org/get"
    
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        client.Get(url).Do()
    }
}

// Rodar: go test -bench=BenchmarkClientGet
```

---

## 🛠️ Técnicas Úteis

### Setup e Teardown

```go
func TestMain(m *testing.M) {
    // Setup - Executado antes de todos os testes
    setup()
    
    // Rodar testes
    code := m.Run()
    
    // Teardown - Executado depois de todos os testes
    teardown()
    
    os.Exit(code)
}

func setup() {
    // Preparar ambiente
}

func teardown() {
    // Limpar ambiente
}
```

### Helper Functions

```go
// Helper para criar client de teste
func testClient(t *testing.T) *surf.Client {
    t.Helper() // Marca como helper (erros apontam para quem chamou)
    return surf.NewClient()
}

// Uso
func TestSomething(t *testing.T) {
    client := testClient(t)
    // ...
}
```

### Parallel Tests

```go
func TestParallel(t *testing.T) {
    t.Parallel() // Roda em paralelo com outros testes parallel
    
    // Teste...
}
```

### Skip Tests

```go
func TestSomething(t *testing.T) {
    if testing.Short() {
        t.Skip("Skipping long test in short mode")
    }
    
    // Teste longo...
}

// Rodar sem testes longos: go test -short
```

---

## 📋 Templates

### Template: Feature Completa

```go
package tests

import (
    "testing"
    "github.com/enetx/surf"
)

func TestMinhaFeature(t *testing.T) {
    t.Run("happy path", func(t *testing.T) {
        // Teste do caso normal
    })
    
    t.Run("edge cases", func(t *testing.T) {
        tests := []struct{
            name string
            // Campos do teste
        }{
            // Casos...
        }
        
        for _, tt := range tests {
            t.Run(tt.name, func(t *testing.T) {
                // Teste...
            })
        }
    })
    
    t.Run("error cases", func(t *testing.T) {
        // Testes de erro
    })
}
```

### Template: Table-Driven

```go
func TestFunction(t *testing.T) {
    tests := []struct {
        name     string
        input    string
        expected string
        wantErr  bool
    }{
        {
            name:     "caso normal",
            input:    "input",
            expected: "output",
            wantErr:  false,
        },
        {
            name:     "caso de erro",
            input:    "invalid",
            expected: "",
            wantErr:  true,
        },
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            // Arrange
            // ...
            
            // Act
            result, err := Function(tt.input)
            
            // Assert
            if tt.wantErr {
                if err == nil {
                    t.Error("Expected error, got nil")
                }
                return
            }
            
            if err != nil {
                t.Fatalf("Unexpected error: %v", err)
            }
            
            if result != tt.expected {
                t.Errorf("Expected %s, got %s", tt.expected, result)
            }
        })
    }
}
```

---

## 🎯 Exemplos por Caso de Uso

### Testar Headers

```go
func TestHeaderManipulation(t *testing.T) {
    req := surf.NewClient().Get("https://example.com")
    
    // Set
    req.SetHeader("X-Custom", "value")
    
    // Get
    value := req.GetRequest().Header.Get("X-Custom")
    if value != "value" {
        t.Errorf("Expected 'value', got '%s'", value)
    }
    
    // Delete (se implementado)
    // req.DelHeader("X-Custom")
}
```

### Testar Query Params

```go
func TestQueryParams(t *testing.T) {
    req := surf.NewClient().Get("https://example.com")
    req.SetQueryParam("key", "value")
    
    url := req.GetRequest().URL
    if url.Query().Get("key") != "value" {
        t.Error("Query param not set correctly")
    }
}
```

### Testar Body

```go
func TestBodySend(t *testing.T) {
    data := map[string]string{"key": "value"}
    
    req := surf.NewClient().Post("https://httpbin.org/post")
    req.JSONBody(data)
    
    // Verificar que body foi setado
    // ...
}
```

### Testar Middleware

```go
func TestMiddlewareOrder(t *testing.T) {
    var order []int
    
    mw1 := func(req *surf.Request) error {
        order = append(order, 1)
        return nil
    }
    
    mw2 := func(req *surf.Request) error {
        order = append(order, 2)
        return nil
    }
    
    client := surf.NewClient().
        Builder().
        With(mw1, 10).
        With(mw2, 20).
        Build()
    
    client.Get("https://httpbin.org/get").Do()
    
    expected := []int{1, 2}
    if !reflect.DeepEqual(order, expected) {
        t.Errorf("Expected order %v, got %v", expected, order)
    }
}
```

---

## 🔍 Debugging Testes

### Verbose Output

```bash
go test ./tests/meu_test.go -v
```

### Print Debug Info

```go
func TestDebug(t *testing.T) {
    client := surf.NewClient()
    req := client.Get("https://example.com")
    
    // Debug
    t.Logf("URL: %s", req.GetRequest().URL)
    t.Logf("Method: %s", req.GetRequest().Method)
    
    // Teste...
}
```

### Rodar Teste Específico

```bash
go test ./tests/meu_test.go -v -run TestNomeEspecifico
```

---

## ⚡ Boas Práticas

### ✅ Fazer

1. **Teste falha primeiro** - Verifique que teste falha quando deveria
2. **Mensagens claras** - Explique o que era esperado vs o que aconteceu
3. **Independência** - Cada teste deve rodar sozinho
4. **Rápido** - Unit tests devem ser < 100ms
5. **Limpo** - Cleanup de recursos (arquivos, conexões)

### ❌ Evitar

1. **Testes frágeis** - Não depender de ordem de execução
2. **Hardcoded** - Usar constantes/variáveis descritivas
3. **Dependências externas** - Mock ou skip se necessário
4. **Testes longos** - Quebrar em subtests menores
5. **Assertions vagas** - Ser específico no erro

---

## 🔗 Ver Também

- [Overview](overview.md) - Estratégia geral de testes
- [Unit Tests](unit-tests.md) - Guia de unit tests
- [Integration Tests](integration-tests.md) - Testes de integração
