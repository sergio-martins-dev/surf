# API Documentation

**Status**: 🚧 Em Construção  
**Última atualização**: 2025-12-12

---

## 📋 Sobre

Esta pasta está reservada para **documentação de API** quando o projeto Surf evoluir para incluir endpoints HTTP ou serviços web.

Atualmente, Surf é uma **biblioteca HTTP client**, não um servidor/API. Portanto, esta seção está vazia.

---

## 🔮 Futuro

Se o projeto incluir componentes de servidor no futuro, esta pasta conterá:

### Estrutura Planejada

```
api/
├── README.md              # Este arquivo
├── endpoints.md           # Lista de endpoints
├── authentication.md      # Autenticação
├── rate-limiting.md       # Rate limiting
├── errors.md              # Códigos de erro
├── examples.md            # Exemplos de uso
└── openapi.yaml          # OpenAPI/Swagger spec
```

### Conteúdo Típico

#### endpoints.md
```markdown
# API Endpoints

## GET /api/users
Retorna lista de usuários

## POST /api/users
Cria novo usuário

...
```

#### authentication.md
```markdown
# Authentication

## Bearer Token
```
Authorization: Bearer <token>
```

## API Key
```
X-API-Key: <key>
```
```

#### rate-limiting.md
```markdown
# Rate Limiting

- 100 requests/minute por IP
- Headers de resposta:
  - X-RateLimit-Limit
  - X-RateLimit-Remaining
  - X-RateLimit-Reset
```

---

## 🎯 Status Atual

**Surf é atualmente**:
- ✅ HTTP Client Library
- ✅ Browser Impersonation
- ✅ TLS Fingerprinting
- ✅ HTTP/1.1, HTTP/2, HTTP/3 support

**Surf NÃO é**:
- ❌ HTTP Server
- ❌ REST API
- ❌ Web Framework

---

## 📚 Documentação Atual

Para documentação do cliente HTTP, ver:

- [Client](../modules/client.md) - Cliente HTTP
- [Request](../modules/request.md) - Requisições
- [Response](../modules/response.md) - Respostas
- [Builder](../modules/builder.md) - Configuração

---

## 🔗 Ver Também

- [Modules](../modules/) - Documentação dos módulos
- [Examples](../../examples/) - Exemplos de uso
- [README](../../README.md) - Documentação principal
