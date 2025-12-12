# 📝 Como Registrar Mudanças - Sistema de Changelog

**Última atualização**: 2025-12-12  
**Status**: Ativo - PROCESSO OBRIGATÓRIO  
**Prioridade**: 🔴 CRÍTICA

---

## 🎯 Objetivo

Este documento explica **como e quando** registrar mudanças no projeto Surf usando o sistema de changelog, similar ao sistema de migrations em bancos de dados.

---

## ⚠️ QUANDO Registrar Mudanças

### ✅ SEMPRE Registre Para:

- ✅ Novas features ou funcionalidades
- ✅ Correção de bugs
- ✅ Mudanças de API pública
- ✅ Breaking changes
- ✅ Mudanças de performance significativas
- ✅ Refatorações importantes
- ✅ Mudanças em arquivos críticos (ver [critical-files.md](../ai-guides/critical-files.md))
- ✅ Adição/remoção de dependências
- ✅ Mudanças na arquitetura

### ❌ NÃO Precisa Registrar Para:

- ❌ Correções de typos em comentários
- ❌ Formatação de código (`go fmt`)
- ❌ Atualização de documentação minor (correções gramaticais)
- ❌ Mudanças em arquivos de exemplo sem impacto funcional
- ❌ Mudanças triviais que não afetam comportamento

---

## 📋 Processo Passo-a-Passo

### Passo 1: Preparar Informações

Antes de criar changelog, certifique-se de ter:

```bash
# Checklist de informações
- [ ] Lista de arquivos modificados
- [ ] Razão clara da mudança
- [ ] Comportamento antes vs depois
- [ ] Testes criados/passando
- [ ] Documentação atualizada
- [ ] Tipo de mudança definido
```

### Passo 2: Copiar Template

```bash
cd docs/changelog/

# Copiar template
cp TEMPLATE.md YYYYMMDD_HHmm_short-description.md

# Exemplo real
cp TEMPLATE.md 20251212_1530_add-retry-backoff.md
```

**Convenção de nomenclatura**:
- `YYYYMMDD` - Data: ano, mês, dia
- `HHmm` - Hora e minuto (24h)
- `short-description` - Descrição curta com hífens (não use underscores ou espaços)

**Exemplos válidos**:
```
20251212_1530_add-retry-backoff.md
20251212_1600_fix-nil-pointer-response.md
20251212_1645_refactor-middleware-system.md
20251213_0900_breaking-change-client-api.md
```

### Passo 3: Preencher Template

Abra o arquivo e preencha **todas as seções obrigatórias**:

#### 3.1 Cabeçalho

```markdown
# Changelog Entry

**Data**: 2025-12-12 15:30
**Tipo**: Feature                    # Feature/Bugfix/Refactor/Breaking/Documentation/Performance
**Módulo**: Client                   # Nome do módulo principal afetado
**Autor**: GitHub Copilot / Claude   # Nome da IA ou desenvolvedor
**ID da Mudança**: 20251212_1530_add-retry-backoff
```

#### 3.2 Resumo Executivo

```markdown
## 📋 Resumo Executivo

Adicionado suporte para retry com backoff exponencial. Permite configurar 
número máximo de tentativas e códigos de status HTTP que devem disparar retry.

**Impacto**: Médio
**Breaking Change**: ❌ Não
**Requer Ação do Usuário**: ❌ Não
```

#### 3.3 Motivação

```markdown
## 🎯 Motivação

### Por Que Esta Mudança Foi Necessária?

APIs frequentemente retornam erros temporários (429, 503). Ter retry automático
melhora resiliência das aplicações que usam Surf.

### Qual Era o Comportamento Anterior?

Requisições falhavam imediatamente ao encontrar erro. Usuário tinha que 
implementar retry manualmente.

### Qual é o Comportamento Novo?

Cliente pode ser configurado para fazer retry automático com backoff exponencial.
```

#### 3.4 Detalhes Técnicos

```markdown
## 🔧 Detalhes Técnicos

### Arquivos Modificados

```
✏️  Modificados:
- builder.go - Adicionado método Retry()
- request.go - Implementada lógica de retry em Do()

➕ Adicionados:
- (nenhum)

➖ Removidos:
- (nenhum)
```

### Mudanças na API Pública

**API Modificada**: Sim

```go
// API adicionada
func (b *Builder) Retry(max int, codes []int, wait time.Duration) *Builder
```
```

#### 3.5 Testes

```markdown
## 🧪 Testes

### Testes Adicionados

- [x] Teste unitário: `tests/client_test.go::TestRetryLogic`
- [x] Exemplo funcional: `examples/retry.go`

### Resultado dos Testes

```
✅ go test ./tests/client_test.go -v -run TestRetry
✅ go test ./... -cover (coverage: 84% -> 85%)
✅ go test ./... -race (sem race conditions)
✅ go run examples/retry.go (executa corretamente)
```
```

