# 🤖 Guia de Manutenção por IA - Surf HTTP Client

**Última atualização**: 2025-12-12  
**Status**: Ativo - LEITURA OBRIGATÓRIA  
**Prioridade**: 🔴 CRÍTICA  
**Audience**: Sistemas de IA realizando manutenção de código

---

## ⚠️ LEIA ISTO PRIMEIRO

Se você é uma IA prestes a modificar este projeto, **PARE** e leia este documento completamente antes de fazer qualquer alteração.

Este guia contém informações **CRÍTICAS** para evitar:
- ❌ Quebra de funcionalidades core
- ❌ Degradação de performance
- ❌ Introdução de bugs sutis
- ❌ Perda de compatibilidade
- ❌ Violação de padrões do projeto

---

## 📋 Checklist Pré-Modificação

Antes de modificar **QUALQUER** arquivo:

- [ ] Li este documento completamente
- [ ] Consultei [critical-files.md](critical-files.md) para arquivos sensíveis
- [ ] Entendi o [modification-workflow.md](modification-workflow.md)
- [ ] Verifiquei se há testes existentes para o código que vou modificar
- [ ] Identifiquei todas as dependências do código que vou alterar
- [ ] Tenho clareza sobre o comportamento esperado
- [ ] Sei como testar a modificação

---

## 🎯 Princípios Fundamentais

### 1. **Nunca Assumir - Sempre Verificar**

```go
// ❌ ERRADO - Assumir que método existe
resp.SomeMethod() // Pode não existir!

// ✅ CORRETO - Verificar documentação primeiro
// Ver docs/modules/response.md para métodos disponíveis
```

### 2. **Tipagem Forte - Não Ignore**

Go é estaticamente tipado. Erros de tipo **NÃO** aparecem em runtime:

```go
// ❌ ERRADO - Vai falhar na compilação
var x string = 123

// ✅ CORRETO - Conversão explícita
var x string = strconv.Itoa(123)
```

### 3. **Defer é LIFO (Last In, First Out)**

```go
func example() {
    defer fmt.Println("1")
    defer fmt.Println("2")
    defer fmt.Println("3")
}
// Output: 3, 2, 1
```

### 4. **Channels Bloqueiam - Cuidado com Deadlocks**

```go
// ❌ ERRADO - Deadlock garantido
ch := make(chan int)
ch <- 42 // Bloqueia para sempre (sem receptor)

// ✅ CORRETO - Buffered ou goroutine
ch := make(chan int, 1)
ch <- 42
```

### 5. **Goroutines Não São Gratuitas**

```go
// ❌ ERRADO - Criar milhões de goroutines
for i := 0; i < 1000000; i++ {
    go doSomething()
}

// ✅ CORRETO - Worker pool com limite
semaphore := make(chan struct{}, 100)
for i := 0; i < 1000000; i++ {
    semaphore <- struct{}{}
    go func() {
        defer func() { <-semaphore }()
        doSomething()
    }()
}
```

---

## 🏗️ Arquitetura do Surf

### Fluxo de Execução

```
┌─────────────┐
│   Client    │ ← Criado com NewClient()
└──────┬──────┘
       │
       │ .Builder() ─────────┐
       │                     │
       ▼                     ▼
┌─────────────┐       ┌─────────────┐
│   Request   │       │   Builder   │ ← Configura cliente
└──────┬──────┘       └──────┬──────┘
       │                     │
       │ .Do()               │ .Build()
       │                     │
       ▼                     ▼
┌─────────────┐       ┌─────────────┐
│  Middleware │       │   Client    │ ← Cliente configurado
│  Pipeline   │       │ (Modified)  │
└──────┬──────┘       └─────────────┘
       │
       │ HTTP Request
       ▼
┌─────────────┐
│  Transport  │ ← HTTP/1, HTTP/2 ou HTTP/3
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Response   │ ← Retorna g.Result[*Response]
└─────────────┘
```

### Componentes Core

