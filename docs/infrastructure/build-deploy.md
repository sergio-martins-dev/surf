# Infrastructure: Build & Deploy

**Última atualização**: 2025-12-12  
**Objetivo**: Como buildar e distribuir o projeto

---

## 🏗️ Build

### Requisitos

- **Go**: 1.24.0 ou superior
- **OS**: Windows, Linux, macOS
- **Network**: Para baixar dependências

### Build Simples

```bash
# Baixar dependências
go mod download

# Build
go build

# Resultado: executável `surf` (ou `surf.exe` no Windows)
```

### Build com Flags

```bash
# Build otimizado (produção)
go build -ldflags="-s -w" -trimpath

# Flags:
# -s : Remove symbol table
# -w : Remove DWARF debugging info
# -trimpath : Remove paths do binário
```

### Cross-compilation

Go permite compilar para diferentes OS/arquiteturas:

```bash
# Linux AMD64
GOOS=linux GOARCH=amd64 go build -o surf-linux-amd64

# Windows AMD64
GOOS=windows GOARCH=amd64 go build -o surf-windows-amd64.exe

# macOS ARM64 (Apple Silicon)
GOOS=darwin GOARCH=arm64 go build -o surf-darwin-arm64

# macOS AMD64 (Intel)
GOOS=darwin GOARCH=amd64 go build -o surf-darwin-amd64
```

### Build Targets Comuns

| OS | Arquitetura | GOOS | GOARCH |
|----|-------------|------|--------|
| Linux | 64-bit | linux | amd64 |
| Linux | ARM64 | linux | arm64 |
| Windows | 64-bit | windows | amd64 |
| macOS | Intel | darwin | amd64 |
| macOS | Apple Silicon | darwin | arm64 |

---

## 📦 Distribuição

### Como Biblioteca (go get)

Surf é primariamente uma **biblioteca**, não um executável.

**Instalação**:
```bash
go get github.com/enetx/surf
```

**Uso no código**:
```go
import "github.com/enetx/surf"

func main() {
    client := surf.NewClient()
    // ...
}
```

### Versionamento

Seguimos **Semantic Versioning** (semver):

```
MAJOR.MINOR.PATCH

1.2.3
│ │ │
│ │ └─ Patch: Bug fixes (backward compatible)
│ └─── Minor: New features (backward compatible)
└───── Major: Breaking changes
```

**Exemplos**:
- `v1.0.0` → `v1.0.1`: Bug fix (safe)
- `v1.0.0` → `v1.1.0`: Nova feature (safe)
- `v1.0.0` → `v2.0.0`: Breaking change (avaliar antes)

### Git Tags

```bash
# Criar tag
git tag v1.2.3

# Push tag
git push origin v1.2.3

# Ver tags
git tag -l
```

### go.mod dos Usuários

```go
module meu-projeto

go 1.24

require (
    github.com/enetx/surf v1.2.3  // Versão específica
)
```

---

## 🧪 Testing Antes de Release

### Checklist

```bash
# 1. Testes unitários
go test ./...

# 2. Race detector
go test ./... -race

# 3. Cobertura
go test ./... -cover

# 4. Vet
go vet ./...

# 5. Lint (se disponível)
golangci-lint run

# 6. Format
go fmt ./...

# 7. Build
go build

# 8. Exemplos
cd examples
go run get.go
cd ..
```

### CI/CD (Futuro)

Exemplo de GitHub Actions:

```yaml
name: Test & Build

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Go
        uses: actions/setup-go@v4
        with:
          go-version: '1.24'
      
      - name: Download dependencies
        run: go mod download
      
      - name: Run tests
        run: go test ./... -race -cover
      
      - name: Build
        run: go build
  
  build:
    needs: test
    runs-on: ubuntu-latest
    strategy:
      matrix:
        goos: [linux, windows, darwin]
        goarch: [amd64, arm64]
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Go
        uses: actions/setup-go@v4
        with:
          go-version: '1.24'
      
      - name: Build
        run: |
          GOOS=${{ matrix.goos }} GOARCH=${{ matrix.goarch }} \
          go build -ldflags="-s -w" -trimpath \
          -o surf-${{ matrix.goos }}-${{ matrix.goarch }}
      
      - name: Upload artifact
        uses: actions/upload-artifact@v3
        with:
          name: surf-${{ matrix.goos }}-${{ matrix.goarch }}
          path: surf-${{ matrix.goos }}-${{ matrix.goarch }}
```

