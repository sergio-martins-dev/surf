# Development: Troubleshooting

**Última atualização**: 2025-12-12  
**Objetivo**: Resolver problemas comuns de desenvolvimento

---

## 🚨 Problemas Comuns

### 1. Testes Falhando

#### Problema: `go test ./... -v` falha

**Causas comuns**:
- Código quebrado
- Dependências desatualizadas
- Environment incorreto

**Solução**:
```bash
# 1. Ver qual teste falha
go test ./... -v

# 2. Rodar teste específico
go test ./tests/client_test.go -v -run TestClientGet

# 3. Atualizar dependências
go mod tidy
go mod download

# 4. Limpar cache
go clean -testcache
go test ./... -v
```

#### Problema: Race condition detectada

**Sintoma**:
```
WARNING: DATA RACE
Write at 0x00c000123456 by goroutine 7:
...
```

**Solução**:
```bash
# 1. Rodar com race detector
go test ./... -race -v

# 2. Identificar código problemático
# Geralmente: variáveis compartilhadas sem lock

# 3. Corrigir usando sync.Mutex ou channels
```

**Exemplo de correção**:
```go
// ❌ RUIM (race condition)
type Counter struct {
    count int
}

func (c *Counter) Increment() {
    c.count++ // Race!
}

// ✅ BOM (thread-safe)
type Counter struct {
    count int
    mu    sync.Mutex
}

func (c *Counter) Increment() {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.count++
}
```

---

### 2. Build Errors

#### Problema: `package X is not in GOROOT`

**Causa**: Dependência não instalada

**Solução**:
```bash
# Instalar dependências
go mod download

# Verificar go.mod
cat go.mod

# Re-sincronizar
go mod tidy
```

#### Problema: `undefined: Function`

**Causa**: Import faltando ou função não exportada

**Solução**:
```go
// 1. Verificar imports
import (
    "github.com/enetx/surf"
    // Adicionar import faltando
)

// 2. Verificar se função é exportada (primeira letra maiúscula)
// ❌ RUIM
func myFunction() { }  // não exportada

// ✅ BOM
func MyFunction() { }  // exportada
```

---

### 3. Performance Issues

#### Problema: Requests muito lentos

**Diagnóstico**:
```go
client := surf.NewClient().
    Builder().
    Debug(). // Ativa debug
    Build()

resp := client.Get("https://api.example.com").Do()

// Ver timing
fmt.Printf("Time: %v\n", resp.Unwrap().Time)
```

**Causas comuns**:

**1. Timeout muito curto**
```go
// ❌ Problema
Builder().Timeout(1 * time.Second) // Muito curto

// ✅ Solução
Builder().Timeout(30 * time.Second)
```

**2. DNS lento**
```go
// ✅ Solução: Usar DNS customizado
client := surf.NewClient().
    Builder().
    DNSServer("1.1.1.1:53"). // Cloudflare DNS
    Build()
```

**3. Muitas connections**
```go
// ✅ Solução: Limitar concorrência
// Ver examples/limiter.go
```

#### Problema: Memory leak

**Diagnóstico**:
```bash
# Rodar com memory profiling
go test -memprofile=mem.prof
go tool pprof mem.prof

# No pprof:
(pprof) top
(pprof) list FunctionName
```

**Causas comuns**:
- Response body não lido/fechado
- Goroutines não finalizadas
- Referências mantidas indevidamente

**Solução**:
```go
// ❌ RUIM
resp := client.Get(url).Do()
// Body não fechado = leak

// ✅ BOM
resp := client.Get(url).Do()
defer resp.Unwrap().Body.Close()
body := resp.Unwrap().Body.String()
```

---

### 4. HTTP Errors

#### Problema: `context deadline exceeded`

**Causa**: Request demorou mais que timeout

**Solução**:
```go
// Aumentar timeout
client := surf.NewClient().
    Builder().
    Timeout(60 * time.Second). // Maior timeout
    Build()

// Ou usar context com timeout custom
ctx, cancel := context.WithTimeout(context.Background(), 2*time.Minute)
defer cancel()

req := client.Get(url)
req.SetContext(ctx)
resp := req.Do()
```

#### Problema: `EOF` ou `connection reset`

**Causa**: Servidor fechou conexão

**Solução**:
```go
// Retry automático
client := surf.NewClient().
    Builder().
    Retry(3, []int{500, 502, 503}, 2*time.Second).
    Build()
```

#### Problema: `x509: certificate signed by unknown authority`

**Causa**: Certificado TLS inválido

**Solução**:
```go
// ATENÇÃO: Apenas para desenvolvimento/testing!
import "crypto/tls"

client := surf.NewClient().
    Builder().
    TLSConfig(&tls.Config{
        InsecureSkipVerify: true, // ⚠️ Não usar em produção!
    }).
    Build()
```

#### Problema: `no such host`

**Causa**: DNS não resolveu hostname

