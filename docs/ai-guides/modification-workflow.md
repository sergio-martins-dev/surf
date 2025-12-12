# 📋 Workflow de Modificação - Processo Obrigatório

**Última atualização**: 2025-12-12  
**Status**: Ativo - PROCESSO OBRIGATÓRIO  
**Prioridade**: 🔴 CRÍTICA  
**Audience**: IAs realizando modificações de código

---

## 🎯 Objetivo

Este documento define o **processo obrigatório** para realizar qualquer modificação no projeto Surf. Seguir este workflow garante:
- ✅ Mudanças seguras e testadas
- ✅ Documentação sincronizada
- ✅ Histórico rastreável
- ✅ Reversibilidade garantida

---

## 📊 Fluxo Geral

```mermaid
graph TD
    A[Solicitação de Modificação] --> B{Consultar<br/>critical-files.md}
    B -->|Arquivo Crítico| C[PARE: Revisão Manual]
    B -->|Arquivo Seguro| D[Fase 1: Análise]
    D --> E[Fase 2: Planejamento]
    E --> F[Fase 3: Implementação]
    F --> G[Fase 4: Testes]
    G -->|Falhou| F
    G -->|Passou| H[Fase 5: Documentação]
    H --> I[Fase 6: Registro]
    I --> J[Concluído]
    C --> K[Aguardar Aprovação]
```

---

## 📋 FASE 1: Análise (OBRIGATÓRIA)

### 1.1 Verificar Criticidade

```bash
# Checklist de verificação
- [ ] Consultei docs/ai-guides/critical-files.md
- [ ] Identifiquei nível de criticidade do arquivo
- [ ] Se Nível 1 (Proibido): PARE e solicite revisão manual
- [ ] Se Nível 2 (Cuidado): Continue com atenção extrema
- [ ] Se Nível 3 (Seguro): Continue normalmente
```

### 1.2 Entender Contexto

```bash
# Leitura obrigatória
- [ ] Li documentação do módulo em docs/modules/
- [ ] Li o código do arquivo completo
- [ ] Identifiquei dependências (imports)
- [ ] Identifiquei dependentes (grep ou semantic search)
- [ ] Verifiquei se há testes existentes
```

**Comandos úteis**:
```bash
# Ver dependências do arquivo
grep -r "import.*myfile" .

# Ver quem usa funções deste arquivo
grep -r "FunctionName" . --exclude-dir=vendor

# Ver testes relacionados
ls tests/*myfile*_test.go
```

### 1.3 Compreender Comportamento Atual

```go
// Documentar comportamento ANTES da modificação
/*
COMPORTAMENTO ATUAL:
- Entrada: X
- Processamento: Y
- Saída: Z
- Edge cases: A, B, C
- Limitações: D, E
*/
```

---

## 📋 FASE 2: Planejamento (OBRIGATÓRIA)

### 2.1 Definir Objetivo Claro

```markdown
**Objetivo da Modificação**:
- O que: [Descrição específica]
- Por que: [Razão da mudança]
- Como: [Abordagem técnica]

**Comportamento Esperado**:
- Entrada: [...]
- Processamento: [...]
- Saída: [...]
- Edge cases tratados: [...]

**Impacto**:
- Arquivos afetados: [...]
- APIs públicas alteradas: [Sim/Não]
- Breaking changes: [Sim/Não]
- Performance: [Melhor/Igual/Pior]
```

### 2.2 Planejar Testes

```markdown
**Testes Necessários**:

Unitários:
- [ ] Teste caso normal
- [ ] Teste com input inválido
- [ ] Teste edge cases
- [ ] Teste com nil values
- [ ] Teste concorrência (se aplicável)

Integração:
- [ ] Teste com outros módulos
- [ ] Teste end-to-end
- [ ] Teste com exemplos reais

Performance:
- [ ] Benchmark (se mudança significativa)
```

### 2.3 Planejar Reversão

```markdown
**Plano de Reversão**:
- Commit hash atual: [...]
- Arquivos que serão modificados: [...]
- Como reverter: git revert <hash> ou manual
- Dependências a considerar: [...]
```

---

## 📋 FASE 3: Implementação (OBRIGATÓRIA)

### 3.1 Preparar Ambiente

```bash
# Garantir código limpo
git status # Deve estar limpo

# Criar branch se usando git
git checkout -b feature/my-modification

# Garantir dependências atualizadas
go mod download
go mod tidy
```

### 3.2 Implementar Mudança

**Princípios**:
1. **Incremental** - Faça pequenas mudanças por vez
2. **Testável** - Compile e teste após cada mudança
3. **Reversível** - Commits pequenos e focados
4. **Documentado** - Comentários inline para decisões não-óbvias

**Template de código**:
```go
// [IA] MODIFICAÇÃO: <Data> - <Descrição breve>
// Razão: <Por que esta mudança foi necessária>
// Comportamento anterior: <O que era antes>
// Comportamento novo: <O que é agora>
// Relacionado: docs/changelog/YYYYMMDD_<nome>.md

func MyModifiedFunction() {
    // Implementação
}
```