---

## 📝 Release Process

### 1. Preparar Release

```bash
# 1. Atualizar CHANGELOG
# Adicionar entry em docs/changelog/

# 2. Commit mudanças
git add .
git commit -m "chore: prepare release v1.2.3"

# 3. Push
git push origin main
```

### 2. Criar Tag

```bash
# Criar tag anotada
git tag -a v1.2.3 -m "Release v1.2.3

- Feature X
- Bug fix Y
- Performance improvement Z"

# Push tag
git push origin v1.2.3
```

### 3. GitHub Release

1. Ir para: `https://github.com/enetx/surf/releases`
2. Click "Draft a new release"
3. Selecionar tag: `v1.2.3`
4. Título: `v1.2.3`
5. Descrição:
```markdown
## Features
- Feature X (#123)
- Feature Y (#124)

## Bug Fixes
- Fix Z (#125)

## Performance
- Improvement A (#126)

## Breaking Changes
None

## Upgrade Guide
```bash
go get -u github.com/enetx/surf@v1.2.3
```
```
6. Click "Publish release"

### 4. Anunciar

- GitHub Discussions
- README.md (se necessário)
- Social media (se aplicável)

---

## 🔧 Development Setup

### Workspace Setup

```bash
# Clone
git clone https://github.com/enetx/surf.git
cd surf

# Dependencies
go mod download

# Verify
go build
go test ./...
```

### IDE Setup (VS Code)

**Extensões recomendadas**:
- Go (golang.go)
- gopls (language server)
- Go Test Explorer

**settings.json**:
```json
{
    "go.useLanguageServer": true,
    "go.lintTool": "golangci-lint",
    "go.lintOnSave": "package",
    "[go]": {
        "editor.formatOnSave": true,
        "editor.codeActionsOnSave": {
            "source.organizeImports": true
        }
    }
}
```

---

## 📊 Build Metrics

### Binary Size

```bash
# Ver tamanho
ls -lh surf

# Comparar builds
# Normal
go build
ls -lh surf

# Otimizado
go build -ldflags="-s -w" -trimpath
ls -lh surf

# Diferença: ~30-40% menor
```

### Build Time

```bash
# Medir tempo de build
time go build

# Com cache limpo
go clean -cache
time go build
```

---

## 🚀 Performance Optimization

### Build Flags

```bash
# Máxima otimização
go build \
  -ldflags="-s -w" \
  -trimpath \
  -gcflags="-l=4" \
  -o surf
```

### Profiling

```bash
# CPU profiling
go test -cpuprofile=cpu.prof -bench=.
go tool pprof cpu.prof

# Memory profiling
go test -memprofile=mem.prof -bench=.
go tool pprof mem.prof
```

---

## 🐳 Docker (Futuro)

Exemplo de Dockerfile:

```dockerfile
# Build stage
FROM golang:1.24-alpine AS builder

WORKDIR /app

# Copy go mod files
COPY go.mod go.sum ./
RUN go mod download

# Copy source
COPY . .

# Build
RUN CGO_ENABLED=0 GOOS=linux go build \
    -ldflags="-s -w" \
    -trimpath \
    -o surf

# Runtime stage
FROM alpine:latest

RUN apk --no-cache add ca-certificates

WORKDIR /root/

# Copy binary
COPY --from=builder /app/surf .

CMD ["./surf"]
```

```bash
# Build image
docker build -t surf:latest .

# Run
docker run surf:latest
```

---

## 🔗 Ver Também

- [Dependencies](dependencies.md) - Dependências do projeto
- [Contributing](../development/contributing.md) - Como contribuir
- [go.mod](../../go.mod) - Módulo Go
