# Testing: Overview

**Última atualização**: 2025-12-12  
**Status**: Ativo

---

## 🎯 Estratégia de Testes

O projeto Surf usa uma abordagem multi-camadas de testes para garantir qualidade e confiabilidade.

### Pirâmide de Testes

```
           ┌─────────┐
           │   E2E   │  Poucos, lentos, completos
           └─────────┘
         ┌─────────────┐
         │ Integration │  Alguns, médios, realistas
         └─────────────┘
      ┌──────────────────┐
      │   Unit Tests     │  Muitos, rápidos, isolados
      └──────────────────┘
```

---

## 📦 Estrutura de Testes

```
tests/
├── *_test.go              # Testes unitários por módulo
├── integration/           # Testes de integração (futuro)
└── benchmarks/            # Benchmarks de performance (futuro)
```

---

## 🧪 Tipos de Testes

### 1. Testes Unitários ⚡

**Objetivo**: Testar funções/métodos isoladamente

**Localização**: `tests/*_test.go`

**Características**:
- Rápidos (< 100ms cada)
- Isolados (sem rede, sem disco)
- Focados (uma função/comportamento)
- Muitos (cobertura > 80%)

**Exemplo**:
```go
func TestClientGet(t *testing.T) {
    client := surf.NewClient()
    req := client.Get("https://httpbin.org/get")
    
    if req == nil {
        t.Fatal("Expected request, got nil")
    }
}
```

### 2. Testes de Integração 🔗

**Objetivo**: Testar múltiplos componentes juntos

**Localização**: `tests/integration/` (quando implementado)

**Características**:
- Médios (1-5s cada)
- Usam servidor HTTP real ou mock
- Testam fluxo completo
- Alguns (cenários principais)

**Exemplo futuro**:
```go
func TestIntegrationRetryWithRealServer(t *testing.T) {
    // Servidor mock que falha 2x e depois sucede
    server := httptest.NewServer(...)
    
    client := surf.NewClient().
        Builder().
        Retry(3, []int{500}, 1*time.Second).
        Build()
    
    resp := client.Get(server.URL).Do()
    
    if resp.Unwrap().Attempts != 3 {
        t.Errorf("Expected 3 attempts, got %d", resp.Unwrap().Attempts)
    }
}
```

### 3. Benchmarks 📊

**Objetivo**: Medir performance

**Localização**: `tests/*_test.go` (sufixo `Benchmark`)

**Características**:
- Medem tempo de execução
- Medem alocações de memória
- Comparam implementações
- Detectam regressões

**Exemplo**:
```go
func BenchmarkClientGet(b *testing.B) {
    client := surf.NewClient()
    
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        client.Get("https://httpbin.org/get").Do()
    }
}
```

---

## ✅ Cobertura de Testes

### Meta de Cobertura

| Tipo de Arquivo | Meta | Atual |
|-----------------|------|-------|
| Core (client, request, response) | > 90% | ~85% |
| Features (impersonate, ja) | > 80% | ~75% |
| Utilities | > 70% | ~70% |
| **Total** | **> 80%** | **~80%** |

### Verificar Cobertura

```bash
# Cobertura geral
go test ./... -cover

# Cobertura detalhada
go test ./... -coverprofile=coverage.out
go tool cover -html=coverage.out -o coverage.html
open coverage.html

# Por pacote
go test ./tests/client_test.go -cover
```

---

## 🚀 Executando Testes

### Todos os Testes

```bash
# Básico
go test ./...

# Verbose (mostra cada teste)
go test ./... -v

# Com tempo de execução
go test ./... -v -timeout 30s
```

### Testes Específicos

```bash
# Arquivo específico
go test ./tests/client_test.go -v

# Função específica
go test ./tests/client_test.go -v -run TestClientGet

# Pattern matching
go test ./tests/client_test.go -v -run "TestClient.*"
```

### Race Condition Detection