### 3.3 Validar Compilação

```bash
# Compilar tudo
go build ./...

# Verificar erros
echo $?  # Deve ser 0

# Rodar go fmt
go fmt ./...

# Rodar linter (se disponível)
golangci-lint run
```

---

## 📋 FASE 4: Testes (OBRIGATÓRIA)

### 4.1 Testes Unitários

```bash
# Rodar testes do arquivo modificado
go test ./tests/<module>_test.go -v

# Rodar todos os testes
go test ./... -v

# Verificar coverage
go test ./... -cover

# Coverage detalhado
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out -o coverage.html
```

**Critério de Aprovação**:
- ✅ Todos os testes passam
- ✅ Coverage >= 80% (ou não diminuiu)
- ✅ Nenhum teste flaky (roda 10x e passa sempre)

### 4.2 Testes de Race Condition

```bash
# OBRIGATÓRIO para código concorrente
go test ./... -race -v
```

**Critério de Aprovação**:
- ✅ Nenhuma race condition detectada

### 4.3 Testes de Integração

```bash
# Rodar exemplos relevantes
go run examples/get.go
go run examples/impersonate.go
go run examples/<relevant>.go

# Verificar todos exemplos compilam
for file in examples/*.go; do
    echo "Testing $file"
    go build "$file" || echo "❌ FAILED: $file"
done
```

**Critério de Aprovação**:
- ✅ Exemplos executam sem erro
- ✅ Saída é esperada

### 4.4 Testes de Performance (Se aplicável)

```bash
# Benchmark antes (se modificou performance)
git stash
go test -bench=. -benchmem ./... > bench_before.txt
git stash pop

# Benchmark depois
go test -bench=. -benchmem ./... > bench_after.txt

# Comparar
benchcmp bench_before.txt bench_after.txt
```

**Critério de Aprovação**:
- ✅ Performance não degradou >10%
- ✅ Alocações não aumentaram significativamente

---

## 📋 FASE 5: Documentação (OBRIGATÓRIA)

### 5.1 Atualizar Comentários de Código

```go
// ✅ CORRETO - Documentar decisões não-óbvias
// calculateTimeout uses exponential backoff because linear
// backoff caused thundering herd under high load (see issue #123)
func calculateTimeout(attempt int) time.Duration {
    return time.Second * time.Duration(math.Pow(2, float64(attempt)))
}

// ❌ ERRADO - Comentário óbvio
// Add adds two numbers
func Add(a, b int) int {
    return a + b
}
```

### 5.2 Atualizar Documentação do Módulo

```bash
# Identificar documentação relevante
- [ ] docs/modules/<module>.md - Atualizar se comportamento mudou
- [ ] docs/api/*.md - Atualizar se API pública mudou
- [ ] README.md do projeto - Atualizar se feature importante
```

**Template de atualização**:
```markdown
## [Seção Relevante]

*Atualizado em: YYYY-MM-DD*

### Mudança

[Descrição da mudança]

### Antes

```go
// Código/comportamento antigo
```

### Depois

```go
// Código/comportamento novo
```

### Migração

[Como usuários devem migrar, se aplicável]
```

### 5.3 Atualizar Exemplos

```bash
# Se API mudou, atualizar exemplos
- [ ] examples/ relevantes atualizados
- [ ] Exemplos testados e funcionando
```

---

## 📋 FASE 6: Registro (OBRIGATÓRIA)

### 6.1 Criar Changelog Entry

```bash
# Criar arquivo de changelog
cd docs/changelog/
cp TEMPLATE.md YYYYMMDD_HHmm_<short-description>.md

# Exemplo
cp TEMPLATE.md 20251212_1430_add-retry-logic.md
```

**Preencher template**:
```markdown
# Changelog Entry

**Data**: 2025-12-12 14:30  
**Tipo**: [Feature/Bugfix/Refactor/Breaking]  
**Módulo**: [Nome do módulo]  
**Arquivos Afetados**: 
- file1.go
- file2.go

## Resumo

[Descrição em 2-3 frases]

## Detalhes Técnicos

### O Que Mudou
[...]

### Por Que Mudou
[...]

### Como Funciona Agora
[...]

## Impacto

- **Breaking Changes**: [Sim/Não]
- **API Pública**: [Alterada/Não alterada]
- **Performance**: [Melhorou/Manteve/Degradou]
- **Dependências**: [Adicionou/Removeu/Manteve]

## Testes

- [x] Testes unitários passam
- [x] Testes de integração passam
- [x] Coverage mantido/melhorado
- [x] Exemplos funcionam

## Migração

[Se breaking change, como migrar]

## Notas para Futuras IAs

[Avisos ou contexto importante]
```

### 6.2 Atualizar Índice de Changelog

```bash
# Editar docs/changelog/INDEX.md
# Adicionar entrada no topo da lista
```

**Formato**:
```markdown
## 2025-12-12

- [14:30] [Feature] Add retry logic with exponential backoff ([20251212_1430_add-retry-logic.md](20251212_1430_add-retry-logic.md))
```

---

## ✅ Checklist Final