#### 3.6 Notas para Futuras IAs

```markdown
## ⚠️ Notas para Futuras IAs

### Pontos de Atenção

- Retry lógic está em request.go linhas 65-90
- Usa backoff exponencial: wait * 2^attempt
- Preserva request body entre tentativas (ver drainBody)
- Não faz retry em requests sem body (POST, PUT) por padrão

### Decisões de Design

- Escolhemos exponential backoff ao invés de linear para evitar thundering herd
- Códigos de retry são configuráveis porque diferentes APIs precisam diferentes tratamentos
- Body é drenado e preservado para permitir retry (ver internal/drainbody)
```

### Passo 4: Validar Changelog

```bash
# Checklist de validação
- [ ] Todas as seções obrigatórias preenchidas
- [ ] Markdown válido (sem sintaxe quebrada)
- [ ] Code blocks têm syntax highlighting correto
- [ ] Links para arquivos funcionam
- [ ] Sem informação sensível (senhas, tokens)
- [ ] Data e hora corretas
- [ ] ID da mudança bate com nome do arquivo
```

### Passo 5: Atualizar Índice

Edite `INDEX.md` e adicione entrada **NO TOPO** da lista:

```markdown
## 2025-12-12

### Novidades

- **15:30** - [🎯 Feature] Adicionado retry com backoff exponencial ([20251212_1530_add-retry-backoff.md](20251212_1530_add-retry-backoff.md))
  - Suporte para retry automático
  - Backoff exponencial configurável
  - Preserva body entre tentativas
```

Também atualize estatísticas:

```markdown
## 📋 Estatísticas

- **Total de Features**: 1  # Incrementar
- **Total de Bugfixes**: 0
- ...
```

### Passo 6: Commit (Se Usando Git)

```bash
git add docs/changelog/20251212_1530_add-retry-backoff.md
git add docs/changelog/INDEX.md
git add builder.go request.go tests/client_test.go examples/retry.go
git add docs/modules/client.md  # Se atualizou docs

git commit -m "feat: Add retry logic with exponential backoff

- Implemented retry mechanism in Request.Do()
- Added Builder.Retry() configuration method
- Added tests and example
- See docs/changelog/20251212_1530_add-retry-backoff.md

Tests:
- All unit tests pass
- Coverage: 84% -> 85%
- No race conditions"
```

---

## 🎨 Tipos de Mudanças

### 🎯 Feature (Feature)

Nova funcionalidade ou capacidade adicionada ao sistema.

**Exemplos**:
- Adicionar novo método HTTP
- Adicionar suporte para novo protocolo
- Adicionar novo tipo de middleware
- Adicionar nova configuração

**Template de nome**:
```
YYYYMMDD_HHmm_add-[feature-name].md
```

### 🐛 Bugfix (Bugfix)

Correção de comportamento incorreto.

**Exemplos**:
- Corrigir nil pointer panic
- Corrigir memory leak
- Corrigir race condition
- Corrigir comportamento incorreto

**Template de nome**:
```
YYYYMMDD_HHmm_fix-[bug-description].md
```

### 🔄 Refactor (Refactor)

Mudança que não altera comportamento externo, apenas estrutura interna.

**Exemplos**:
- Extrair função grande em funções menores
- Renomear variáveis para melhor clareza
- Reorganizar código
- Melhorar legibilidade

**Template de nome**:
```
YYYYMMDD_HHmm_refactor-[component].md
```

### ⚠️ Breaking Change (Breaking)

Mudança que quebra compatibilidade com versões anteriores.

**⚠️ ATENÇÃO**: Breaking changes EXIGEM seção de migração detalhada!

**Exemplos**:
- Mudar assinatura de função pública
- Remover função/método público
- Mudar comportamento de API existente
- Mudar formato de retorno

**Template de nome**:
```
YYYYMMDD_HHmm_breaking-[what-broke].md
```

### 📚 Documentation (Documentation)

Apenas mudanças em documentação, sem alteração de código.

**Exemplos**:
- Adicionar documentação de módulo
- Corrigir documentação incorreta
- Adicionar exemplos
- Melhorar comentários de código

**Template de nome**:
```
YYYYMMDD_HHmm_docs-[what-documented].md
```

### ⚡ Performance (Performance)

Melhoria significativa de performance.

**Exemplos**:
- Otimizar função lenta
- Reduzir alocações
- Melhorar uso de cache
- Otimizar algoritmo

**Template de nome**:
```
YYYYMMDD_HHmm_perf-[what-optimized].md
```

