# Development: Code Review

**Última atualização**: 2025-12-12  
**Objetivo**: Processo e padrões de code review

---

## 🎯 Objetivo

Code review garante:
- **Qualidade**: Código mantém padrões
- **Conhecimento**: Time entende mudanças
- **Bugs**: Detectar problemas antes de production
- **Aprendizado**: Compartilhar conhecimento

---

## 👥 Papéis

### Autor (PR Creator)

**Responsabilidades**:
- Criar PR claro e completo
- Responder perguntas
- Fazer mudanças solicitadas
- Manter PR atualizado com main

### Reviewer

**Responsabilidades**:
- Revisar código cuidadosamente
- Dar feedback construtivo
- Aprovar ou solicitar mudanças
- Responder em tempo hábil (24-48h)

---

## 📝 Criando Pull Request

### Template de PR

```markdown
## Descrição
Breve descrição do que foi feito

## Tipo de Mudança
- [ ] Bug fix
- [ ] Nova feature
- [ ] Breaking change
- [ ] Documentação

## Motivação
Por que essa mudança é necessária?

## Mudanças
- Mudança 1
- Mudança 2
- Mudança 3

## Testes
Descrever testes adicionados/modificados

## Checklist
- [ ] Código formatado (go fmt)
- [ ] Testes passam (go test ./...)
- [ ] Race detector passa (go test ./... -race)
- [ ] Documentação atualizada
- [ ] Changelog atualizado

## Screenshots (se aplicável)
...

## Issues Relacionadas
Closes #123
```

### Boas Práticas

✅ **Fazer**:
- **PR pequeno** - Até ~400 linhas (mais fácil revisar)
- **Um objetivo** - Uma feature/fix por PR
- **Título claro** - `feat: adicionar HTTP/3 support`
- **Descrição completa** - Contexto, motivação, mudanças
- **Self-review** - Revisar seu próprio PR primeiro
- **Testes incluídos** - Sempre

❌ **Evitar**:
- PRs gigantes (> 1000 linhas)
- Múltiplas features não relacionadas
- Commits de "fix typo" após PR
- PRs sem testes
- Descrição vaga

---

## 🔍 Revisando Pull Request

### Processo

1. **Entender contexto** - Ler descrição e issues relacionadas
2. **Revisar código** - Linha por linha
3. **Rodar localmente** - Testar mudanças
4. **Verificar testes** - Garantir cobertura
5. **Dar feedback** - Comentários construtivos
6. **Aprovar ou solicitar mudanças**

### O Que Verificar

#### ✅ Funcionalidade

- [ ] Código faz o que deveria?
- [ ] Resolve o problema/issue?
- [ ] Há edge cases não cobertos?
- [ ] Lógica está correta?

#### ✅ Testes

- [ ] Testes existem?
- [ ] Testes cobrem casos importantes?
- [ ] Testes passam?
- [ ] Race detector passa?
- [ ] Cobertura adequada (> 80%)?

#### ✅ Qualidade do Código

- [ ] Código é legível?
- [ ] Nomes descritivos?
- [ ] Comentários úteis (não óbvios)?
- [ ] Sem código duplicado?
- [ ] Segue padrões do projeto?
- [ ] Sem código morto?

#### ✅ Performance

- [ ] Sem loops desnecessários?
- [ ] Sem alocações excessivas?
- [ ] Algoritmo eficiente?
- [ ] Usa recursos apropriadamente?

#### ✅ Segurança

- [ ] Sem vulnerabilidades óbvias?
- [ ] Input validado?
- [ ] Sem SQL injection (se aplicável)?
- [ ] Sem hardcoded secrets?

#### ✅ Documentação

- [ ] Funções públicas documentadas?
- [ ] README atualizado (se necessário)?
- [ ] Docs atualizadas?
- [ ] Changelog atualizado?

#### ✅ Breaking Changes

- [ ] API pública mantida?
- [ ] Se breaking, está marcado?
- [ ] Migration guide incluído?

---

## 💬 Tipos de Comentários

### 1. Must Fix (Crítico)

Problemas que **devem** ser corrigidos antes de merge:

```
❌ MUST FIX: Isso causa memory leak.

A variável `data` nunca é liberada após o loop.
Sugestão: usar defer ou liberar dentro do loop.
```

### 2. Should Fix (Importante)

Problemas que **deveriam** ser corrigidos:

```
⚠️ SHOULD FIX: Esse nome não é descritivo.

`process()` é vago. Considerar renomear para
`processHTTPResponse()` para clareza.
```

### 3. Suggestion (Melhoria)

Sugestões opcionais:

```
💡 SUGGESTION: Poderia usar table-driven test aqui.

Isso tornaria o teste mais legível e fácil de adicionar
novos casos. Não bloqueante.
```

### 4. Question (Dúvida)

Perguntas para entender melhor:

```
❓ QUESTION: Por que usar buffered channel aqui?

Está esperando comportamento específico ou é otimização?
```

### 5. Nitpick (Detalhe Menor)

Detalhes pequenos, não bloqueantes:

