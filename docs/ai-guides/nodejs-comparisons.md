# 🔄 Comparações com Node.js - Para Desenvolvedores JavaScript

**Última atualização**: 2025-12-12  
**Status**: Ativo  
**Audience**: Desenvolvedores familiarizados com Node.js aprendendo Go/Surf

---

## 🎯 Objetivo

Este documento ajuda desenvolvedores JavaScript/Node.js a entender o projeto Surf através de comparações diretas com bibliotecas e conceitos familiares.

---

## 📦 Equivalências de Bibliotecas

### Surf ≈ Axios + Puppeteer + muito mais

```javascript
// Node.js - Múltiplas bibliotecas
const axios = require('axios');
const puppeteer = require('puppeteer');
const tough = require('tough-cookie');
const axiosRetry = require('axios-retry');
const pLimit = require('p-limit');
```

```go
// Go - Uma biblioteca
import "github.com/enetx/surf"

client := surf.NewClient() // Tem tudo!
```

| Funcionalidade | Node.js | Go (Surf) |
|----------------|---------|-----------|
| HTTP Client | axios, got, node-fetch | surf.Client |
| Browser Fingerprinting | puppeteer, playwright | surf.Impersonate() |
| Cookies/Sessions | tough-cookie | Built-in (surf.Builder().Session()) |
| Retry Logic | axios-retry | Built-in (surf.Builder().Retry()) |
| Rate Limiting | p-limit, bottleneck | Built-in (surf.Builder().Limiter()) |
| HTTP/2 | http2 (native) | Built-in |
| HTTP/3 | experimental | Built-in com QUIC fingerprinting |

---

## 🔤 Conceitos Fundamentais

### 1. Async/Await vs Goroutines

**Node.js** usa Promises e async/await:
```javascript
// Node.js
async function fetchData() {
    const response = await axios.get('https://api.example.com');
    return response.data;
}
```

**Go** usa goroutines e channels:
```go
// Go
func fetchData() ([]byte, error) {
    resp := surf.NewClient().Get("https://api.example.com").Do()
    if resp.IsErr() {
        return nil, resp.Err()
    }
    defer resp.Unwrap().Body.Close()
    return resp.Unwrap().Body.Bytes().Std(), nil
}
```

**Concorrência**:
```javascript
// Node.js - Promise.all
const results = await Promise.all([
    axios.get('url1'),
    axios.get('url2'),
    axios.get('url3')
]);
```

```go
// Go - Goroutines + channels
results := make(chan *surf.Response, 3)

go func() { results <- client.Get("url1").Do().Unwrap() }()
go func() { results <- client.Get("url2").Do().Unwrap() }()
go func() { results <- client.Get("url3").Do().Unwrap() }()

for i := 0; i < 3; i++ {
    resp := <-results
    // Processar resp
}

// Ou usar AsyncGet do Surf
for resp := range surf.AsyncGet(ctx, client, "url1", "url2", "url3") {
    // Processar resp
}
```

---

### 2. Error Handling

**Node.js** usa try/catch ou .catch():
```javascript
// Node.js
try {
    const response = await axios.get('url');
    console.log(response.data);
} catch (error) {
    console.error('Error:', error.message);
}

// Ou
axios.get('url')
    .then(response => console.log(response.data))
    .catch(error => console.error('Error:', error.message));
```

**Go** retorna erros explicitamente:
```go
// Go
resp := client.Get("url").Do()
if resp.IsErr() {
    fmt.Println("Error:", resp.Err())
    return
}

// Usar resposta
data := resp.Unwrap().Body.String()
fmt.Println(data)
```

**Comparação**:

| Aspecto | Node.js | Go |
|---------|---------|-----|
| Mecanismo | Exceptions (throw/catch) | Valores de retorno |
| Sintaxe | try/catch | if err != nil |
| Stacktrace | Automático | Manual (wrap errors) |
| Ignorar erro | Possível (não catch) | Visível (ignora retorno) |

---

### 3. Tipos e Interfaces