---

## 📊 Organização por Severidade

### 🔴 Crítica (Requer Atenção Imediata)

- Breaking changes
- Security fixes
- Bugs críticos que causam data loss ou crash

**Marcação no changelog**:
```markdown
**Impacto**: Alto 🔴
```

### 🟡 Média (Requer Atenção)

- Bugs não-críticos
- Features importantes
- Performance degradation

**Marcação no changelog**:
```markdown
**Impacto**: Médio 🟡
```

### 🟢 Baixa (Informativo)

- Refatorações
- Documentação
- Minor fixes
- Code cleanup

**Marcação no changelog**:
```markdown
**Impacto**: Baixo 🟢
```

---

## 🔍 Buscando em Changelogs

### Por Módulo

```bash
# Todas as mudanças do módulo client
grep -l "Módulo: client" docs/changelog/*.md

# Ou com mais detalhes
grep -H "Módulo: client" docs/changelog/*.md
```

### Por Tipo

```bash
# Todas as features
grep -l "Tipo: Feature" docs/changelog/*.md

# Todos os breaking changes
grep -l "Breaking Change.*Sim" docs/changelog/*.md
```

### Por Data

```bash
# Mudanças de dezembro 2025
ls docs/changelog/202512*.md

# Mudanças do dia 12/12/2025
ls docs/changelog/20251212*.md
```

### Por Arquivo Modificado

```bash
# Quem modificou client.go
grep -l "client.go" docs/changelog/*.md
```

---

## ✅ Checklist Final

Antes de considerar registro completo:

### Arquivo de Changelog
- [ ] Copiado de TEMPLATE.md
- [ ] Nomeado corretamente (YYYYMMDD_HHmm_description.md)
- [ ] Todas as seções obrigatórias preenchidas
- [ ] Markdown válido
- [ ] Links funcionam
- [ ] Code examples corretos

### Conteúdo
- [ ] Resumo claro e conciso
- [ ] Motivação bem explicada
- [ ] Comportamento antes/depois documentado
- [ ] Arquivos modificados listados
- [ ] Testes documentados
- [ ] Notas para futuras IAs preenchidas

### Integração
- [ ] INDEX.md atualizado
- [ ] Entrada adicionada no topo da lista
- [ ] Estatísticas atualizadas
- [ ] Se breaking change, adicionado na seção especial

### Validação
- [ ] Revisei todo o conteúdo
- [ ] Verifiquei ortografia
- [ ] Sem informação sensível
- [ ] Dados técnicos corretos

---

## 🚨 Erros Comuns

### ❌ Erro 1: Esquecer de Atualizar INDEX.md

```bash
# Sempre lembrar:
1. Criar arquivo de changelog
2. Atualizar INDEX.md  ← NÃO ESQUECER!
```

### ❌ Erro 2: Nome de Arquivo Incorreto

```bash
# ❌ ERRADO
20251212_add_retry.md           # Falta hora
add-retry-logic.md              # Falta data
2025-12-12-1530-retry.md        # Formato errado

# ✅ CORRETO
20251212_1530_add-retry-logic.md
```

### ❌ Erro 3: Seções Obrigatórias Vazias

```markdown
# ❌ ERRADO
## 🎯 Motivação
[TODO: preencher]

# ✅ CORRETO
## 🎯 Motivação
Adicionado retry porque APIs retornam erros temporários...
```

### ❌ Erro 4: Breaking Change Sem Migração

```markdown
# ❌ ERRADO para Breaking Change
**Breaking Change**: ⚠️ Sim
# ... mas sem seção de migração

# ✅ CORRETO
**Breaking Change**: ⚠️ Sim

## 🔀 Migração
[Documentação detalhada de como migrar]
```

---

## 💡 Dicas

1. **Escreva changelog enquanto faz mudança**, não depois
2. **Seja específico**: "Adicionado retry" < "Adicionado retry com backoff exponencial"
3. **Pense em quem vai ler**: Futuras IAs e desenvolvedores
4. **Documente decisões**: Por que foi feito assim e não de outra forma
5. **Inclua exemplos**: Code snippets são mais claros que texto
6. **Link para código**: Facilita encontrar implementação

---

## 📚 Recursos

- [Template](TEMPLATE.md) - Template completo
- [Índice](INDEX.md) - Todos os changelogs
- [Modification Workflow](../ai-guides/modification-workflow.md) - Processo de mudança
- [AI Maintenance Guide](../ai-guides/ai-maintenance-guide.md) - Guia geral

---

**LEMBRE-SE**: Changelogs são como migrations de banco de dados - documentam a evolução do sistema e permitem entender QUALQUER mudança histórica.
