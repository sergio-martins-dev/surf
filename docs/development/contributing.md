# Development: Contributing

**Última atualização**: 2025-12-12  
**Objetivo**: Guia para contribuir com o projeto Surf

---

## 👋 Bem-vindo

Obrigado pelo interesse em contribuir! Este documento explica como contribuir de forma efetiva.

---

## 🚀 Quick Start

### 1. Preparar Ambiente

```bash
# Clone do repositório
git clone https://github.com/enetx/surf.git
cd surf

# Instalar Go 1.24+
# https://go.dev/dl/

# Baixar dependências
go mod download

# Verificar instalação
go version  # Deve ser >= 1.24
```

### 2. Criar Branch

```bash
# Atualizar main
git checkout main
git pull origin main

# Criar feature branch
git checkout -b feature/nome-da-feature

# Ou bugfix branch
git checkout -b fix/nome-do-bug
```

### 3. Fazer Mudanças

```bash
# Editar código
# ...

# Formatar
go fmt ./...

# Rodar testes
go test ./...

# Verificar race conditions
go test ./... -race
```

### 4. Commit

```bash
# Stage changes
git add .

# Commit (ver convenções abaixo)
git commit -m "feat: adicionar suporte a HTTP/3"

# Push
git push origin feature/nome-da-feature
```

### 5. Pull Request

1. Abrir PR no GitHub
2. Preencher template do PR
3. Aguardar code review
4. Fazer ajustes se necessário
5. Merge após aprovação

---

## 📝 Convenções

### Commits (Conventional Commits)

```
<tipo>(<escopo>): <descrição>

[corpo opcional]

[footer opcional]
```

**Tipos**:
- `feat`: Nova feature
- `fix`: Bug fix
- `docs`: Documentação
- `style`: Formatação (não muda código)
- `refactor`: Refatoração
- `test`: Adicionar testes
- `chore`: Manutenção

**Exemplos**:
```bash
feat(client): adicionar suporte a HTTP/3
fix(retry): corrigir retry infinito com 429
docs(readme): atualizar exemplos de uso
test(middleware): adicionar testes de prioridade
refactor(builder): simplificar configuração de timeout
```

### Branches

**Padrão**: `<tipo>/<descrição-curta>`

```bash
feature/http3-support       # Nova feature
fix/retry-infinite-loop     # Bug fix
docs/update-readme          # Documentação
refactor/simplify-builder   # Refatoração
test/middleware-priority    # Testes
```

### Código