**Node.js** é dinamicamente tipado:
```javascript
// Node.js - Duck typing
function processData(data) {
    // data pode ser qualquer coisa
    if (data.name) {
        console.log(data.name);
    }
}

processData({ name: "John" });  // OK
processData("string");           // OK (sem erro, mas não faz nada)
```

**Go** é estaticamente tipado:
```go
// Go - Tipos explícitos
type Data struct {
    Name string
}

func processData(data Data) {
    fmt.Println(data.Name)
}

processData(Data{Name: "John"})  // OK
processData("string")             // ERRO DE COMPILAÇÃO!
```

---

### 4. Classes vs Structs + Methods

**Node.js** usa classes (ES6+):
```javascript
// Node.js
class HttpClient {
    constructor(baseURL) {
        this.baseURL = baseURL;
    }
    
    async get(path) {
        const response = await axios.get(this.baseURL + path);
        return response.data;
    }
}

const client = new HttpClient('https://api.example.com');
const data = await client.get('/users');
```

**Go** usa structs + methods:
```go
// Go
type HttpClient struct {
    BaseURL string
}

func NewHttpClient(baseURL string) *HttpClient {
    return &HttpClient{BaseURL: baseURL}
}

func (c *HttpClient) Get(path string) ([]byte, error) {
    resp := surf.NewClient().Get(c.BaseURL + path).Do()
    if resp.IsErr() {
        return nil, resp.Err()
    }
    defer resp.Unwrap().Body.Close()
    return resp.Unwrap().Body.Bytes().Std(), nil
}

client := NewHttpClient("https://api.example.com")
data, err := client.Get("/users")
```

---

### 5. Null/Undefined vs Nil

**Node.js**:
```javascript
// Node.js
let x = null;        // Ausência intencional de valor
let y = undefined;   // Não inicializado
let z;              // undefined

if (x == null) { }   // True para null E undefined
if (x === null) { }  // True apenas para null
```

**Go**:
```go
// Go
var x *int = nil     // Ponteiro nil
var y string         // "" (zero value, não nil)
var z []int          // nil slice

if x == nil { }      // Verificar nil
// Strings nunca são nil em Go, apenas ""
```

---

## 🔧 Padrões Comuns

### 1. Fazer Requisição HTTP

**Node.js (Axios)**:
```javascript
// GET simples
const response = await axios.get('https://api.example.com/users');
console.log(response.data);

// POST com body
const response = await axios.post('https://api.example.com/users', {
    name: 'John',
    email: 'john@example.com'
});

// Com headers
const response = await axios.get('url', {
    headers: {
        'Authorization': 'Bearer token',
        'Content-Type': 'application/json'
    }
});
```

**Go (Surf)**:
```go
// GET simples
resp := surf.NewClient().Get("https://api.example.com/users").Do()
if resp.IsErr() {
    panic(resp.Err())
}
defer resp.Unwrap().Body.Close()
fmt.Println(resp.Unwrap().Body.String())

// POST com body
resp := surf.NewClient().Post("https://api.example.com/users", map[string]any{
    "name":  "John",
    "email": "john@example.com",
}).Do()

// Com headers
resp := surf.NewClient().
    Get("url").
    SetHeader("Authorization", "Bearer token").
    SetHeader("Content-Type", "application/json").
    Do()
```

---

### 2. Configurar Cliente

**Node.js (Axios)**:
```javascript
// Cliente configurado
const client = axios.create({
    baseURL: 'https://api.example.com',
    timeout: 5000,
    headers: {
        'User-Agent': 'MyApp/1.0'
    }
});

// Interceptors (middleware)
client.interceptors.request.use(config => {
    config.headers['X-Request-Time'] = Date.now();
    return config;
});

const response = await client.get('/users');
```

**Go (Surf)**:
```go
// Cliente configurado
client := surf.NewClient().
    Builder().
    Timeout(5 * time.Second).
    SetHeader(header.USER_AGENT, "MyApp/1.0").
    With(func(req *surf.Request) error {
        req.SetHeader("X-Request-Time", time.Now().String())
        return nil
    }).
    Build()

resp := client.Get("https://api.example.com/users").Do()
```

---

### 3. Retry com Backoff

