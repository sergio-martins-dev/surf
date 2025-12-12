# 📝 Template de Changelog

**IMPORTANTE**: Copie este template para criar uma nova entrada de changelog.

---

# Changelog Entry

**Data**: YYYY-MM-DD HH:MM  
**Tipo**: [Feature/Bugfix/Refactor/Breaking/Documentation/Performance]  
**Módulo**: [Nome do módulo afetado]  
**Autor**: [IA Model ou Nome]  
**ID da Mudança**: YYYYMMDD_HHmm_[short-description]

---

## 📋 Resumo Executivo

[Descrição em 2-3 frases do que foi feito e por quê]

**Impacto**: [Alto/Médio/Baixo]  
**Breaking Change**: [❌ Não / ⚠️ Sim]  
**Requer Ação do Usuário**: [❌ Não / ⚠️ Sim]

---

## 🎯 Motivação

### Por Que Esta Mudança Foi Necessária?

[Explique o problema ou necessidade que motivou esta mudança]

### Qual Era o Comportamento Anterior?

```go
// Código ou comportamento antigo
// Se aplicável
```

### Qual é o Comportamento Novo?

```go
// Código ou comportamento novo
// Se aplicável
```

---

## 🔧 Detalhes Técnicos

### Arquivos Modificados

```
✏️  Modificados:
- [caminho/arquivo1.go] - [descrição breve]
- [caminho/arquivo2.go] - [descrição breve]

➕ Adicionados:
- [caminho/novo_arquivo.go] - [descrição breve]

➖ Removidos:
- [caminho/arquivo_removido.go] - [razão]
```

### Mudanças na API Pública

**API Modificada**: [Sim/Não]

Se sim, listar:
```go
// APIs adicionadas
func NovaFuncao() {}

// APIs modificadas (breaking)
func FuncaoModificada(novoParam string) {} // Antes não tinha param

// APIs depreciadas
func FuncaoAntigaDeprecated() {} // Use NovaFuncao() ao invés

// APIs removidas
// func FuncaoRemovida() {} // Use XYZ ao invés
```

### Dependências

**Novas Dependências**: [Sim/Não]

Se sim:
```go
// go.mod
require (
    github.com/new/dependency v1.0.0
)
```

**Razão**: [Por que a dependência foi necessária]

---

## 🧪 Testes

### Testes Adicionados

- [ ] Teste unitário: `tests/[nome]_test.go`
- [ ] Teste de integração: `tests/integration/[nome]_test.go`
- [ ] Exemplo funcional: `examples/[nome].go`

### Cobertura de Testes

```bash
# Antes da mudança
Coverage: XX.X%

# Depois da mudança
Coverage: YY.Y%

# Variação: +/-Z.Z%
```

### Comandos de Teste

```bash
# Rodar testes relacionados
go test ./tests/[module]_test.go -v

# Verificar coverage
go test ./... -cover

# Verificar race conditions
go test ./... -race
```

### Resultado dos Testes

```
✅ Todos os testes unitários passam
✅ Todos os testes de integração passam
✅ Sem race conditions detectadas
✅ Coverage mantido/melhorado
✅ Exemplos compilam e executam
```

---

## 📊 Performance

**Impacto em Performance**: [Melhorou/Manteve/Degradou/N/A]

Se aplicável:

### Benchmarks

```bash
# Antes
BenchmarkFunction-8   1000000   1234 ns/op   560 B/op   10 allocs/op

# Depois
BenchmarkFunction-8   1500000    890 ns/op   448 B/op    8 allocs/op

# Melhoria: 28% mais rápido, 20% menos alocações
```

---

## 🔀 Migração

**Requer Migração**: [Sim/Não]

Se sim:

### Para Usuários da Biblioteca

**Antes** (código antigo):
```go
// Código que vai parar de funcionar
client := surf.NewClient()
client.OldMethod()
```

**Depois** (código novo):
```go
// Novo código equivalente
client := surf.NewClient()
client.NewMethod()
```

### Breaking Changes Detalhados

