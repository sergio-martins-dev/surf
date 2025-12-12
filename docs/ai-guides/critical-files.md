# 🔴 Arquivos Críticos - Requer Processo Especial

**Última atualização**: 2025-12-12  
**Status**: Ativo  
**Prioridade**: 🔴 MÁXIMA  
**Audience**: IAs realizando manutenção

---

## ⚠️ ATENÇÃO

Estes arquivos são **EXTREMAMENTE SENSÍVEIS** e modificações incorretas podem:
- ❌ Quebrar todo o sistema
- ❌ Causar bugs sutis e difíceis de detectar
- ❌ Degradar performance drasticamente
- ❌ Comprometer fingerprinting e evasão de detecção
- ❌ Causar memory leaks ou deadlocks

**NUNCA** modifique sem seguir [modification-workflow.md](modification-workflow.md)

---

## 🔒 Nível 1: PROIBIDO MODIFICAR

Estes arquivos **NÃO DEVEM SER MODIFICADOS** exceto em casos extremos com revisão manual.

### 1. middleware.go

**Arquivo**: [middleware.go](../../middleware.go)

**Por que é crítico**:
- Usa heap de prioridades para ordenar middlewares
- Qualquer bug afeta TODO o fluxo de req/resp
- Sistema de prioridades é delicado
- Clone do heap precisa ser thread-safe

**Se REALMENTE precisar modificar**:
```go
// [IA] CRÍTICO: Sistema de heap com prioridades
// Não modificar sem entender completamente:
// 1. Como g.Heap funciona (min-heap por priority)
// 2. Por que usamos counter (estabilidade de sort)
// 3. Por que clonamos o heap em run() (thread-safety)
// Ver: docs/modules/middleware.md
```

**Teste mínimo necessário**:
```bash
go test ./tests/middleware_test.go -v
go test -race ./tests/middleware_test.go # Detectar race conditions
```

---

### 2. ja.go

**Arquivo**: [ja.go](../../ja.go)

**Por que é crítico**:
- Implementa JA3/JA4 TLS fingerprinting
- Qualquer erro torna o fingerprint detectável
- Interage com biblioteca uTLS de baixo nível
- Proxy handling é complexo

**O que NÃO fazer**:
```go
// ❌ NUNCA modificar ClientHelloSpec sem saber
spec.CipherSuites = [...] // Vai quebrar fingerprint!

// ❌ NUNCA trocar ordem de extensions
spec.Extensions = [...] // Ordem é crítica!

// ❌ NUNCA ignorar erros de utls
utls.SomeFunc() // SEMPRE verificar erro
```

**Áreas sensíveis**:
- `build()` - Configuração de transport
- `getDialer()` - Proxy handling
- Qualquer interação com `utls.UConn`