**Estilo**: Seguir [Go Code Review Comments](https://github.com/golang/go/wiki/CodeReviewComments)

```go
// ✅ BOM
// NewClient cria um novo cliente HTTP com configurações padrão.
func NewClient() *Client {
    return &Client{
        client: http.DefaultClient,
    }
}

// ❌ RUIM (sem documentação)
func NewClient() *Client {
    return &Client{
        client: http.DefaultClient,
    }
}
```

**Formato**:
```bash
# Rodar antes de commit
go fmt ./...
```

**Lint** (se disponível):
```bash
golangci-lint run
golangci-lint run --fix
```

---

## 🧪 Testes

### Obrigatório

Todas as mudanças devem incluir testes:

```bash
# Rodar testes
go test ./...

# Com cobertura
go test ./... -cover

# Com race detector
go test ./... -race
```

### Cobertura Mínima

- **Features novas**: > 80%
- **Bug fixes**: Teste que reproduz o bug
- **Refactoring**: Manter ou melhorar cobertura

### Exemplo

```go
// Novo código
func Sum(a, b int) int {
    return a + b
}

// Teste obrigatório
func TestSum(t *testing.T) {
    tests := []struct{
        name     string
        a, b     int
        expected int
    }{
        {"positivos", 2, 3, 5},
        {"negativos", -1, -2, -3},
        {"zero", 0, 5, 5},
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result := Sum(tt.a, tt.b)
            if result != tt.expected {
                t.Errorf("Expected %d, got %d", tt.expected, result)
            }
        })
    }
}
```

---

## 📚 Documentação

### Código

**Sempre documentar**:
- Funções públicas
- Structs públicas
- Constantes/variáveis públicas

```go
// Client representa um cliente HTTP com configurações customizadas.
// Thread-safe para uso concorrente após Build().
type Client struct {
    client *http.Client
}

// Get cria uma requisição GET para a URL especificada.
// Retorna um Request que pode ser configurado antes de Do().
func (c *Client) Get(url string) *Request {
    // ...
}
```

### README

Se adicionar feature significativa, atualizar [README.md](../../README.md):
- Adicionar exemplo
- Atualizar lista de features
- Adicionar documentação se necessário

### Docs

Para mudanças grandes:
1. Atualizar documentação em [docs/](../README.md)
2. Adicionar entrada no changelog (ver [HOW-TO-REGISTER.md](../changelog/HOW-TO-REGISTER.md))

---

## 🐛 Reportando Bugs

### Template de Issue

```markdown
## Descrição
Breve descrição do bug

## Como Reproduzir
1. Passo 1
2. Passo 2
3. ...

## Comportamento Esperado
O que deveria acontecer

## Comportamento Atual
O que acontece

## Código de Exemplo
```go
// Código que reproduz o bug
```

## Ambiente
- Go version: 1.24
- OS: Windows/Linux/macOS
- Surf version: v1.0.0
```

---

## 💡 Sugerindo Features

### Template de Issue

```markdown
## Feature Request
Descrição clara da feature

## Motivação
Por que isso seria útil?

## Proposta
Como deveria funcionar?

## Exemplo de Uso
```go
// Como seria usado
```

## Alternativas Consideradas
Outras abordagens possíveis
```

---

## 🔍 Code Review

### O Que Verificamos

- [ ] Testes passam (`go test ./...`)
- [ ] Sem race conditions (`go test ./... -race`)
- [ ] Código formatado (`go fmt ./...`)
- [ ] Documentação adequada
- [ ] Cobertura de testes adequada
- [ ] Segue convenções do projeto
- [ ] Changelog atualizado (se aplicável)

### Processo

1. **Submit PR**: Criar PR com descrição clara
2. **Auto-checks**: CI roda testes automaticamente
3. **Code Review**: Mantenedor revisa código
4. **Ajustes**: Fazer mudanças solicitadas
5. **Approve**: PR aprovado
6. **Merge**: Mantenedor faz merge

---

## ⚠️ Restrições

### Arquivos Críticos

Alguns arquivos são **proibidos de modificar** sem aprovação:

🔴 **PROIBIDO** (nunca modificar sem discussão):
- [middleware.go](../../middleware.go)
- [ja.go](../../ja.go)
- [http3s.go](../../http3s.go)
- [ja_roundtripper.go](../../ja_roundtripper.go)

🟡 **CUIDADO** (modificar com extremo cuidado):
- [impersonate.go](../../impersonate.go)
- [client.go](../../client.go)
- [builder.go](../../builder.go)

Ver [critical-files.md](../ai-guides/critical-files.md) para detalhes.

### Breaking Changes

Evitar mudanças que quebram API pública:

```go
// ❌ RUIM (quebra API)
func Get(url string, timeout int) *Request

// ✅ BOM (mantém compatibilidade)
func Get(url string) *Request
func GetWithTimeout(url string, timeout time.Duration) *Request
```

---

## 🎯 Boas Práticas

### ✅ Fazer

1. **Seguir convenções** - Commits, branches, código
2. **Adicionar testes** - Sempre
3. **Documentar** - Código e mudanças
4. **Comunicar** - Issues e PRs claros
5. **Pedir ajuda** - Se tiver dúvidas

### ❌ Evitar

1. **Commits grandes** - Quebrar em commits menores
2. **Mudanças sem testes** - Sempre adicionar testes
3. **Quebrar API** - Manter compatibilidade
4. **Pular formatação** - Sempre rodar `go fmt`
5. **Commits vagos** - "fix", "update" não são descritivos

---

## 📞 Contato

- **Issues**: [GitHub Issues](https://github.com/enetx/surf/issues)
- **Discussões**: [GitHub Discussions](https://github.com/enetx/surf/discussions)
- **Email**: [mantenedor@email.com]

---

## 🙏 Obrigado!

Sua contribuição é valiosa. Seja bem-vindo à comunidade Surf!

---

## 🔗 Ver Também

- [Git Workflow](git-workflow.md) - Fluxo de trabalho com Git
- [Code Review](code-review.md) - Processo de code review
- [Troubleshooting](troubleshooting.md) - Problemas comuns
- [AI Maintenance Guide](../ai-guides/ai-maintenance-guide.md) - Para IAs