1. **[Nome da mudança]**
   - **O que mudou**: [...]
   - **Como migrar**: [...]
   - **Exemplo**: [...]

### Script de Migração (se aplicável)

```bash
# Pode fornecer script de find/replace se mudança for mecânica
find . -name "*.go" -exec sed -i 's/OldFunc/NewFunc/g' {} \;
```

---

## ⚠️ Notas para Futuras IAs

### Pontos de Atenção

[Liste qualquer coisa que IAs futuras devem saber sobre esta mudança]

Exemplos:
- Esta mudança afeta X, então cuidado ao modificar Y
- Se modificar Z, lembre-se de atualizar esta parte também
- Performance é crítica nesta função, não adicionar overhead
- Thread-safety é garantida por mutex em linha X

### Gotchas Conhecidos

[Liste comportamentos não-óbvios ou edge cases]

Exemplos:
- Função X retorna nil quando Y é vazio (não é erro)
- Z precisa ser inicializado antes de chamar W
- Ordem de execução é importante em A, B, C

### Decisões de Design

[Explique por que foi feito desta forma e não de outra]

Exemplos:
- Escolhemos abordagem X ao invés de Y porque [razão]
- Não usamos biblioteca Z porque [razão]
- Interface foi desenhada assim para [razão]

---

## 🔗 Referências

### Issues Relacionados

- Issue #123 - [Título do issue]
- Feature Request #456 - [Título]

### Pull Requests (se aplicável)

- PR #789 - [Título]

### Documentação Relacionada

- [docs/modules/[nome].md](../modules/[nome].md)
- [docs/api/[nome].md](../api/[nome].md)

### Referências Externas

- [Link para documentação externa relevante]
- [Link para artigo técnico]
- [Link para especificação]

---

## ✅ Checklist de Validação

Antes de considerar esta mudança completa:

### Código
- [ ] Compila sem erros
- [ ] Sem warnings do compilador
- [ ] Sem warnings do linter
- [ ] Formatado com `go fmt`
- [ ] Comentários inline atualizados

### Testes
- [ ] Testes unitários criados/atualizados
- [ ] Todos os testes passam
- [ ] Coverage >= 80%
- [ ] Testado com `-race` flag
- [ ] Exemplos funcionam

### Documentação
- [ ] Documentação do módulo atualizada
- [ ] API docs atualizado (se aplicável)
- [ ] Comentários de código atualizados
- [ ] README.md atualizado (se feature importante)

### Registro
- [ ] Este changelog entry criado
- [ ] Índice de changelog atualizado (INDEX.md)
- [ ] Git commit feito (se aplicável)

### Revisão
- [ ] Revisei o diff completo
- [ ] Verifiquei edge cases
- [ ] Considerei impacto em usuários
- [ ] Pensei em casos de falha

---

## 🔍 Diff Resumido

[Se mudança for pequena, pode incluir diff aqui]

```diff
// Opcional: mostrar principais mudanças
+ linha adicionada
- linha removida
  linha inalterada
```

---

## 📅 Timeline

**Iniciado em**: YYYY-MM-DD HH:MM  
**Concluído em**: YYYY-MM-DD HH:MM  
**Duração**: [X horas/minutos]

---

## 🎓 Aprendizados

[Opcional: O que aprendemos com esta mudança?]

- Aprendizado 1
- Aprendizado 2
- Gotcha descoberto
- Técnica que funcionou bem

---

**Fim do Changelog Entry**

---

## 📝 Instruções de Uso

1. Copie este template
2. Renomeie para: `YYYYMMDD_HHmm_[short-description].md`
3. Preencha todas as seções relevantes
4. Remova seções que não se aplicam (mas não remova seções obrigatórias)
5. Salve em `docs/changelog/`
6. Atualize `docs/changelog/INDEX.md`

### Seções Obrigatórias

- Resumo Executivo
- Motivação
- Detalhes Técnicos > Arquivos Modificados
- Testes
- Notas para Futuras IAs
- Checklist de Validação

### Seções Opcionais (mas recomendadas)

- Performance
- Migração (obrigatória se breaking change)
- Diff Resumido
- Aprendizados
