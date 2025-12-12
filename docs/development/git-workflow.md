# Development: Git Workflow

**Última atualização**: 2025-12-12  
**Objetivo**: Fluxo de trabalho com Git para o projeto

---

## 🌳 Estratégia de Branches

### Main Branch

**Branch**: `main`  
**Proteção**: ✅ Protegida  
**Status**: Sempre estável

```
main ────●────●────●────●──→ (production-ready)
```

**Regras**:
- Sempre estável e testada
- Apenas merge via Pull Request
- Requer code review
- CI deve passar

### Feature Branches

**Padrão**: `feature/<nome>`

```
main ────●────────────●──→
          \          /
           feature/x ──→
```

**Exemplo**:
```bash
git checkout -b feature/http3-support
# Fazer mudanças
git push origin feature/http3-support
# Criar PR para main
```

### Bug Fix Branches

**Padrão**: `fix/<nome>`

```
main ────●─────────●──→
          \       /
           fix/retry-bug ──→
```

**Exemplo**:
```bash
git checkout -b fix/retry-infinite-loop
# Corrigir bug
git push origin fix/retry-infinite-loop
# Criar PR para main
```

### Outros Tipos

| Tipo | Padrão | Uso |
|------|--------|-----|
| Documentação | `docs/<nome>` | Mudanças em docs |
| Refatoração | `refactor/<nome>` | Refatoração sem mudar comportamento |
| Testes | `test/<nome>` | Adicionar/melhorar testes |
| Chore | `chore/<nome>` | Manutenção/CI/build |

---

## 🔄 Workflow Completo

### 1. Preparar

```bash
# Atualizar main
git checkout main
git pull origin main

# Criar branch
git checkout -b feature/minha-feature
```

### 2. Desenvolver

```bash
# Fazer mudanças
# ... editar arquivos ...

# Ver status
git status

# Ver diff
git diff
```

### 3. Commit

```bash
# Stage mudanças
git add arquivo1.go arquivo2.go

# Ou stage tudo
git add .

# Commit (seguir convenções)
git commit -m "feat: adicionar suporte a HTTP/3"

# Commit com mais detalhes
git commit -m "feat: adicionar suporte a HTTP/3

- Implementar cliente QUIC
- Adicionar fingerprinting HTTP/3
- Atualizar documentação

Closes #123"
```

### 4. Push

```bash
# Push pela primeira vez
git push -u origin feature/minha-feature

# Push subsequentes
git push
```

### 5. Pull Request

1. Abrir PR no GitHub
2. Preencher template
3. Adicionar labels (feature, bug, docs, etc)
4. Solicitar reviewers
5. Aguardar CI

### 6. Code Review

```bash
# Se precisar fazer mudanças
# ... editar arquivos ...

git add .
git commit -m "fix: corrigir feedback do review"
git push

# PR é atualizado automaticamente
```

### 7. Merge

Após aprovação, mantenedor fará merge para `main`.

---

## 📦 Commits

### Convenção: Conventional Commits

```
<tipo>[escopo opcional]: <descrição>

[corpo opcional]

[footer opcional]
```

### Tipos

| Tipo | Descrição | Exemplo |
|------|-----------|---------|
| `feat` | Nova feature | `feat: adicionar HTTP/3` |
| `fix` | Bug fix | `fix: corrigir retry infinito` |
| `docs` | Documentação | `docs: atualizar README` |
| `style` | Formatação | `style: formatar código` |
| `refactor` | Refatoração | `refactor: simplificar builder` |
| `test` | Testes | `test: adicionar testes de middleware` |
| `chore` | Manutenção | `chore: atualizar dependências` |
| `perf` | Performance | `perf: otimizar headers lookup` |

### Exemplos

**Simples**:
```bash
git commit -m "feat: adicionar suporte a HTTP/3"
git commit -m "fix: corrigir memory leak em middleware"
git commit -m "docs: atualizar guia de instalação"
```

**Com escopo**:
```bash
git commit -m "feat(client): adicionar método Patch"
git commit -m "fix(retry): corrigir contagem de tentativas"
git commit -m "test(middleware): adicionar teste de prioridade"
```

**Com corpo**:
```bash
git commit -m "feat: adicionar suporte a HTTP/3

Implementa cliente QUIC usando uquic.
Adiciona fingerprinting HTTP/3.
Atualiza documentação com exemplos.

Closes #123"
```

