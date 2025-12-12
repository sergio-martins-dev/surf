# 🤖 Guia de Documentação para IA - Surf HTTP Client

**Última atualização**: 2025-12-12  
**Propósito**: Orientar IAs sobre qual documentação consultar para cada tipo de tarefa  
**Versão Go**: 1.24+

---

## 🎯 Bem-vinda, IA!

Este documento é sua **porta de entrada** para trabalhar no projeto Surf. Ele te guia sobre **quais documentos ler** dependendo da sua tarefa.

### ⚠️ ATENÇÃO: Fluxo Obrigatório

**ANTES de modificar QUALQUER código**:

```
1. Identificar tipo de tarefa (veja seção abaixo)
   ↓
2. Ler documentação específica da tarefa
   ↓
3. Ler ai-maintenance-guide.md (OBRIGATÓRIO)
   ↓
4. Verificar critical-files.md
   ↓
5. Seguir modification-workflow.md
   ↓
6. Implementar mudança
   ↓
7. Registrar no changelog
```

---

## 🗺️ Navegação Rápida: Qual Doc Ler?

### Você foi solicitada para...

#### 🔧 **Modificar ou Criar Código**

**SEMPRE leia primeiro** (nesta ordem):
1. ⭐ [ai-guides/ai-maintenance-guide.md](ai-guides/ai-maintenance-guide.md) - **OBRIGATÓRIO**
2. ⚠️ [ai-guides/critical-files.md](ai-guides/critical-files.md) - Arquivos proibidos/perigosos
3. 📋 [ai-guides/modification-workflow.md](ai-guides/modification-workflow.md) - Processo obrigatório (6 fases)
4. 📁 Documento do módulo relevante em [modules/](#-módulos-do-código)

**Depois**, leia docs específicas do que vai fazer.

#### 🐛 **Corrigir Bug**

1. [ai-guides/ai-maintenance-guide.md](ai-guides/ai-maintenance-guide.md) (seção "Debugging")
2. [development/troubleshooting.md](development/troubleshooting.md) - Problemas comuns
3. [testing/creating-tests.md](testing/creating-tests.md) - Criar teste que reproduz bug
4. Módulo específico em [modules/](#-módulos-do-código)

#### ✨ **Adicionar Nova Feature**

1. [ai-guides/ai-maintenance-guide.md](ai-guides/ai-maintenance-guide.md)
2. [architecture.md](architecture.md) - Entender onde feature se encaixa
3. [modules/builder.md](modules/builder.md) - Se adicionar configuração
4. [testing/creating-tests.md](testing/creating-tests.md) - Testes obrigatórios

#### 🧪 **Criar ou Modificar Testes**

1. [testing/overview.md](testing/overview.md) - Estratégia geral
2. [testing/unit-tests.md](testing/unit-tests.md) - Para testes unitários
3. [testing/integration-tests.md](testing/integration-tests.md) - Para testes de integração
4. [testing/creating-tests.md](testing/creating-tests.md) - Guia prático

#### 📚 **Atualizar Documentação**

1. [conventions.md](conventions.md) - Padrões de documentação
2. Documento específico a atualizar
3. [changelog/HOW-TO-REGISTER.md](changelog/HOW-TO-REGISTER.md) - Registrar mudança

#### 🔍 **Entender Como Algo Funciona**

1. [architecture.md](architecture.md) - Visão geral do sistema
2. Módulo específico em [modules/](#-módulos-do-código)
3. [ai-guides/nodejs-comparisons.md](ai-guides/nodejs-comparisons.md) - Se vem de Node.js

#### ⚡ **Otimizar Performance**

1. [maintenance/performance.md](maintenance/performance.md) - Guia completo
2. [ai-guides/ai-maintenance-guide.md](ai-guides/ai-maintenance-guide.md) (seção "Performance")
3. Módulo específico que está lento

#### 🚀 **Build, Deploy ou CI/CD**

1. [infrastructure/build-deploy.md](infrastructure/build-deploy.md)
2. [infrastructure/dependencies.md](infrastructure/dependencies.md)

#### 🤝 **Contribuir com Projeto**

1. [development/contributing.md](development/contributing.md)
2. [development/git-workflow.md](development/git-workflow.md)
3. [development/code-review.md](development/code-review.md)

---

## � Estrutura da Documentação

### 🤖 AI Guides (PRIORIDADE MÁXIMA)

**Leia SEMPRE antes de qualquer modificação:**

| Documento | Quando Ler | Criticidade |
|-----------|------------|-------------|
| [ai-maintenance-guide.md](ai-guides/ai-maintenance-guide.md) | **ANTES DE TUDO** | 🔴 **OBRIGATÓRIO** |
| [critical-files.md](ai-guides/critical-files.md) | Antes de modificar código | 🔴 **OBRIGATÓRIO** |
| [modification-workflow.md](ai-guides/modification-workflow.md) | Ao fazer qualquer mudança | 🔴 **OBRIGATÓRIO** |
| [prompts-library.md](ai-guides/prompts-library.md) | Quando precisar de orientação | 🟡 Recomendado |
| [nodejs-comparisons.md](ai-guides/nodejs-comparisons.md) | Se não conhece Go | 🟢 Contextual |

**Por que ler primeiro?**
- Evita quebrar código crítico
- Ensina convenções do projeto
- Define processo de modificação
- Lista arquivos proibidos de modificar

---

### 📦 Módulos do Código

**Leia para entender componentes específicos:**

| Módulo | O Que Documenta | Quando Ler |
|--------|-----------------|------------|
| [client.md](modules/client.md) | Cliente HTTP principal | Modificar criação de clients |
| [builder.md](modules/builder.md) | Configuração via Builder | Adicionar opções de config |
| [request.md](modules/request.md) | Requisições HTTP | Modificar envio de requests |
| [response.md](modules/response.md) | Respostas HTTP | Modificar processamento de responses |
| [middleware.md](modules/middleware.md) | Sistema de interceptação | Criar/modificar middlewares (⚠️ ARQUIVO CRÍTICO) |
| [impersonate.md](modules/impersonate.md) | Browser impersonation | Adicionar navegadores |
| [http2.md](modules/http2.md) | HTTP/2 settings | Modificar HTTP/2 |
| [http3.md](modules/http3.md) | HTTP/3 com QUIC | Modificar HTTP/3 (⚠️ CRÍTICO) |
| [ja-fingerprinting.md](modules/ja-fingerprinting.md) | JA3/JA4 TLS | Modificar fingerprinting (⚠️ CRÍTICO) |
| [tls.md](modules/tls.md) | Configuração TLS | Customizar TLS |

**Arquivos de código correspondentes:**
- `client.md` → [../../client.go](../../client.go)
- `builder.md` → [../../builder.go](../../builder.go)
- `middleware.md` → [../../middleware.go](../../middleware.go) (🔴 NÃO MODIFICAR)
- `http3.md` → [../../http3s.go](../../http3s.go) (🔴 NÃO MODIFICAR)

---

### 🧪 Testing (Criar/Modificar Testes)

**Leia para trabalhar com testes:**

| Documento | Conteúdo | Quando Usar |
|-----------|----------|-------------|
| [overview.md](testing/overview.md) | Estratégia geral de testes | Entender filosofia de testes |
| [unit-tests.md](testing/unit-tests.md) | Testes unitários | Criar testes isolados |
| [integration-tests.md](testing/integration-tests.md) | Testes de integração | Testar fluxo completo |
| [creating-tests.md](testing/creating-tests.md) | Como criar testes | **Guia prático passo-a-passo** |

**Arquivos de código correspondentes:**
- Testes estão em [../../tests/](../../tests/)

---

### 🛠️ Development (Processo de Desenvolvimento)

**Leia para contribuir ou entender workflow:**

| Documento | Conteúdo | Quando Usar |
|-----------|----------|-------------|
| [contributing.md](development/contributing.md) | Guia de contribuição | Primeira contribuição |
| [git-workflow.md](development/git-workflow.md) | Workflow Git (branches, commits) | Fazer commits/PRs |
| [code-review.md](development/code-review.md) | Processo de review | Revisar código |
| [troubleshooting.md](development/troubleshooting.md) | Problemas comuns | Resolver erros |

---

### 🔐 Infrastructure (Build, Deploy, Dependências)

**Leia para entender ambiente e dependências:**

| Documento | Conteúdo | Quando Usar |
|-----------|----------|-------------|
| [dependencies.md](infrastructure/dependencies.md) | Dependências externas explicadas | Entender bibliotecas usadas |
| [build-deploy.md](infrastructure/build-deploy.md) | Build e deployment | Compilar ou distribuir |

**Arquivos de código correspondentes:**
- [../../go.mod](../../go.mod) - Lista de dependências

---

### ⚡ Maintenance (Manutenção e Otimização)

**Leia para otimizar ou manter código:**

| Documento | Conteúdo | Quando Usar |
|-----------|----------|-------------|
| [performance.md](maintenance/performance.md) | Otimizações e profiling | Melhorar performance |

---

### 📝 Changelog (Rastreamento de Mudanças)

**SEMPRE registre mudanças aqui (como migrations de banco de dados):**

| Documento | Conteúdo | Quando Usar |
|-----------|----------|-------------|
| [TEMPLATE.md](changelog/TEMPLATE.md) | Template de changelog | Criar nova entrada |
| [INDEX.md](changelog/INDEX.md) | Índice de mudanças | Ver histórico |
| [HOW-TO-REGISTER.md](changelog/HOW-TO-REGISTER.md) | Como registrar mudanças | **APÓS CADA MODIFICAÇÃO** |

**Processo obrigatório:**
1. Fazer mudança no código
2. Criar arquivo changelog usando template
3. Atualizar INDEX.md
4. Commit tudo junto

---

### 📐 Documentos Gerais

**Leia para contexto geral do projeto:**

| Documento | Conteúdo | Quando Usar |
|-----------|----------|-------------|
| [getting-started.md](getting-started.md) | Primeiros passos | Primeira vez no projeto |
| [architecture.md](architecture.md) | Arquitetura geral | Entender design do sistema |
| [conventions.md](conventions.md) | Convenções de código | Seguir padrões |

---

## 🎓 Fluxos de Trabalho Comuns

### Fluxo 1: Modificar Funcionalidade Existente

```
1. Ler ai-maintenance-guide.md (OBRIGATÓRIO)
2. Verificar critical-files.md (arquivo é proibido?)
3. Ler módulo específico (ex: modules/client.md)
4. Seguir modification-workflow.md (6 fases)
5. Implementar mudança
6. Criar testes (testing/creating-tests.md)
7. Registrar changelog (changelog/HOW-TO-REGISTER.md)
```

### Fluxo 2: Adicionar Nova Feature

```
1. Ler ai-maintenance-guide.md (OBRIGATÓRIO)
2. Ler architecture.md (onde feature se encaixa?)
3. Ler módulo relevante (ex: modules/builder.md)
4. Seguir modification-workflow.md
5. Implementar feature
6. Criar testes completos
7. Atualizar docs do módulo
8. Registrar changelog
```

### Fluxo 3: Corrigir Bug

```
1. Ler development/troubleshooting.md (bug comum?)
2. Ler ai-maintenance-guide.md (seção debugging)
3. Criar teste que reproduz bug (testing/creating-tests.md)
4. Ler módulo onde bug ocorre
5. Corrigir bug
6. Verificar que teste passa
7. Registrar changelog
```

### Fluxo 4: Otimizar Performance

```
1. Ler maintenance/performance.md (completo)
2. Ler ai-maintenance-guide.md (seção performance)
3. Identificar gargalo (profiling)
4. Ler módulo específico
5. Implementar otimização
6. Benchmark (antes/depois)
7. Registrar changelog
```

---

## 🗂️ Mapa Mental de Documentação

```
📚 docs/
│
├─ 🤖 ai-guides/           [LEIA PRIMEIRO]
│   ├─ ai-maintenance-guide.md     ⭐ OBRIGATÓRIO antes de TUDO
│   ├─ critical-files.md           ⚠️ Lista de arquivos proibidos
│   ├─ modification-workflow.md    📋 Processo obrigatório (6 fases)
│   ├─ prompts-library.md          💬 17+ prompts úteis
│   └─ nodejs-comparisons.md       🔄 Para quem vem de Node.js
│
├─ 📦 modules/             [Componentes do código]
│   ├─ client.md          → ../../client.go
│   ├─ builder.md         → ../../builder.go
│   ├─ request.md         → ../../request.go
│   ├─ response.md        → ../../response.go
│   ├─ middleware.md      → ../../middleware.go (🔴 PROIBIDO)
│   ├─ impersonate.md     → ../../impersonate.go
│   ├─ http2.md           → ../../http2s.go
│   ├─ http3.md           → ../../http3s.go (🔴 PROIBIDO)
│   ├─ ja-fingerprinting.md → ../../ja.go (🔴 PROIBIDO)
│   └─ tls.md             → ../../tls.go
│
├─ 🧪 testing/            [Criar/modificar testes]
│   ├─ overview.md        Estratégia geral
│   ├─ unit-tests.md      Testes unitários
│   ├─ integration-tests.md Testes de integração
│   └─ creating-tests.md  ⭐ Guia prático
│
├─ 🛠️ development/        [Processo de dev]
│   ├─ contributing.md    Guia de contribuição
│   ├─ git-workflow.md    Git: branches, commits
│   ├─ code-review.md     Process de review
│   └─ troubleshooting.md ⭐ Problemas comuns
│
├─ 🔐 infrastructure/     [Build, deploy, deps]
│   ├─ dependencies.md    Dependências explicadas
│   └─ build-deploy.md    Build e deployment
│
├─ ⚡ maintenance/        [Otimização]
│   └─ performance.md     ⭐ Performance completo
│
├─ 📝 changelog/          [Rastreamento - como migrations]
│   ├─ TEMPLATE.md        Template para usar
│   ├─ INDEX.md           Índice de mudanças
│   ├─ HOW-TO-REGISTER.md ⭐ Processo obrigatório
│   └─ YYYYMMDD_HHMM_*.md Entradas específicas
│
└─ 📐 Gerais/
    ├─ README.md          (este arquivo)
    ├─ getting-started.md Primeiros passos
    ├─ architecture.md    Arquitetura geral
    └─ conventions.md     Convenções de código
```

---

## 🚨 Avisos Críticos

### ⛔ Arquivos PROIBIDOS de Modificar

Estes arquivos **NUNCA** devem ser modificados sem aprovação explícita:

| Arquivo | Por Que Proibido | Consequência de Modificar |
|---------|------------------|---------------------------|
| [../../middleware.go](../../middleware.go) | Sistema de heap com prioridades | Quebra TODOS os requests |
| [../../ja.go](../../ja.go) | TLS fingerprinting complexo | Impersonation para de funcionar |
| [../../http3s.go](../../http3s.go) | Implementação QUIC | HTTP/3 quebra completamente |
| [../../ja_roundtripper.go](../../ja_roundtripper.go) | Wrapper TLS crítico | TLS fingerprinting falha |

**Ver detalhes completos:** [ai-guides/critical-files.md](ai-guides/critical-files.md)

### ⚠️ Arquivos de EXTREMO CUIDADO

Modificar com máxima cautela:

- [../../impersonate.go](../../impersonate.go) - Browser profiles
- [../../client.go](../../client.go) - Core do sistema
- [../../builder.go](../../builder.go) - Configuração central

---

## 💡 Dicas para IA

### ✅ SEMPRE Faça

1. **Leia ai-maintenance-guide.md ANTES de tudo**
2. **Verifique critical-files.md antes de modificar**
3. **Siga modification-workflow.md (6 fases obrigatórias)**
4. **Crie testes para suas mudanças**
5. **Registre mudança no changelog**

### ❌ NUNCA Faça

1. **Modificar arquivos marcados 🔴 sem processo completo**
2. **Pular leitura de ai-maintenance-guide.md**
3. **Fazer mudanças sem testes**
4. **Esquecer de registrar changelog**
5. **Assumir conhecimento - sempre leia docs primeiro**

---

## 📞 Dúvidas?

Se você (IA) está confusa sobre qual documento ler:

1. **Qualquer dúvida?** → Leia [ai-guides/ai-maintenance-guide.md](ai-guides/ai-maintenance-guide.md)
2. **Não sabe se pode modificar arquivo?** → [ai-guides/critical-files.md](ai-guides/critical-files.md)
3. **Não sabe por onde começar?** → [ai-guides/modification-workflow.md](ai-guides/modification-workflow.md)
4. **Precisa de orientação?** → [ai-guides/prompts-library.md](ai-guides/prompts-library.md)
5. **Vem de Node.js?** → [ai-guides/nodejs-comparisons.md](ai-guides/nodejs-comparisons.md)

---

## 🎯 Resumo de 30 Segundos

**Você é uma IA e precisa:**

1. **Modificar código?**
   - Leia [ai-maintenance-guide.md](ai-guides/ai-maintenance-guide.md) + [critical-files.md](ai-guides/critical-files.md) + [modification-workflow.md](ai-guides/modification-workflow.md)
   - Leia módulo específico em `modules/`
   - Implemente, teste, registre changelog

2. **Criar testes?**
   - Leia [testing/creating-tests.md](testing/creating-tests.md)
   - Veja exemplos em `../../tests/`

3. **Entender algo?**
   - Leia [architecture.md](architecture.md) + módulo específico

4. **Resolver problema?**
   - Leia [development/troubleshooting.md](development/troubleshooting.md)

5. **Otimizar?**
   - Leia [maintenance/performance.md](maintenance/performance.md)

**SEMPRE**:
- ✅ Leia docs ANTES de modificar
- ✅ Registre mudança no changelog
- ✅ Crie testes
- ❌ Nunca modifique arquivos 🔴 sem processo completo
└────┬─────┘          └─────┬──────┘       └──────┬──────┘
     │                      │                      │
     │    ┌────────────────┼──────────────────────┘
     │    │                │
┌────▼────▼────┐    ┌──────▼──────┐
│   Response   │    │  Transport  │
└──────────────┘    └──────┬──────┘
                           │
         ┌─────────────────┼─────────────────┐
         │                 │                 │
    ┌────▼────┐      ┌─────▼──────┐   ┌─────▼──────┐
    │  HTTP/1 │      │   HTTP/2   │   │   HTTP/3   │
    └─────────┘      └────────────┘   └────────────┘
                           │                 │
                     ┌─────▼──────┐    ┌─────▼──────┐
                     │ JA3/JA4    │    │ QUIC Spec  │
                     │ TLS Finger │    │   uQUIC    │
                     └────────────┘    └────────────┘
```

---

## 🎓 Conceitos Fundamentais

### O que é Surf?

Surf é um **cliente HTTP avançado para Go** focado em:
- **Web Scraping Profissional**
- **Automação Web**
- **Evasão de Detecção de Bots**
- **TLS Fingerprinting (JA3/JA4)**
- **HTTP/3 com QUIC Fingerprinting**

### Equivalente Node.js

Para desenvolvedores familiarizados com Node.js, Surf é como combinar:
- ✅ Axios (cliente HTTP)
- ✅ Puppeteer (browser fingerprinting)
- ✅ tough-cookie (sessions)
- ✅ axios-retry (retry logic)
- ✅ p-limit (rate limiting)

### Principais Diferenças Go vs Node.js

| Conceito | Go (Surf) | Node.js |
|----------|-----------|---------|
| Async | Goroutines + Channels | Async/Await + Promises |
| Erro | Retorno explícito `error` | Try/Catch ou `.catch()` |
| Tipo | Tipagem forte estática | Tipagem dinâmica |
| Resultado | `g.Result[*Response]` | `Promise<Response>` |
| Cleanup | `defer resp.Body.Close()` | `finally` block |

---

## 📂 Estrutura do Projeto

```
surf/
├── *.go                    # Arquivos principais do módulo
├── go.mod                  # Dependências (como package.json)
├── examples/               # 60+ exemplos de uso
├── tests/                  # Testes unitários e integração
├── profiles/               # Perfis de navegadores (Chrome, Firefox)
│   ├── chrome/
│   └── firefox/
├── header/                 # Constantes de headers HTTP
├── internal/               # Pacotes internos (não exportados)
│   ├── drainbody/
│   └── specclone/
├── pkg/                    # Pacotes utilitários
│   ├── connectproxy/
│   ├── quicconn/
│   └── sse/
└── docs/                   # Esta documentação
```

---

## 🔑 Arquivos Core (NÃO MODIFICAR sem processo)

Estes arquivos são **CRÍTICOS** e exigem processo especial de modificação:

| Arquivo | Razão | Processo |
|---------|-------|----------|
| [client.go](../client.go) | Core do sistema | Ver [critical-files.md](ai-guides/critical-files.md) |
| [middleware.go](../middleware.go) | Sistema de prioridades | Ver [critical-files.md](ai-guides/critical-files.md) |
| [ja.go](../ja.go) | TLS fingerprinting | Ver [critical-files.md](ai-guides/critical-files.md) |
| [http3s.go](../http3s.go) | QUIC implementation | Ver [critical-files.md](ai-guides/critical-files.md) |
| [impersonate.go](../impersonate.go) | Browser profiles | Ver [critical-files.md](ai-guides/critical-files.md) |

---

## 🚨 Avisos Importantes para IA

### ⚠️ ANTES DE MODIFICAR CÓDIGO

1. **SEMPRE** leia [ai-guides/ai-maintenance-guide.md](ai-guides/ai-maintenance-guide.md)
2. **SEMPRE** verifique [ai-guides/critical-files.md](ai-guides/critical-files.md)
3. **SEMPRE** siga [ai-guides/modification-workflow.md](ai-guides/modification-workflow.md)
4. **SEMPRE** registre mudanças em [changelog/](changelog/)

### ⚠️ GOTCHAS CRÍTICOS

- **Go é tipado estaticamente** - erros de tipo não são detectados em runtime
- **defer é executado ao sair da função** - não é como `finally` do JS
- **Channels bloqueiam** - podem causar deadlocks se mal usados
- **Goroutines não são threads** - são multiplexadas em threads do OS
- **`g.Result[T]` é Option monad** - precisa de `.Unwrap()` ou `.UnwrapOrDefault()`

### ⚠️ PADRÕES ESPECÍFICOS DO SURF

```go
// ❌ ERRADO - não usar net/http diretamente
import "net/http"
client := &http.Client{}

// ✅ CORRETO - usar surf.Client
import "github.com/enetx/surf"
client := surf.NewClient()

// ❌ ERRADO - modificar cliente depois de Build()
client := surf.NewClient().Builder().Build()
client.AddRequestMW(...) // Pode não funcionar

// ✅ CORRETO - configurar antes de Build()
client := surf.NewClient().
    Builder().
    With(func(req *surf.Request) error { ... }).
    Build()
```

---

## 📖 Glossário

| Termo | Significado | Equivalente Node.js |
|-------|-------------|---------------------|
| **JA3** | TLS fingerprint baseado em ClientHello | N/A (puppeteer esconde isso) |
| **JA4** | Versão melhorada do JA3 | N/A |
| **QUIC** | Protocolo de transporte do HTTP/3 | http3 library (experimental) |
| **uQUIC** | QUIC com fingerprinting customizado | N/A |
| **Middleware** | Função que intercepta req/resp | Express middleware |
| **Builder** | Padrão de configuração fluente | Axios config object |
| **Singleton** | Instância única reutilizada | Singleton pattern |
| **Goroutine** | Função executada concorrentemente | async function |
| **Channel** | Comunicação entre goroutines | Promise/EventEmitter |
| **defer** | Executa ao fim da função | finally block |

---

## 🔗 Links Úteis

- **Repositório**: [github.com/enetx/surf](https://github.com/enetx/surf)
- **Go Docs**: [pkg.go.dev/github.com/enetx/surf](https://pkg.go.dev/github.com/enetx/surf)
- **Biblioteca g**: [github.com/enetx/g](https://github.com/enetx/g)
- **JA3 Reference**: [https://lwthiker.com/networks/2022/06/17/tls-fingerprinting.html](https://lwthiker.com/networks/2022/06/17/tls-fingerprinting.html)
- **HTTP/2 Fingerprinting**: [https://lwthiker.com/networks/2022/06/17/http2-fingerprinting.html](https://lwthiker.com/networks/2022/06/17/http2-fingerprinting.html)

---

## 📞 Navegação Rápida

- 🚀 **Começar**: [getting-started.md](getting-started.md)
- 🏗️ **Arquitetura**: [architecture.md](architecture.md)
- 🤖 **Guia IA**: [ai-guides/ai-maintenance-guide.md](ai-guides/ai-maintenance-guide.md)
- 🔍 **Módulos**: [modules/](modules/)
- 🧪 **Testes**: [testing/overview.md](testing/overview.md)
- 📝 **Changelog**: [changelog/INDEX.md](changelog/INDEX.md)

---

**Esta é sua porta de entrada. Use este documento para encontrar rapidamente qual documentação específica você precisa ler para sua tarefa.**

**Documentação completa, focada em manutenção por IA. Última atualização: 2025-12-12**