**Node.js (axios-retry)**:
```javascript
const axiosRetry = require('axios-retry');

axiosRetry(axios, {
    retries: 3,
    retryDelay: axiosRetry.exponentialDelay,
    retryCondition: (error) => {
        return error.response.status === 429 || error.response.status >= 500;
    }
});

const response = await axios.get('url');
```

**Go (Surf)**:
```go
client := surf.NewClient().
    Builder().
    Retry(3, []int{429, 500, 502, 503}, 2*time.Second).
    Build()

resp := client.Get("url").Do()
```

---

### 4. Sessions e Cookies

**Node.js (tough-cookie)**:
```javascript
const axios = require('axios');
const axiosCookieJarSupport = require('axios-cookiejar-support').wrapper;
const tough = require('tough-cookie');

axiosCookieJarSupport(axios);
const cookieJar = new tough.CookieJar();

const client = axios.create({
    jar: cookieJar,
    withCredentials: true
});

// Cookies são gerenciados automaticamente
await client.get('url1'); // Define cookies
await client.get('url2'); // Envia cookies automaticamente
```

**Go (Surf)**:
```go
client := surf.NewClient().
    Builder().
    Session(). // Gerenciamento automático de cookies
    Build()

// Cookies são gerenciados automaticamente
client.Get("url1").Do() // Define cookies
client.Get("url2").Do() // Envia cookies automaticamente
```

---

### 5. Impersonação de Navegador

**Node.js (Puppeteer)**:
```javascript
const puppeteer = require('puppeteer');

const browser = await puppeteer.launch();
const page = await browser.newPage();

// Define user-agent
await page.setUserAgent('Mozilla/5.0 ...');

// Faz requisição
await page.goto('https://example.com');
const content = await page.content();

await browser.close();
```

**Go (Surf)**:
```go
// Muito mais simples e eficiente!
client := surf.NewClient().
    Builder().
    Impersonate().Chrome().Windows(). // Simula Chrome no Windows
    Build()

// Faz requisição com fingerprint completo
resp := client.Get("https://example.com").Do()
// TLS, HTTP/2, Headers, tudo configurado automaticamente!
```

---

## 📚 Recursos e Métodos

### HTTP Methods

| Método | Node.js (Axios) | Go (Surf) |
|--------|----------------|-----------|
| GET | `axios.get(url)` | `client.Get(url).Do()` |
| POST | `axios.post(url, data)` | `client.Post(url, data).Do()` |
| PUT | `axios.put(url, data)` | `client.Put(url, data).Do()` |
| PATCH | `axios.patch(url, data)` | `client.Patch(url, data).Do()` |
| DELETE | `axios.delete(url)` | `client.Delete(url).Do()` |
| HEAD | `axios.head(url)` | `client.Head(url).Do()` |

### Response Object

| Propriedade | Node.js (Axios) | Go (Surf) |
|-------------|----------------|-----------|
| Status Code | `response.status` | `resp.Unwrap().StatusCode.Int()` |
| Headers | `response.headers` | `resp.Unwrap().Headers` |
| Body | `response.data` | `resp.Unwrap().Body.String()` |
| Cookies | Via jar | `resp.Unwrap().Cookies` |

---

## 🚀 Funcionalidades Exclusivas do Surf

Coisas que Surf faz que Node.js/Axios precisariam de bibliotecas extras:

### 1. JA3/JA4 TLS Fingerprinting

**Node.js**: Não há suporte nativo, precisa de ferramentas externas

**Surf**:
```go
client := surf.NewClient().
    Builder().
    JA().Chrome142().  // TLS fingerprint do Chrome 142
    Build()
```

### 2. HTTP/3 com QUIC Fingerprinting

**Node.js**: Suporte experimental limitado

**Surf**:
```go
client := surf.NewClient().
    Builder().
    Impersonate().Chrome(). // Ativa HTTP/3 com fingerprint correto
    Build()
```

### 3. Ordered Headers

**Node.js**: Headers não mantêm ordem (objeto JavaScript)

**Surf**:
```go
// Headers em ordem específica (importante para fingerprinting)
client := surf.NewClient().
    Builder().
    SetHeaders(orderedHeaders). // g.MapOrd mantém ordem
    Build()
```