**Breaking changes**:
```bash
git commit -m "feat!: modificar assinatura de Builder.Retry

BREAKING CHANGE: Builder.Retry agora aceita time.Duration
ao invés de segundos (int).

Antes:
  Builder().Retry(3, []int{500}, 5)

Depois:
  Builder().Retry(3, []int{500}, 5*time.Second)"
```

### Dicas

✅ **Fazer**:
- Usar presente ("adicionar" não "adicionado")
- Primeira letra minúscula após tipo
- Ser específico mas conciso
- Mencionar issues: `Closes #123`, `Fixes #456`

❌ **Evitar**:
- Commits vagos: "fix", "update"
- Múltiplas mudanças não relacionadas
- Commits gigantes (quebrar em menores)

---

## 🔀 Merge Strategies

### Squash and Merge (Padrão)

Combina todos os commits da branch em um único commit:

```
feature ──●──●──●
                 \
main ────────────●──→  (1 commit)
```

**Quando usar**: Features, bug fixes (padrão)

**Vantagem**: Histórico limpo no main

### Rebase and Merge

Reaplica commits da branch sobre main:

```
feature ──●──●──●
                 \
main ────────────●──●──●──→  (mantém commits)
```

**Quando usar**: Contribuições grandes com histórico bem organizado

### Merge Commit

Cria commit de merge:

```
feature ──●──●──●
           \     \
main ───────●────●──→  (merge commit)
```

**Quando usar**: Raramente (histórico mais complexo)

---

## 🔧 Comandos Úteis

### Status e Info

```bash
# Ver status
git status

# Ver histórico
git log --oneline --graph --all

# Ver branches
git branch -a

# Ver remote
git remote -v
```

### Atualizar Branch

```bash
# Atualizar sua branch com main
git checkout feature/minha-feature
git fetch origin
git rebase origin/main

# Ou merge (menos limpo)
git merge origin/main

# Resolver conflitos se houver
# ... editar arquivos ...
git add .
git rebase --continue
```

### Desfazer Mudanças

```bash
# Desfazer mudanças não staged
git checkout -- arquivo.go

# Desfazer mudanças staged
git reset HEAD arquivo.go

# Desfazer último commit (mantém mudanças)
git reset --soft HEAD~1

# Desfazer último commit (descarta mudanças)
git reset --hard HEAD~1
```

### Corrigir Commits

```bash
# Adicionar ao último commit
git add arquivo.go
git commit --amend --no-edit

# Corrigir mensagem do último commit
git commit --amend -m "nova mensagem"
```

### Stash (Guardar Temporário)

```bash
# Guardar mudanças
git stash

# Listar stashes
git stash list

# Aplicar último stash
git stash apply

# Aplicar e remover último stash
git stash pop

# Remover stash
git stash drop
```

### Branches

```bash
# Criar e trocar
git checkout -b feature/nova

# Trocar
git checkout main

# Deletar local
git branch -d feature/velha

# Deletar remote
git push origin --delete feature/velha

# Renomear
git branch -m old-name new-name
```

---

## 🚨 Resolver Conflitos

### Quando Acontecem

Conflitos ocorrem quando:
- Você e outra pessoa modificam mesma linha
- Você modifica arquivo que outra pessoa deletou
- Ambos adicionam arquivo com mesmo nome

### Como Resolver

```bash
# 1. Atualizar sua branch
git fetch origin
git rebase origin/main

# 2. Git informa conflitos
# CONFLICT (content): Merge conflict in arquivo.go

# 3. Abrir arquivo e resolver
# <<<<<< HEAD
# Seu código
# ======
# Código do main
# >>>>>> origin/main

# 4. Editar arquivo removendo markers
# ... resolver conflito ...

# 5. Adicionar arquivo resolvido
git add arquivo.go

# 6. Continuar rebase
git rebase --continue

# 7. Push (pode precisar de force)
git push --force-with-lease
```

---

## 📋 Checklist Antes de PR

- [ ] Branch atualizada com main
- [ ] Código formatado: `go fmt ./...`
- [ ] Testes passam: `go test ./...`
- [ ] Race detector passa: `go test ./... -race`
- [ ] Cobertura adequada: `go test ./... -cover`
- [ ] Commits seguem convenção
- [ ] Documentação atualizada
- [ ] Changelog atualizado (se aplicável)

---

## 🔗 Ver Também

- [Contributing](contributing.md) - Guia de contribuição
- [Code Review](code-review.md) - Processo de code review
- [Troubleshooting](troubleshooting.md) - Problemas comuns