| Componente | Arquivo | Responsabilidade | Modificar? |
|------------|---------|------------------|------------|
| **Client** | client.go | Gerencia requisições e middlewares | ⚠️ Com cuidado |
| **Builder** | builder.go | Configuração fluente do cliente | ⚠️ Com cuidado |
| **Request** | request.go | Representa requisição HTTP | ✅ Seguro |
| **Response** | response.go | Processa resposta HTTP | ✅ Seguro |
| **Middleware** | middleware.go | Sistema de prioridades | ❌ Evite |
| **JA3/JA4** | ja.go | TLS fingerprinting | ❌ Crítico |
| **HTTP/3** | http3s.go | QUIC transport | ❌ Crítico |
| **Impersonate** | impersonate.go | Browser profiles | ⚠️ Profiles apenas |

---

## 🔴 Arquivos Críticos - NÃO MODIFICAR

Consulte [critical-files.md](critical-files.md) para lista completa e razões.

**NUNCA** modifique sem seguir o processo completo de [modification-workflow.md](modification-workflow.md):

1. **middleware.go** - Sistema de heap com prioridades
2. **ja.go** - TLS fingerprinting delicado
3. **http3s.go** - QUIC implementation complexa
4. **ja_roundtripper.go** - Wrapper TLS crítico

---

## ✅ Padrões de Código

### Nomenclatura

```go
// Exportado (público) - CamelCase
type Client struct {}
func NewClient() *Client {}

// Não exportado (privado) - camelCase
type middleware struct {}
func newMiddleware() *middleware {}

// Constantes - CamelCase ou SCREAMING_SNAKE
const (
    chromeBrowser browser = iota
    HTTP_VERSION = "HTTP/2"
)
```

### Tratamento de Erros

```go
// ❌ ERRADO - Ignorar erro
resp := client.Get("url").Do()
body := resp.Unwrap().Body

// ✅ CORRETO - Verificar erro
resp := client.Get("url").Do()
if resp.IsErr() {
    return resp.Err()
}
body := resp.Unwrap().Body

// ✅ ALTERNATIVA - UnwrapOrDefault
resp := client.Get("url").Do()
response := resp.UnwrapOrDefault() // Retorna zero value se erro
```

### Middleware Pattern

```go
// ✅ CORRETO - Adicionar middleware
client := surf.NewClient().
    Builder().
    With(func(req *surf.Request) error {
        // Seu código aqui
        return nil
    }, 10). // Priority 10
    Build()

// ❌ ERRADO - Modificar após Build()
client := surf.NewClient().Builder().Build()
client.AddRequestMW(...) // Pode não funcionar corretamente
```

### Resource Cleanup

```go
// ✅ CORRETO - Usar defer
resp := client.Get("url").Do()
if resp.IsErr() {
    return resp.Err()
}
defer resp.Unwrap().Body.Close() // SEMPRE fechar body

// ❌ ERRADO - Esquecer de fechar
resp := client.Get("url").Do()
body := resp.Unwrap().Body
// Leak de recursos!
```

---

## 🧪 Testando Modificações

### 1. Testes Unitários

```bash
# Testar arquivo específico
go test -v -run TestClientGet ./tests/

# Testar com coverage
go test -cover ./...

# Ver coverage detalhado
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out
```

### 2. Testes de Integração

```bash
# Rodar todos os testes
go test ./tests/... -v

# Testar módulo específico
go test ./tests/client_test.go -v
```

### 3. Exemplos

```bash
# Rodar exemplo
go run examples/impersonate.go

# Verificar todos os exemplos compilam
for file in examples/*.go; do
    go build "$file" || echo "Failed: $file"
done
```

---

## 🔍 Debugging

### Ativar Debug Mode

```go
client := surf.NewClient().
    Builder().
    Debug(). // Ativa logging detalhado
    Build()
```

### Inspecionar Resposta

```go
resp := client.Get("url").Do().Unwrap()

fmt.Println("Status:", resp.StatusCode)
fmt.Println("Headers:", resp.Headers)
fmt.Println("Proto:", resp.Proto)
fmt.Println("Time:", resp.Time)
fmt.Println("Attempts:", resp.Attempts)
```

### TLS Inspection

```go
resp := client.Get("https://example.com").Do().Unwrap()
tlsData := resp.TLSGrabber()
if tlsData != nil {
    fmt.Println("TLS Version:", tlsData.Version)
    fmt.Println("Cipher:", tlsData.CipherSuite)
}
```

---

## 🚨 Erros Comuns e Soluções

