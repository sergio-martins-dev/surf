# 💬 Biblioteca de Prompts - Surf HTTP Client

**Última atualização**: 2025-12-12  
**Status**: Ativo  
**Prioridade**: 🟢 Referência  
**Audience**: IAs e desenvolvedores trabalhando no projeto

---

## 🎯 Objetivo

Esta biblioteca contém **prompts prontos e testados** para tarefas comuns no projeto Surf. Use estes prompts para garantir que a IA entenda corretamente o contexto e restrições do projeto.

---

## 📚 Índice de Prompts

1. [Prompts de Leitura e Análise](#1-prompts-de-leitura-e-análise)
2. [Prompts de Modificação](#2-prompts-de-modificação)
3. [Prompts de Criação](#3-prompts-de-criação)
4. [Prompts de Testes](#4-prompts-de-testes)
5. [Prompts de Documentação](#5-prompts-de-documentação)
6. [Prompts de Debugging](#6-prompts-de-debugging)
7. [Prompts de Refatoração](#7-prompts-de-refatoração)

---

## 1. Prompts de Leitura e Análise

### 1.1 Análise Geral do Projeto

```
Contexto: Projeto Surf - Cliente HTTP avançado para Go com browser impersonation

Tarefa: Analise a arquitetura geral do projeto Surf

Requisitos:
1. Leia docs/README.md
2. Leia docs/architecture.md
3. Identifique módulos principais
4. Mapeie dependências entre módulos
5. Identifique arquivos críticos (consulte docs/ai-guides/critical-files.md)

Formato de saída:
- Diagrama de componentes (ASCII ou Mermaid)
- Lista de módulos com responsabilidades
- Mapa de dependências
- Pontos de atenção

Não modifique nenhum arquivo, apenas analise e relate.
```

### 1.2 Análise de Módulo Específico

```
Contexto: Projeto Surf - Cliente HTTP avançado para Go

Tarefa: Analise o módulo [NOME_MODULO] em profundidade

Requisitos obrigatórios:
1. Leia docs/modules/[modulo].md
2. Leia o arquivo fonte [modulo].go
3. Identifique testes em tests/[modulo]_test.go
4. Verifique criticidade em docs/ai-guides/critical-files.md

Análise deve incluir:
- Propósito do módulo
- APIs públicas exportadas
- Dependências (imports)
- Dependentes (quem usa este módulo)
- Casos de uso (veja examples/)
- Testes existentes
- Nível de criticidade
- Edge cases conhecidos

Formato de saída: Markdown estruturado com seções claras

Não modifique nenhum arquivo.
```

### 1.3 Entender Fluxo de Execução

```
Contexto: Projeto Surf - Cliente HTTP Go

Tarefa: Trace o fluxo de execução de uma requisição HTTP completa

Requisitos:
1. Inicie em surf.NewClient()
2. Siga através de Builder pattern
3. Trace execução de Request.Do()
4. Identifique todos os middlewares aplicados
5. Identifique transporte usado (HTTP/1, HTTP/2, HTTP/3)
6. Termine em Response retornada

Formato de saída:
- Diagrama de sequência (Mermaid)
- Passo-a-passo textual
- Pontos de decisão importantes
- Onde middlewares são aplicados

Consulte:
- docs/modules/client.md
- docs/modules/request.md
- docs/modules/middleware.md

Não modifique código.
```

---

## 2. Prompts de Modificação

### 2.1 Adicionar Novo Método HTTP

```
Contexto: Projeto Surf - Cliente HTTP Go

Tarefa: Adicione método [METHOD_NAME] ao Client

Processo OBRIGATÓRIO:
1. Leia docs/ai-guides/modification-workflow.md
2. Verifique docs/ai-guides/critical-files.md (client.go é Nível 2)
3. Analise métodos existentes (Get, Post, etc) em client.go
4. Siga o padrão exato dos métodos existentes

Implementação:
- Arquivo: client.go
- Seguir padrão de métodos existentes
- Usar http.Method[NAME] constante
- Retornar *Request
- Tratar encoding de data se necessário

Requisitos:
- [ ] Código compila
- [ ] Teste unitário criado em tests/client_test.go
- [ ] Exemplo criado em examples/[method].go
- [ ] Documentação atualizada em docs/modules/client.md
- [ ] Changelog entry criado

Não modifique outros arquivos sem necessidade.
```

### 2.2 Adicionar Middleware

```
Contexto: Projeto Surf - Sistema de middleware com prioridades

Tarefa: Adicione middleware de [FUNCIONALIDADE]

Tipo de middleware: [Request/Response/Client]

Processo OBRIGATÓRIO:
1. Leia docs/modules/middleware.md
2. Entenda sistema de prioridades
3. Decida prioridade apropriada:
   - 0-10: Critical (auth, validation)
   - 10-50: Normal (logging, metrics)
   - 50-100: Post-processing (cleanup)

Implementação:
- Local: middleware_[tipo].go
- Assinatura: func([tipo]) error
- Sempre retornar error (mesmo que nil)
- Evitar panics

Exemplo:
```go
func myMiddleware(req *Request) error {
    // Sua lógica
    return nil
}

// Uso:
client.Builder().
    With(myMiddleware, 20).
    Build()
```

Requisitos:
- [ ] Middleware implementado
- [ ] Teste criado
- [ ] Documentação atualizada
- [ ] Exemplo de uso criado

Consulte: examples/middleware.go
```

### 2.3 Atualizar Perfil de Navegador

```
Contexto: Surf - Browser impersonation

Tarefa: Atualize perfil [Chrome/Firefox] para versão [VERSION]

⚠️ ATENÇÃO: impersonate.go é arquivo Nível 2 (Cuidado extremo)

Processo OBRIGATÓRIO:
1. Leia docs/ai-guides/critical-files.md seção impersonate.go
2. Leia docs/modules/impersonate.md
3. Pesquise fingerprint real do navegador em:
   - https://browserleaks.com/ja3
   - https://tls.browserleaks.com/json

Dados necessários:
- [ ] User-Agent novo
- [ ] Sec-CH-UA novo
- [ ] JA3 TLS fingerprint
- [ ] HTTP/2 settings (SETTINGS frame)
- [ ] Ordem exata de headers

Implementação:
- Arquivo: impersonate.go
- NÃO modifique ordem de headers sem razão
- Mantenha consistência entre UA e Sec-CH-UA
- Teste com site de fingerprinting

Testes OBRIGATÓRIOS:
- [ ] Compila
- [ ] Teste unitário passa
- [ ] Testado em browserleaks.com
- [ ] Fingerprint não é detectado como bot

Documentação:
- [ ] Atualizar docs/modules/impersonate.md
- [ ] Criar changelog entry
```

---

## 3. Prompts de Criação

### 3.1 Criar Novo Exemplo

```
Contexto: Surf - Exemplos de uso

Tarefa: Crie exemplo demonstrando [FUNCIONALIDADE]

Requisitos:
1. Analise examples/ existentes para entender padrão
2. Nome do arquivo: examples/[nome-descritivo].go
3. Deve ser executável: `go run examples/[nome].go`

Estrutura obrigatória:
```go
package main

import (
    "fmt"
    "github.com/enetx/surf"
)

func main() {
    // Comentário explicando o que o exemplo faz
    
    client := surf.NewClient()
    // Seu código
    
    // Sempre tratar erros
    resp := client.Get("...").Do()
    if resp.IsErr() {
        fmt.Println("Error:", resp.Err())
        return
    }
    
    // Sempre fechar body
    defer resp.Unwrap().Body.Close()
    
    // Demonstrar uso
}
```

Requisitos:
- [ ] Compila e executa
- [ ] Comentado claramente
- [ ] Trata erros
- [ ] Fecha recursos
- [ ] Output demonstra funcionalidade

Não modifique exemplos existentes sem razão.
```

### 3.2 Criar Novo Módulo Utilitário

```
Contexto: Surf - Estrutura modular

Tarefa: Crie novo módulo utilitário [NOME]

Local: 
- internal/[nome]/ (se uso interno)
- pkg/[nome]/ (se pode ser exportado)

Processo:
1. Defina claramente propósito e escopo
2. Identifique dependências necessárias
3. Projete API pública
4. Implemente com testes

Estrutura:
```
[local]/[nome]/
├── [nome].go          # Implementação principal
├── [nome]_test.go     # Testes
└── README.md          # Documentação do pacote
```

Padrões Go:
- Package comment completo
- Exportar apenas o necessário (CamelCase)
- Privado com camelCase
- Interfaces pequenas e focadas
- Error handling explícito

Requisitos:
- [ ] Documentação do package
- [ ] Testes com coverage >80%
- [ ] README.md explicando uso
- [ ] Integrado no projeto principal
- [ ] Changelog entry

Consulte: internal/drainbody/ como exemplo
```

---

## 4. Prompts de Testes

### 4.1 Criar Teste Unitário

```
Contexto: Surf - Testes com Go testing

Tarefa: Crie teste unitário para [FUNÇÃO/MÉTODO]

Arquivo: tests/[module]_test.go

Estrutura obrigatória:
```go
package surf

import (
    "testing"
)

func Test[Nome](t *testing.T) {
    // Arrange - Setup
    client := NewClient()
    
    // Act - Execute
    result := client.Method()
    
    // Assert - Verify
    if result != expected {
        t.Errorf("Expected %v, got %v", expected, result)
    }
}
```

Casos de teste obrigatórios:
- [ ] Happy path (caso normal)
- [ ] Input inválido
- [ ] Nil values
- [ ] Edge cases
- [ ] Error handling

Usar table-driven tests se múltiplos casos:
```go
func TestMultipleCases(t *testing.T) {
    tests := []struct{
        name string
        input string
        want string
    }{
        {"case1", "input1", "output1"},
        {"case2", "input2", "output2"},
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got := Function(tt.input)
            if got != tt.want {
                t.Errorf("got %v, want %v", got, tt.want)
            }
        })
    }
}
```

Executar:
```bash
go test ./tests/[file]_test.go -v
go test ./tests/[file]_test.go -cover
```

Critério de aprovação:
- [ ] Todos os testes passam
- [ ] Coverage >= 80%
- [ ] Sem race conditions (-race)
```

### 4.2 Adicionar Teste de Integração

```
Contexto: Surf - Testes de integração

Tarefa: Crie teste de integração para [FUNCIONALIDADE]

Tipo: End-to-end test com servidor real ou mock

Arquivo: tests/integration/[nome]_test.go

Estrutura:
```go
func TestIntegration[Nome](t *testing.T) {
    // Setup mock server se necessário
    server := httptest.NewServer(...)
    defer server.Close()
    
    // Create client
    client := surf.NewClient()
    
    // Execute full flow
    resp := client.Get(server.URL).Do()
    
    // Verify complete behavior
    if resp.IsErr() {
        t.Fatal(resp.Err())
    }
    defer resp.Unwrap().Body.Close()
    
    // Assert end-to-end behavior
}
```

Verificar:
- [ ] Request completo
- [ ] Headers corretos
- [ ] Body processado
- [ ] Middlewares aplicados
- [ ] Response correta

Executar:
```bash
go test ./tests/integration/... -v
```
```

---

## 5. Prompts de Documentação

### 5.1 Documentar Módulo

```
Contexto: Surf - Documentação para manutenção por IA

Tarefa: Documente módulo [NOME]

Arquivo de saída: docs/modules/[nome].md

Template: Copie de docs/modules/TEMPLATE.md (se existir)

Seções OBRIGATÓRIAS:
1. **O que é**: Propósito do módulo
2. **Quando usar**: Casos de uso
3. **Estrutura**: Organização do código
4. **API Pública**: Funções/métodos exportados
5. **Exemplos**: Code snippets práticos
6. **Testes**: Como testar
7. **Notas para IA**: Gotchas e cuidados

Requisitos:
- Markdown válido
- Code blocks com syntax highlighting
- Links para arquivos fonte
- Links para testes relacionados
- Links para exemplos

Formato de links:
- Arquivo: [client.go](../../client.go)
- Linha específica: [client.go#L45](../../client.go#L45)
- Range: [client.go#L45-L60](../../client.go#L45-L60)

Incluir comparações com Node.js quando relevante.
```

### 5.2 Atualizar Documentação Existente

```
Contexto: Surf - Manter docs sincronizados com código

Tarefa: Atualize documentação após modificação em [ARQUIVO]

Processo:
1. Identifique docs afetados:
   - docs/modules/[modulo].md
   - docs/api/[api].md
   - README.md (se feature importante)

2. Para cada doc, atualizar:
   - Data de última atualização
   - Seções afetadas pela mudança
   - Exemplos de código
   - Notas sobre migração (se breaking)

3. Adicionar seção "Mudanças" se significativo:
```markdown
### Mudanças Recentes

**2025-12-12**: Adicionado suporte para [feature]
- Antes: [comportamento antigo]
- Depois: [comportamento novo]
- Migração: [se necessário]
```

Requisitos:
- [ ] Todos os links funcionam
- [ ] Code examples compilam
- [ ] Sem informação desatualizada
- [ ] Data de atualização corrigida
```

---

## 6. Prompts de Debugging

### 6.1 Investigar Bug

```
Contexto: Surf - Debugging de issue

Tarefa: Investigue e corrija bug: [DESCRIÇÃO]

Processo sistemático:
1. **Reproduzir**:
   - Criar teste mínimo que falha
   - Identificar exatamente quando falha
   - Documentar steps to reproduce

2. **Analisar**:
   - Adicionar logs/prints estratégicos
   - Usar debugger se necessário
   - Identificar ponto exato de falha

3. **Diagnosticar**:
   - O que está acontecendo?
   - O que deveria acontecer?
   - Por que a diferença?

4. **Corrigir**:
   - Implementar fix mínimo
   - Adicionar teste para prevenir regressão
   - Verificar não introduziu novos bugs

5. **Validar**:
   - Teste original passa
   - Todos os outros testes passam
   - Não há efeitos colaterais

Documentar:
- Root cause
- Fix aplicado
- Teste adicionado
- Changelog entry

Arquivo de changelog: docs/changelog/YYYYMMDD_HHmm_fix-[bug].md
```

### 6.2 Analisar Performance

```
Contexto: Surf - Análise de performance

Tarefa: Analise performance de [COMPONENTE/OPERAÇÃO]

Processo:
1. **Baseline**:
```bash
go test -bench=. -benchmem ./tests/... > bench_before.txt
```

2. **Profile**:
```bash
# CPU profile
go test -cpuprofile=cpu.prof -bench=.

# Memory profile
go test -memprofile=mem.prof -bench=.

# Analyze
go tool pprof cpu.prof
```

3. **Identificar gargalos**:
   - Funções lentas (top10)
   - Alocações excessivas
   - GC pressure

4. **Otimizar**:
   - Fazer mudança específica
   - Re-benchmarkar
   - Comparar com baseline

5. **Validar**:
```bash
benchcmp bench_before.txt bench_after.txt
```

Critério de sucesso:
- Melhoria mensurável (>10%)
- Sem aumentar alocações
- Todos os testes passam
- Código ainda legível

Documentar otimização em changelog.
```

---

## 7. Prompts de Refatoração

### 7.1 Refatorar Função Grande

```
Contexto: Surf - Code quality

Tarefa: Refatore função [NOME] que está muito grande/complexa

Princípios:
1. **Preservar comportamento**: Zero mudanças funcionais
2. **Melhorar legibilidade**: Extrair funções com nomes claros
3. **Manter testabilidade**: Funções pequenas e testáveis
4. **Não otimizar prematuramente**: Foco em clareza

Processo:
1. **Entender completamente**: Leia e documente comportamento atual

2. **Criar testes**: Se não existem, criar antes de refatorar

3. **Extrair funções**:
   - Identificar blocos lógicos
   - Extrair para funções privadas
   - Nomes descritivos

4. **Simplificar**:
   - Remover duplicação
   - Early returns
   - Guard clauses

5. **Validar**:
   - Todos os testes passam
   - Coverage mantido
   - Comportamento idêntico

Exemplo:
```go
// Antes - função de 100 linhas
func Process(data) {
    // Validação (20 linhas)
    // Processamento (40 linhas)
    // Formatação (30 linhas)
    // Cleanup (10 linhas)
}

// Depois - função clara
func Process(data) error {
    if err := validate(data); err != nil {
        return err
    }
    
    processed, err := processData(data)
    if err != nil {
        return err
    }
    
    formatted := formatResult(processed)
    return cleanup(formatted)
}
```

Não fazer refatoração massiva - incremental é melhor.
```

---

## 🎯 Prompts Especiais

### Prompt de Contexto Completo

```
Contexto: Projeto Surf - Cliente HTTP avançado para Go

Você vai trabalhar no projeto Surf. Este é um cliente HTTP especializado em:
- Web scraping profissional
- Browser impersonation (Chrome, Firefox)
- TLS fingerprinting (JA3/JA4)
- HTTP/3 com QUIC fingerprinting
- Evasão de detecção de bots

ANTES DE FAZER QUALQUER COISA, você DEVE:
1. Ler docs/ai-guides/ai-maintenance-guide.md (OBRIGATÓRIO)
2. Consultar docs/ai-guides/critical-files.md para verificar criticidade
3. Seguir docs/ai-guides/modification-workflow.md para qualquer mudança

O projeto usa:
- Go 1.24+
- Biblioteca funcional: github.com/enetx/g
- Tipagem forte e estática
- Pattern Builder para configuração
- Sistema de middleware com prioridades

Padrões críticos:
- Sempre tratar erros explicitamente
- Usar defer para cleanup
- Preferir g.Result[T] para retornos que podem falhar
- Testes são obrigatórios
- Documentação deve ser atualizada junto com código

Comparação com Node.js:
- Go usa goroutines (não async/await)
- Erros são valores retornados (não exceptions)
- Tipos fortes (não duck typing)
- Compilado (não interpretado)

Agora estou pronto para receber sua tarefa.
```

### Prompt de Emergência (Reverter)

```
EMERGÊNCIA: Algo deu errado com minha modificação

Situação: [DESCREVA O PROBLEMA]

Ações IMEDIATAS:
1. NÃO fazer mais modificações
2. Verificar status:
```bash
git status
git diff
```

3. Se não commitou, reverter:
```bash
git checkout -- [arquivos]
```

4. Se commitou, reverter commit:
```bash
git log --oneline -n 5
git revert [hash]
```

5. Documentar incidente:
   - O que foi feito
   - O que deu errado
   - Como foi revertido
   - Lições aprendidas

6. Criar docs/changelog/YYYYMMDD_HHmm_emergency-revert.md

Por favor, me guie no processo de recuperação segura.
```

---

## 📚 Recursos

- [AI Maintenance Guide](ai-maintenance-guide.md)
- [Critical Files](critical-files.md)
- [Modification Workflow](modification-workflow.md)
- [NodeJS Comparisons](nodejs-comparisons.md)

---

**Dica**: Copie o prompt relevante, preencha os [PLACEHOLDERS] e use como está. Estes prompts foram testados e seguem as melhores práticas do projeto.