Antes de considerar modificação completa:

### Código
- [ ] Compila sem erros
- [ ] Sem warnings
- [ ] Formatado com `go fmt`
- [ ] Linter passa
- [ ] Comentários atualizados

### Testes
- [ ] Testes unitários passam
- [ ] Testes de integração passam
- [ ] Coverage >= 80%
- [ ] Sem race conditions (`-race`)
- [ ] Exemplos funcionam

### Documentação
- [ ] Comentários inline atualizados
- [ ] Documentação do módulo atualizada
- [ ] API docs atualizado (se aplicável)
- [ ] Exemplos atualizados (se aplicável)

### Registro
- [ ] Changelog entry criado
- [ ] Índice de changelog atualizado
- [ ] Decisões de design documentadas

### Revisão
- [ ] Revisei o diff completo
- [ ] Verifiquei edge cases
- [ ] Pensei em casos de falha
- [ ] Considerei impacto em usuários

---

## 🚨 Quando PARAR e Pedir Revisão

**PARE IMEDIATAMENTE** e solicite revisão manual se:

- ❌ Modificando arquivo Nível 1 (Proibido)
- ❌ Testes falhando e não sabe por quê
- ❌ Race conditions detectadas
- ❌ Performance degradou >10%
- ❌ Breaking change não-intencional
- ❌ Não entende completamente o código existente
- ❌ Mudança afeta múltiplos módulos
- ❌ Não sabe como testar adequadamente

---

## 📝 Template de Commit (Se usando Git)

```bash
git add <files>
git commit -m "feat: Add retry logic with exponential backoff

- Implemented exponential backoff for retry mechanism
- Added tests for retry logic
- Updated documentation
- See docs/changelog/20251212_1430_add-retry-logic.md

Tested:
- All tests pass
- No race conditions
- Coverage maintained at 85%"
```

**Formato de mensagem**:
```
<type>: <subject>

<body>

<footer>
```

**Types**:
- `feat`: Nova feature
- `fix`: Bug fix
- `refactor`: Refatoração
- `test`: Adicionar testes
- `docs`: Apenas documentação
- `perf`: Melhoria de performance
- `chore`: Manutenção

---

## 🔄 Processo de Reversão

Se algo der errado:

### 1. Identificar Problema

```bash
# Ver últimas mudanças
git log --oneline -n 10

# Ver diff
git diff HEAD~1
```

### 2. Reverter

```bash
# Reverter último commit
git revert HEAD

# Reverter commit específico
git revert <hash>

# Reverter mudanças não commitadas
git checkout -- <file>

# Reverter tudo
git reset --hard HEAD
```

### 3. Documentar

Criar changelog de reversão:
```markdown
# Changelog Entry - REVERSÃO

**Data**: 2025-12-12 15:00  
**Tipo**: Revert  
**Módulo**: [...]  

## Resumo

Revertida mudança de [data anterior] porque [razão].

## Problema Encontrado

[Descrição do problema]

## Ação Tomada

git revert <hash>

## Status

Código retornado ao estado anterior. Problema será revisado.
```

---

## 🎓 Exemplos Práticos

### Exemplo 1: Adicionar Método Simples

```bash
# 1. Análise
- Arquivo: client.go (Nível 2)
- Impacto: Adicionar método público

# 2. Planejamento
- Método: Options(url) para fazer request OPTIONS
- Segue padrão de Get(), Post(), etc
- Testes: unit test + exemplo

# 3. Implementação
func (c *Client) Options(rawURL g.String) *Request {
    req := &Request{
        request: c.newRequest(http.MethodOptions, rawURL, nil),
        cli:     c,
    }
    return req
}

# 4. Testes
- Criar tests/client_test.go::TestOptions()
- go test ./tests/client_test.go -v -run TestOptions

# 5. Documentação
- Atualizar docs/modules/client.md
- Adicionar exemplo em examples/options.go

# 6. Registro
- Criar docs/changelog/20251212_1500_add-options-method.md
- Atualizar docs/changelog/INDEX.md
```

### Exemplo 2: Corrigir Bug

```bash
# 1. Análise
- Arquivo: response.go (Nível 3)
- Bug: Body.Close() não verificava nil

# 2. Planejamento
- Adicionar verificação nil antes de Close()
- Não altera API pública
- Teste: verificar com body nil

# 3. Implementação
func (b *Body) Close() error {
    if b == nil || b.ReadCloser == nil {
        return nil
    }
    return b.ReadCloser.Close()
}

# 4. Testes
- Adicionar teste em tests/response_test.go

# 5. Documentação
- Atualizar comentário da função

# 6. Registro
- Criar changelog de bugfix
```

---

## 📚 Recursos

- [AI Maintenance Guide](ai-maintenance-guide.md)
- [Critical Files](critical-files.md)
- [Prompts Library](prompts-library.md)
- [Módulos](../modules/)
- [Testing Guide](../testing/overview.md)

---

**LEMBRE-SE**: Este workflow não é burocracia, é **PROTEÇÃO**. Cada fase previne classes específicas de bugs.