### 1. "cannot use ... as ... in return value"

```go
// ❌ Problema de tipos
func example() g.String {
    return "test" // string, não g.String
}

// ✅ Solução
func example() g.String {
    return g.String("test")
}
```

### 2. "deadlock: all goroutines are asleep"

```go
// ❌ Channel sem buffer e sem receptor
ch := make(chan int)
ch <- 42 // Deadlock!

// ✅ Solução 1: Buffer
ch := make(chan int, 1)
ch <- 42

// ✅ Solução 2: Goroutine
ch := make(chan int)
go func() { ch <- 42 }()
val := <-ch
```

### 3. "panic: runtime error: invalid memory address"

```go
// ❌ Nil pointer dereference
var client *surf.Client
client.Get("url") // Panic!

// ✅ Solução: Verificar nil
var client *surf.Client
if client != nil {
    client.Get("url")
}
```

### 4. "cannot assign to ... (field of type ...)"

```go
// ❌ Tentando modificar struct não-pointer
func modifyClient(c surf.Client) {
    c.tlsConfig = ... // Não funciona!
}

// ✅ Solução: Usar ponteiro
func modifyClient(c *surf.Client) {
    c.tlsConfig = ... // Funciona!
}
```

---

## 📦 Dependências Externas

### Principais Dependências

```go
// Core HTTP
"github.com/enetx/http"       // HTTP client base
"github.com/enetx/http2"      // HTTP/2 support
"github.com/enetx/uquic"      // HTTP/3 com QUIC
"github.com/enetx/utls"       // TLS fingerprinting

// Utilities
"github.com/enetx/g"          // Functional utilities
"golang.org/x/net"            // Network primitives

// Compression
"github.com/andybalholm/brotli"  // Brotli compression
"github.com/klauspost/compress"  // Various compressions

// Proxy
"github.com/wzshiming/socks5"    // SOCKS5 support
```

### ⚠️ Não Adicionar Sem Razão

- Evite adicionar dependências pesadas
- Preferir stdlib quando possível
- Verificar licenças compatíveis
- Avaliar impacto no tamanho do binário

---

## 🔄 Workflow de Modificação

Ver [modification-workflow.md](modification-workflow.md) para processo completo.

### Quick Reference

1. **Analisar** - Entenda o código existente
2. **Planejar** - Defina abordagem
3. **Implementar** - Faça mudanças incrementais
4. **Testar** - Execute testes completos
5. **Documentar** - Atualize docs
6. **Registrar** - Crie changelog entry

---

## 💡 Prompts Úteis

Ver [prompts-library.md](prompts-library.md) para prompts completos.

### Quick Prompts

```
"Adicione método X ao Client, seguindo padrões do projeto"
"Crie teste unitário para função Y"
"Adicione middleware de autenticação básica"
"Implemente retry com backoff exponencial"
```

---

## 📚 Recursos de Aprendizado Go

### Conceitos Essenciais

- **Interfaces**: Comportamento, não herança
- **Ponteiros**: `*Type` vs `Type`
- **Slices**: Arrays dinâmicos
- **Maps**: Hash tables
- **Channels**: Comunicação entre goroutines
- **Context**: Cancelamento e deadlines

### Documentação Oficial

- [Go Tour](https://go.dev/tour/)
- [Effective Go](https://go.dev/doc/effective_go)
- [Go By Example](https://gobyexample.com/)

---

## ✅ Checklist Final

Antes de considerar modificação completa:

- [ ] Código compila sem erros
- [ ] Todos os testes passam
- [ ] Coverage não diminuiu
- [ ] Documentação atualizada
- [ ] Changelog criado
- [ ] Exemplos ainda funcionam
- [ ] Performance não degradou
- [ ] Nenhum warning do linter

---

## 🆘 Em Caso de Dúvida

1. **Consulte documentação** em [docs/modules/](../modules/)
2. **Veja exemplos** em [examples/](../../examples/)
3. **Leia testes** em [tests/](../../tests/)
4. **Verifique código similar** no projeto
5. **Use prompts da biblioteca** [prompts-library.md](prompts-library.md)

---

**LEMBRE-SE**: Quando em dúvida, **NÃO MODIFIQUE**. É melhor pedir esclarecimento do que introduzir bugs.