```
🔧 NITPICK: Espaço em branco extra na linha 42.

Não bloqueante, mas bom manter consistência.
```

### 6. Praise (Elogio)

Reconhecer bom código:

```
✅ NICE: Excelente uso de table-driven test!

Muito claro e fácil de adicionar casos.
```

---

## 🗣️ Comunicação

### ✅ Bom Feedback

```
❌ MUST FIX: Memory leak na linha 45

A variável `data` é alocada mas nunca liberada.
Quando o loop processa 1000 items, acumula ~100MB.

Sugestão:
```go
defer data.Close()
```
Ou liberar dentro do loop se não precisar depois.
```

**Por que é bom**:
- Identifica problema específico
- Explica impacto
- Sugere solução
- Mostra código

### ❌ Feedback Ruim

```
Isso está errado. Reescrever.
```

**Por que é ruim**:
- Não específico
- Não explica problema
- Não sugere solução
- Tom não construtivo

### Dicas

✅ **Fazer**:
- Ser específico
- Explicar o "porquê"
- Sugerir soluções
- Ser construtivo e respeitoso
- Usar exemplos de código
- Elogiar bom código

❌ **Evitar**:
- Críticas vagas
- Tom negativo/agressivo
- "Você deveria saber isso"
- Nitpicking excessivo sem motivo
- Feedback sem contexto

---

## ⏱️ Timeline

### Resposta Esperada

| Papel | Ação | Tempo |
|-------|------|-------|
| Reviewer | Primeira review | 24-48h |
| Autor | Responder/corrigir | 24-48h |
| Reviewer | Re-review | 24h |
| Mantenedor | Merge | Após aprovação |

### Prioridades

| Tipo | Prioridade | Tempo |
|------|------------|-------|
| Hotfix | 🔴 Alta | < 4h |
| Bug fix | 🟡 Média | < 24h |
| Feature | 🟢 Normal | 24-48h |
| Docs | 🔵 Baixa | 48h |

---

## ✅ Aprovando

### Quando Aprovar

```
✅ LGTM (Looks Good To Me)

Código está limpo, testes passam, documentação ok.
Aprovado!
```

Aprovar quando:
- Código está correto
- Testes adequados
- Documentação ok
- Segue padrões
- Sem problemas críticos

### Approve com Comentários

```
✅ APPROVED com sugestões não-bloqueantes

Código está bom! Algumas sugestões opcionais:
- Considerar extrair essa função
- Adicionar comentário explicando algoritmo

Não bloqueantes, pode mergear.
```

---

## 🔄 Solicitando Mudanças

### Template

```
🔄 REQUEST CHANGES

Problemas que precisam ser corrigidos:

1. ❌ MUST FIX: Memory leak na linha 45
   [explicação e sugestão]

2. ⚠️ SHOULD FIX: Nome de variável não descritivo
   [explicação e sugestão]

3. 💡 SUGGESTION: Poderia usar table-driven test
   [explicação]

Por favor, corrigir itens 1 e 2. Item 3 é opcional.
```

### Quando Solicitar Mudanças

- Bugs críticos
- Falta de testes
- Problemas de segurança
- Breaking changes não documentados
- Código difícil de manter

---

## 🎯 Checklist do Reviewer

### Antes de Revisar

- [ ] Entender contexto da mudança
- [ ] Ler issues relacionadas
- [ ] Reservar tempo adequado (15-30min)

### Durante Review

- [ ] Código funciona corretamente
- [ ] Testes existem e passam
- [ ] Race detector passa
- [ ] Cobertura adequada
- [ ] Código legível e mantível
- [ ] Documentação atualizada
- [ ] Performance ok
- [ ] Segurança ok
- [ ] Sem breaking changes (ou documentado)

### Após Review

- [ ] Feedback claro e construtivo
- [ ] Sugestões quando possível
- [ ] Aprovado ou mudanças solicitadas
- [ ] Autor notificado

---

## 🚀 Dicas para Autores

### Facilitando Review

1. **PR pequeno** - Mais fácil revisar
2. **Descrição clara** - Contexto completo
3. **Self-review primeiro** - Pegar erros óbvios
4. **Comentários no código** - Explicar decisões
5. **Testes incluídos** - Facilita entendimento
6. **Screenshots/GIFs** - Se mudança visual

### Respondendo Feedback

```
✅ Fixed

Corrigi o memory leak usando defer como sugerido.
Ver commit abc123.
```

```
💬 Explicação

Usei buffered channel aqui porque esperamos burst
de 100 requests. Isso evita blocking no sender.
```

```
❌ Won't Fix

Entendo a sugestão, mas prefiro manter assim porque:
- Mais simples para esse caso
- Performance não é crítica aqui
- Consistente com resto do codebase

Aberto a discussão se discordar.
```

---

## 🔗 Ver Também

- [Contributing](contributing.md) - Guia de contribuição
- [Git Workflow](git-workflow.md) - Fluxo com Git
- [Troubleshooting](troubleshooting.md) - Problemas comuns