### 4. Conversão para Standard Library

**Node.js**: Não aplicável

**Surf**:
```go
// Converter para usar com qualquer biblioteca Go
surfClient := surf.NewClient().
    Builder().
    Impersonate().Chrome().
    Build()

stdClient := surfClient.Std() // Retorna *http.Client padrão

// Usar com AWS SDK, Google Cloud, etc
awsConfig := aws.Config{HTTPClient: stdClient}
```

---

## 🎓 Principais Diferenças de Mindset

### 1. Exceptions vs Error Values

**Node.js**: "Try e se der erro, catch"
```javascript
try {
    await riskyOperation();
} catch (err) {
    // Tratar erro
}
```

**Go**: "Sempre verificar erro explicitamente"
```go
result, err := riskyOperation()
if err != nil {
    // Tratar erro
}
// Usar result
```

### 2. Callbacks vs Channels

**Node.js**: Callbacks, Promises, async/await
```javascript
doSomething((err, result) => {
    if (err) return handleError(err);
    // Usar result
});
```

**Go**: Channels para comunicação
```go
results := make(chan string)
go func() {
    results <- doSomething()
}()
result := <-results
```

### 3. Mutabilidade vs Imutabilidade

**Node.js**: Tudo é mutável por padrão
```javascript
const obj = { x: 1 };
obj.x = 2;  // OK mesmo com const
```

**Go**: Controle explícito
```go
type Obj struct { X int }

// Receber ponteiro permite mutação
func mutate(o *Obj) { o.X = 2 }

// Receber valor não permite
func noMutate(o Obj) { o.X = 2 } // Não afeta original
```

---

## 💡 Dicas para Desenvolvedores Node.js

1. **Pense em tipos**: Go é estaticamente tipado - declare tipos explicitamente
2. **Sempre trate erros**: `if err != nil` é seu novo amigo
3. **Use defer**: É como `finally`, mas melhor
4. **Goroutines são baratas**: Não tema criar muitas (mas use com cuidado)
5. **Nil não é undefined**: Apenas ponteiros, slices, maps podem ser nil
6. **Sem this**: Métodos recebem receiver explicitamente
7. **Capitalize exports**: `MyFunc` é público, `myFunc` é privado

---

## 📖 Exemplos Lado a Lado

### Exemplo Completo: Buscar Usuários

**Node.js**:
```javascript
const axios = require('axios');

async function fetchUsers() {
    try {
        const response = await axios.get('https://api.example.com/users', {
            headers: {
                'Authorization': 'Bearer token123'
            },
            timeout: 5000
        });
        
        return response.data;
    } catch (error) {
        if (error.response) {
            console.error('Server error:', error.response.status);
        } else if (error.request) {
            console.error('Network error');
        } else {
            console.error('Error:', error.message);
        }
        throw error;
    }
}

// Usar
fetchUsers()
    .then(users => console.log(users))
    .catch(err => console.error('Failed:', err));
```

**Go (Surf)**:
```go
package main

import (
    "fmt"
    "time"
    
    "github.com/enetx/surf"
    "github.com/enetx/surf/header"
)

func fetchUsers() (string, error) {
    client := surf.NewClient().
        Builder().
        Timeout(5 * time.Second).
        Build()
    
    resp := client.
        Get("https://api.example.com/users").
        SetHeader(header.AUTHORIZATION, "Bearer token123").
        Do()
    
    if resp.IsErr() {
        return "", resp.Err()
    }
    defer resp.Unwrap().Body.Close()
    
    return resp.Unwrap().Body.String().Std(), nil
}

func main() {
    users, err := fetchUsers()
    if err != nil {
        fmt.Println("Failed:", err)
        return
    }
    
    fmt.Println(users)
}
```

---

## 🔗 Recursos Adicionais

- [Go by Example](https://gobyexample.com/)
- [Effective Go](https://go.dev/doc/effective_go)
- [Go Tour](https://go.dev/tour/)
- [Surf Documentation](../README.md)

---

**Nota**: Go não é JavaScript! Não tente escrever JavaScript em Go. Aprenda os idioms de Go e você verá que é uma linguagem poderosa e elegante.
