# Infrastructure: Dependencies

**Última atualização**: 2025-12-12  
**Objetivo**: Explicar dependências externas do projeto

---

## 📦 Dependências Principais

### Core Libraries

#### 1. github.com/enetx/g v1.0.195

**O que é**: Biblioteca de utilidades funcionais para Go

**Uso no Surf**:
- `g.Result<T>` - Result monad para error handling
- `g.Option<T>` - Option monad para valores opcionais
- `g.Heap<T>` - Min-heap para middleware priorities
- `g.Int`, `g.String` - Tipos wrapper com métodos úteis

**Equivalente Node.js**: Lodash + fp-ts

**Exemplo**:
```go
// Result monad
resp := client.Get(url).Do() // Retorna Result[*Response]

if resp.IsOk() {
    body := resp.Unwrap().Body.String()
} else {
    err := resp.Err()
}
```

**Por que usamos**: 
- Error handling mais explícito
- Evita nil pointer panics
- Programação funcional em Go

---

### HTTP Implementations

#### 2. github.com/enetx/http v1.0.19

**O que é**: Fork do `net/http` padrão com melhorias

**Uso no Surf**:
- HTTP/1.1 requests
- HTTP client base

**Por que não usar stdlib**: 
- Melhorias de performance
- Features adicionais
- Melhor controle

---

#### 3. github.com/enetx/http2 v1.0.20

**O que é**: Implementação HTTP/2 customizada

**Uso no Surf**:
- HTTP/2 requests
- H2 fingerprinting
- Server Push (se suportado)

**Features**:
- Connection pooling
- Multiplexing
- Header compression (HPACK)

---

#### 4. github.com/enetx/uquic v0.0.0-20251211194956

**O que é**: Implementação QUIC para HTTP/3

**Uso no Surf**:
- HTTP/3 requests
- 0-RTT connection
- QUIC transport

**Por que HTTP/3**:
- Mais rápido (menos latência)
- Melhor em redes instáveis
- Built-in encryption

**Equivalente Node.js**: Nenhum nativo (precisa bibliotecas experimentais)

---

### TLS & Security

#### 5. github.com/enetx/utls v0.0.0-20251024090823

**O que é**: Fork do `crypto/tls` com TLS fingerprinting

**Uso no Surf**:
- Browser impersonation
- JA3/JA4 fingerprinting
- TLS customização

**O que permite**:
- Simular Chrome, Firefox, etc
- Bypass fingerprint detection
- Custom TLS configs

**Exemplo**:
```go
client := surf.NewClient().
    Builder().
    Impersonate(surf.Chrome130). // Simula Chrome
    Build()
```

---

### Compression

#### 6. github.com/andybalholm/brotli v1.1.1

**O que é**: Compressão Brotli

**Uso**: Decompressão de responses com `Content-Encoding: br`

**Vantagem**: Melhor taxa de compressão que gzip

---

#### 7. github.com/klauspost/compress v1.17.11

**O que é**: Compressão/descompressão rápida

**Uso**:
- Gzip
- Zstd (Facebook compression)
- Deflate

**Por que não stdlib**: Mais rápido e mais features

---

### Cookies

#### 8. github.com/enetx/ccjar v0.0.0-20250116202956

**O que é**: Cookie jar com Chrome compatibility

**Uso**: Gerenciamento de cookies

**Features**:
- Cookie persistence
- Chrome-compatible
- Domain/path matching

---

### Utilities

#### 9. golang.org/x/net v0.34.0

**O que é**: Networking utilities oficiais do Go

**Uso**:
- HTTP/2 support
- Proxy support
- Connection utilities

---

#### 10. golang.org/x/crypto v0.32.0

**O que é**: Crypto utilities oficiais do Go

**Uso**:
- HKDF (key derivation)
- Curve25519 (elliptic curve)

---

#### 11. golang.org/x/sys v0.29.0

**O que é**: System calls

**Uso**: Low-level system operations

---

#### 12. golang.org/x/text v0.21.0

**O que é**: Text processing

**Uso**: Encoding detection/conversion

---

## 🔄 Gerenciamento de Dependências

### go.mod

Arquivo que declara dependências:

```go
module github.com/enetx/surf

go 1.24.0

require (
    github.com/enetx/g v1.0.195
    github.com/enetx/http v1.0.19
    github.com/enetx/http2 v1.0.20
    // ...
)
```

### Comandos Úteis

```bash
# Ver dependências
go list -m all

# Atualizar dependências
go get -u ./...

# Limpar dependências não usadas
go mod tidy

# Download dependências
go mod download

# Ver por que dependência é necessária
go mod why github.com/enetx/g

# Ver grafo de dependências
go mod graph
```

---

## 🔒 Segurança

### Verificar Vulnerabilidades

```bash
# Scan vulnerabilidades conhecidas
go install golang.org/x/vuln/cmd/govulncheck@latest
govulncheck ./...
```

### Update Policy

- **Patch versions** (1.0.x): Atualizar sempre que possível
- **Minor versions** (1.x.0): Revisar changelog antes
- **Major versions** (x.0.0): Avaliar breaking changes

---

## 📊 Dependency Tree

```
surf
├── g (functional utilities)
│   └── No dependencies
├── http (HTTP/1.1)
│   └── golang.org/x/net
├── http2 (HTTP/2)
│   └── golang.org/x/net
├── uquic (HTTP/3)
│   ├── golang.org/x/crypto
│   └── golang.org/x/sys
├── utls (TLS fingerprinting)
│   └── golang.org/x/crypto
└── compress (compression)
    └── No dependencies
```

---

## 🎯 Por Que Essas Dependências?

### vs Stdlib

**Pergunta**: Por que não usar apenas stdlib (net/http, crypto/tls)?

**Resposta**:
- **Performance**: Implementações otimizadas
- **Features**: HTTP/3, fingerprinting, impersonation não existem em stdlib
- **Controle**: Customização profunda não possível com stdlib
- **Compatibilidade**: Browser impersonation requer modificações no TLS

### Equivalente Node.js

Se Surf fosse em Node.js, dependências seriam:

```json
{
  "dependencies": {
    "axios": "^1.6.0",           // HTTP client
    "tough-cookie": "^4.1.0",     // Cookies
    "brotli": "^1.3.0",           // Compression
    "http2": "built-in",          // HTTP/2
    "fp-ts": "^2.16.0",           // Functional (Result/Option)
    "puppeteer": "^21.0.0"        // Browser impersonation
  }
}
```

---

## 🔗 Ver Também

- [Build & Deploy](build-deploy.md) - Como buildar o projeto
- [go.mod](../../go.mod) - Arquivo de dependências