```bash
# SEMPRE rodar antes de commit
go test ./... -race

# Específico
go test ./tests/middleware_test.go -race -v
```

### Benchmarks

```bash
# Rodar benchmarks
go test ./... -bench=.

# Com memory stats
go test ./... -bench=. -benchmem

# Benchmark específico
go test ./tests/ -bench=BenchmarkClientGet
```

---

## 📝 Convenções de Testes

### Nomenclatura

```go
// Teste de função/método
func TestFunctionName(t *testing.T) { }

// Teste de caso específico
func TestFunctionName_SpecificCase(t *testing.T) { }

// Benchmark
func BenchmarkFunctionName(b *testing.B) { }

// Exemplo executável
func ExampleFunctionName() { }
```

### Estrutura (AAA Pattern)

```go
func TestClientGet(t *testing.T) {
    // Arrange - Configurar
    client := surf.NewClient()
    expectedURL := "https://httpbin.org/get"
    
    // Act - Executar
    req := client.Get(expectedURL)
    
    // Assert - Verificar
    if req.GetRequest().URL.String() != expectedURL {
        t.Errorf("Expected URL %s, got %s", 
            expectedURL, 
            req.GetRequest().URL.String())
    }
}
```

### Table-Driven Tests

```go
func TestStatusCode(t *testing.T) {
    tests := []struct{
        name   string
        code   int
        isOK   bool
    }{
        {"OK", 200, true},
        {"Created", 201, true},
        {"Bad Request", 400, false},
        {"Server Error", 500, false},
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            // Testar tt.code
        })
    }
}
```

---

## 🔍 O Que Testar

### ✅ Sempre Testar

- **Happy path**: Caso normal de uso
- **Edge cases**: Valores limite, vazios, nulos
- **Error cases**: Input inválido, erros esperados
- **Concurrency**: Se código usa goroutines/channels

### ❌ Não Precisa Testar

- Getters/setters triviais
- Código de terceiros (bibliotecas externas)
- Código gerado automaticamente

---

## 🛠️ Ferramentas Úteis

### Testing Padrão

```bash
# Já vem com Go
go test ./...
```

### Race Detector

```bash
# Detecta race conditions
go test ./... -race
```

### Coverage

```bash
# Cobertura de código
go test ./... -cover
```

### golangci-lint (Recomendado)

```bash
# Instalar
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest

# Rodar
golangci-lint run

# Auto-fix
golangci-lint run --fix
```

---

## 📊 CI/CD (Futuro)

### GitHub Actions (Exemplo)

```yaml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Go
        uses: actions/setup-go@v4
        with:
          go-version: '1.24'
      
      - name: Run tests
        run: go test ./... -race -cover
      
      - name: Check coverage
        run: |
          go test ./... -coverprofile=coverage.out
          go tool cover -func=coverage.out
```

---

## 🎯 Metas de Qualidade

### Antes de Commit

- [ ] Todos os testes passam: `go test ./...`
- [ ] Sem race conditions: `go test ./... -race`
- [ ] Coverage >= 80%: `go test ./... -cover`
- [ ] Lint passa: `golangci-lint run` (se disponível)
- [ ] Código formatado: `go fmt ./...`

### Antes de Release

- [ ] Todos os testes passam em múltiplos OS
- [ ] Benchmarks não degradaram > 10%
- [ ] Exemplos executam corretamente
- [ ] Documentação atualizada

---

## 📚 Recursos

- [Testing em Go](https://go.dev/doc/tutorial/add-a-test)
- [Table-Driven Tests](https://go.dev/wiki/TableDrivenTests)
- [Subtests](https://go.dev/blog/subtests)
- [Criando Testes](creating-tests.md)
- [Testes Unitários](unit-tests.md)

---

## 🔗 Ver Também

- [Creating Tests](creating-tests.md) - Como criar testes
- [Unit Tests](unit-tests.md) - Guia de testes unitários
- [Integration Tests](integration-tests.md) - Testes de integração