**Documentação relacionada**:
- [ja-fingerprinting.md](../modules/ja-fingerprinting.md)
- [TLS Fingerprinting Reference](https://lwthiker.com/networks/2022/06/17/tls-fingerprinting.html)

---

### 3. http3s.go

**Arquivo**: [http3s.go](../../http3s.go)

**Por que é crítico**:
- Implementação HTTP/3 com QUIC
- QUIC fingerprinting (JA4QUIC)
- Proxy SOCKS5 com UDP
- Fallback automático para HTTP/2
- Gerenciamento de conexões QUIC

**Complexidades**:
```go
// [IA] CRÍTICO: QUIC transport parameters
// Cada parâmetro afeta o fingerprint JA4QUIC
// Ver: https://github.com/FoxIO-LLC/ja4/blob/main/technical_details/JA4.md

// QUIC Initial Packet tem estrutura específica
// Modificar pode quebrar detecção de proxy ou fingerprint
```

**Áreas extremamente sensíveis**:
- `RoundTrip()` - Core do HTTP/3
- `getQUICSpec()` - Fingerprint spec
- `dialQUIC()` - Connection establishment
- Proxy handling com UDP

**Nunca modificar sem**:
- [ ] Entender completamente QUIC protocol
- [ ] Testar com Wireshark/tcpdump
- [ ] Verificar JA4QUIC fingerprint resultante
- [ ] Testar com proxies SOCKS5

---

### 4. ja_roundtripper.go

**Arquivo**: [ja_roundtripper.go](../../ja_roundtripper.go)

**Por que é crítico**:
- Wrapper para http.RoundTripper com uTLS
- Controla exatamente como TLS handshake acontece
- Gerencia conexões persistentes
- Thread-safety crítico

**Código crítico**:
```go
// [IA] CRÍTICO: uTLS handshake wrapper
// Esta é a ponte entre http.Transport e uTLS
// Qualquer erro aqui quebra TODOS os requests com JA3/JA4

func (j *jaRoundTripper) RoundTrip(req *http.Request) (*http.Response, error) {
    // Este método é chamado para TODA requisição
    // Não adicionar logging pesado ou operações lentas
}
```

**Nunca modificar**:
- Connection pooling logic
- TLS handshake sequence
- Error handling de uTLS
- Fallback logic

---

## ⚠️ Nível 2: MODIFICAR COM EXTREMO CUIDADO

Pode modificar, mas com testes extensivos e documentação.

### 5. impersonate.go

**Arquivo**: [impersonate.go](../../impersonate.go)

**Por que precisa cuidado**:
- Define perfis completos de navegadores
- Headers precisam estar na ordem correta
- User-Agent precisa ser consistente com outros headers
- Boundary generator precisa seguir padrão do navegador

**Pode modificar**:
- ✅ Adicionar novos navegadores
- ✅ Atualizar versões de navegadores existentes
- ✅ Ajustar headers específicos de OS

**NÃO pode modificar sem cuidado**:
- ❌ Ordem dos headers (afeta fingerprint)
- ❌ Valores de Sec-CH-UA (precisam bater com UA)
- ❌ JA3/JA4 specs (requer entender TLS)
- ❌ HTTP/2 settings (afeta HTTP/2 fingerprint)

**Exemplo de modificação segura**:
```go
// ✅ SEGURO - Atualizar versão do Chrome
headers.Set(header.USER_AGENT, "Mozilla/5.0 ... Chrome/143.0.0.0")
headers.Set(header.SEC_CH_UA, `"Chrome";v="143"`)

// ❌ PERIGOSO - Trocar ordem
headers.Set(header.COOKIE, "") // Mudou ordem!
headers.Set(header.ACCEPT_ENCODING, "gzip") // Fingerprint quebrado
```

**Checklist para modificação**:
- [ ] Headers estão na ordem original do navegador
- [ ] User-Agent é consistente com Sec-CH-UA
- [ ] Testado com site de fingerprinting (browserleaks.com)
- [ ] HTTP/2 settings batem com navegador real

---

### 6. client.go

**Arquivo**: [client.go](../../client.go)

**Por que precisa cuidado**:
- Core do sistema
- Gerencia middlewares
- Contém múltiplos métodos de requisição
- Thread-safety com mutexes

**Pode modificar**:
- ✅ Adicionar novos métodos HTTP (GET, POST, etc)
- ✅ Adicionar métodos utilitários
- ✅ Melhorar documentação

**Cuidado com**:
- ⚠️ Mutex locking (pode causar deadlock)
- ⚠️ Ordem de aplicação de middlewares
- ⚠️ Inicialização de campos em NewClient()
- ⚠️ Modificar Builder() - afeta construção

**Padrão para novos métodos**:
```go
// ✅ CORRETO - Seguir padrão existente
func (c *Client) MyMethod(rawURL g.String, data any) *Request {
    body, contentType, err := encodeData(data)
    
    req := &Request{
        request: c.newRequest(http.MethodMY, rawURL, body),
        cli:     c,
        err:     err,
    }
    
    if contentType.NotEmpty() {
        req.SetHeader(header.CONTENT_TYPE, contentType)
    }
    
    return req
}
```

---

### 7. builder.go

**Arquivo**: [builder.go](../../builder.go)

**Por que precisa cuidado**:
- Padrão Builder para configuração fluente
- Ordem de aplicação de configurações importa
- Interage com HTTP/2, HTTP/3, JA3, Impersonate

**Pode modificar**:
- ✅ Adicionar novos métodos de configuração
- ✅ Adicionar validações

**Cuidado com**:
- ⚠️ Build() - ordem de aplicação de settings
- ⚠️ Middleware priorities
- ⚠️ Interação entre HTTP/3 e browser detection
- ⚠️ Singleton pattern

**Padrão para novos métodos**:
```go
// ✅ CORRETO - Método fluente que retorna *Builder
func (b *Builder) MyConfig(value string) *Builder {
    return b.addCliMW(func(c *Client) error {
        // Sua configuração aqui
        return nil
    }, priority)
}
```

**Ordem no Build()** (NÃO MODIFICAR sem razão):
```go
func (b *Builder) Build() *Client {
    // 1. HTTP/3 settings (se ativado)
    if b.http3 { ... }
    
    // 2. Aplicar middlewares (em ordem de prioridade)
    b.cliMWs.run(b.cli)
    
    return b.cli
}
```

---

## 🟡 Nível 3: SEGURO MODIFICAR (com testes)

### 8. request.go

**Arquivo**: [request.go](../../request.go)

**Seguro modificar**:
- ✅ Adicionar métodos utilitários
- ✅ Adicionar setters de headers
- ✅ Melhorar tratamento de erros

**Testar sempre**:
```bash
go test ./tests/request_test.go -v
```

---

### 9. response.go

**Arquivo**: [response.go](../../response.go)

**Seguro modificar**:
- ✅ Adicionar métodos de conveniência
- ✅ Adicionar parsers (JSON, XML, etc)
- ✅ Melhorar acesso a dados

**Testar sempre**:
```bash
go test ./tests/response_test.go -v
```

---

### 10. body.go

**Arquivo**: [body.go](../../body.go)

**Seguro modificar**:
- ✅ Adicionar decompressores
- ✅ Melhorar cache
- ✅ Adicionar parsers

---

## 📋 Checklist de Modificação

Antes de modificar qualquer arquivo crítico:

### Fase 1: Preparação
- [ ] Li [ai-maintenance-guide.md](ai-maintenance-guide.md)
- [ ] Li documentação do módulo em [docs/modules/](../modules/)
- [ ] Entendi o código existente completamente
- [ ] Identifiquei todos os pontos de integração
- [ ] Verifiquei testes existentes

### Fase 2: Planejamento
- [ ] Defini abordagem clara
- [ ] Identifiquei testes necessários
- [ ] Planejei como reverter se necessário
- [ ] Documentei decisões de design

### Fase 3: Implementação
- [ ] Código compila sem erros
- [ ] Sem warnings do linter
- [ ] Segue padrões do projeto
- [ ] Mantém thread-safety
- [ ] Não quebra APIs públicas

### Fase 4: Testes
- [ ] Testes unitários passam
- [ ] Testes de integração passam
- [ ] Testado com -race flag
- [ ] Coverage não diminuiu
- [ ] Exemplos ainda funcionam

### Fase 5: Documentação
- [ ] Comentários de código atualizados
- [ ] Documentação do módulo atualizada
- [ ] Changelog entry criado
- [ ] Decisões de design documentadas

---

## 🆘 O Que Fazer Se Quebrou

### 1. Não Entre em Pânico
- Não faça mais modificações
- Não tente "consertar rapidamente"

### 2. Diagnóstico
```bash
# Verificar erros de compilação
go build ./...

# Rodar testes
go test ./... -v

# Verificar race conditions
go test ./... -race

# Checar com linter
golangci-lint run
```

### 3. Reverter
```bash
# Ver mudanças
git diff

# Reverter arquivo específico
git checkout -- file.go

# Reverter tudo
git reset --hard HEAD
```

### 4. Investigar
- Leia mensagens de erro cuidadosamente
- Verifique documentação do módulo
- Compare com código original
- Execute testes específicos em modo verbose

---

## 📚 Recursos por Arquivo

| Arquivo | Documentação | Testes | Referência Externa |
|---------|--------------|--------|-------------------|
| middleware.go | [middleware.md](../modules/middleware.md) | middleware_test.go | - |
| ja.go | [ja-fingerprinting.md](../modules/ja-fingerprinting.md) | ja_test.go | [TLS Fingerprinting](https://lwthiker.com/networks/2022/06/17/tls-fingerprinting.html) |
| http3s.go | [http3.md](../modules/http3.md) | http3s_test.go | [JA4 Spec](https://github.com/FoxIO-LLC/ja4) |
| impersonate.go | [impersonate.md](../modules/impersonate.md) | impersonate_test.go | [BrowserLeaks](https://browserleaks.com) |
| client.go | [client.md](../modules/client.md) | client_test.go | - |
| builder.go | [builder.md](../modules/builder.md) | builder_test.go | - |

---

## ⚠️ Sinais de Alerta

Se você ver estes sinais após modificação, **REVERTA IMEDIATAMENTE**:

- 🚨 Testes falhando
- 🚨 Panic em runtime
- 🚨 Deadlocks
- 🚨 Race conditions detectadas
- 🚨 Memory leaks
- 🚨 Performance 10x+ pior
- 🚨 Fingerprint detectável

---

**LEMBRE-SE**: É melhor **NÃO MODIFICAR** do que introduzir bugs sutis que levam semanas para detectar.