**Solução**:
```go
// 1. Verificar DNS
// ping api.example.com

// 2. Usar DNS customizado
client := surf.NewClient().
    Builder().
    DNSServer("8.8.8.8:53"). // Google DNS
    Build()

// 3. Verificar proxy
client := surf.NewClient().
    Builder().
    Proxy(""). // Desabilitar proxy
    Build()
```

---

### 5. Middleware Issues

#### Problema: Middleware não executa

**Diagnóstico**:
```go
middleware := func(req *surf.Request) error {
    fmt.Println("Middleware executou") // Debug
    return nil
}

client := surf.NewClient().
    Builder().
    With(middleware, 10).
    Build()

resp := client.Get(url).Do()
// Se não printar, middleware não executou
```

**Causas**:
- Middleware não foi adicionado corretamente
- Erro em middleware anterior parou pipeline

**Solução**:
```go
// Verificar que middleware foi adicionado
client := surf.NewClient().
    Builder().
    With(middleware1, 10). // ✅
    With(middleware2, 20). // ✅
    Build()
```

#### Problema: Ordem de middleware incorreta

**Causa**: Prioridades invertidas

**Solução**:
```go
// Prioridades menores executam PRIMEIRO
client := surf.NewClient().
    Builder().
    With(authMiddleware, 0).    // 1º (auth primeiro)
    With(loggingMiddleware, 10). // 2º
    With(metricsMiddleware, 20). // 3º
    Build()
```

---

### 6. Import Errors

#### Problema: `cannot find package`

**Causa**: Dependência não baixada

**Solução**:
```bash
# Baixar dependências
go get github.com/enetx/surf

# Atualizar go.mod
go mod tidy

# Verificar
go list -m all
```

#### Problema: `ambiguous import`

**Causa**: Múltiplos pacotes com mesmo nome

**Solução**:
```go
// Usar alias
import (
    surf "github.com/enetx/surf"
    stdhttp "net/http"
)
```

---

### 7. Git Issues

#### Problema: `merge conflict`

**Solução**:
```bash
# 1. Ver conflitos
git status

# 2. Abrir arquivo com conflito
# Procurar por:
# <<<<<<< HEAD
# seu código
# =======
# código do main
# >>>>>>> origin/main

# 3. Resolver manualmente

# 4. Adicionar
git add arquivo.go

# 5. Continuar
git rebase --continue
```

#### Problema: `failed to push`

**Causa**: Branch divergiu

**Solução**:
```bash
# Atualizar branch
git fetch origin
git rebase origin/main

# Se conflitos, resolver e continuar
git rebase --continue

# Force push (cuidado!)
git push --force-with-lease
```

---

### 8. Debugging

#### Ativar Debug Mode

```go
client := surf.NewClient().
    Builder().
    Debug(). // Ativa debug
    Build()

// Ver requests/responses no console
resp := client.Get("https://httpbin.org/get").Do()
```

#### Print Debug Info

```go
req := client.Get(url)

// Debug request
fmt.Printf("URL: %s\n", req.GetRequest().URL)
fmt.Printf("Method: %s\n", req.GetRequest().Method)
fmt.Printf("Headers: %+v\n", req.GetRequest().Header)

resp := req.Do()

// Debug response
fmt.Printf("Status: %d\n", resp.Unwrap().StatusCode)
fmt.Printf("Time: %v\n", resp.Unwrap().Time)
fmt.Printf("Body: %s\n", resp.Unwrap().Body.String())
```

#### Usar Delve (Debugger)

```bash
# Instalar
go install github.com/go-delve/delve/cmd/dlv@latest

# Debug teste
dlv test ./tests/client_test.go

# Dentro do delve:
(dlv) break TestClientGet
(dlv) continue
(dlv) print client
(dlv) next
```

---

## 🔧 Ferramentas Úteis

### Go Tools

```bash
# Formatar código
go fmt ./...

# Verificar erros
go vet ./...

# Verificar imports
goimports -w .

# Static analysis
go install honnef.co/go/tools/cmd/staticcheck@latest
staticcheck ./...
```

### Linting

```bash
# Instalar golangci-lint
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest

# Rodar
golangci-lint run

# Auto-fix
golangci-lint run --fix
```

### Testing

```bash
# Cobertura
go test ./... -cover
go test ./... -coverprofile=coverage.out
go tool cover -html=coverage.out

# Race detector
go test ./... -race

# Benchmarks
go test ./... -bench=. -benchmem
```

---

## 📞 Quando Pedir Ajuda

Se ainda tiver problemas:

1. **Issues GitHub**: [github.com/enetx/surf/issues](https://github.com/enetx/surf/issues)
2. **Discussões**: [github.com/enetx/surf/discussions](https://github.com/enetx/surf/discussions)

**Ao reportar**:
- Descrever problema claramente
- Incluir código que reproduz
- Incluir output de erro completo
- Informar: Go version, OS, Surf version

---

## 🔗 Ver Também

- [Contributing](contributing.md) - Guia de contribuição
- [Git Workflow](git-workflow.md) - Fluxo com Git
- [Code Review](code-review.md) - Processo de review
- [AI Maintenance Guide](../ai-guides/ai-maintenance-guide.md) - Para IAs
