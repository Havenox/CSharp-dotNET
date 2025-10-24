# 🔹 ETAPA 7 — Segurança e Performance

[💬 **Chat** 💬](https://chatgpt.com/share/68fb3b0c-77e4-800e-90de-5e1fc871749f)

> **Objetivo:** Aprimorar a robustez da aplicação, aumentando sua segurança e eficiência com recursos nativos do .NET 8 e boas práticas de backend profissional.

---

## ✅ Pré‑requisitos

* Projeto Web API .NET 8 funcional (com controllers).
* Noções de DTOs, EF Core e Swagger.
* Postman/Insomnia instalado para testes.

---

## 📦 Setup base para a aula

1. Garanta que você está no **.NET 8**:

   ```bash
   dotnet --version
   ```
2. Crie/abra seu projeto Web API:

   ```bash
   dotnet new webapi -n SegurancaPerfApi
   cd SegurancaPerfApi
   ```
3. Deixe o Swagger ativo em **Development** e **Production** (apenas para fins didáticos nesta etapa):

   ```csharp
   // Program.cs (resumo)
   var builder = WebApplication.CreateBuilder(args);
   builder.Services.AddControllers();
   builder.Services.AddEndpointsApiExplorer();
   builder.Services.AddSwaggerGen();
   var app = builder.Build();
   app.UseSwagger();
   app.UseSwaggerUI();
   app.MapControllers();
   app.Run();
   ```

> **Observação:** Em produção real, pode-se restringir o Swagger.

---

# 🧩 Passo 1 — Rate Limiting (limite de requisições)

### Por que importa?

* Protege contra abuso (scripts, DDoS de baixo volume), controla custo e prioriza usuários legítimos.

### Conceitos‑chave

* **Políticas** de limitação (Fixed Window, Sliding Window, Token Bucket, Concurrency).
* **Particionamento**: limitar por **usuário**, **IP**, **rota** ou **chave de API**.
* Retorno padrão: **HTTP 429 Too Many Requests**.

### Implementação mínima (Fixed Window global)

```csharp
// Program.cs
using System.Threading.RateLimiting;

builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;

    // Política default: 5 req a cada 10 segundos
    options.AddFixedWindowLimiter("default", o =>
    {
        o.Window = TimeSpan.FromSeconds(10);
        o.PermitLimit = 5;
        o.QueueProcessingOrder = QueueProcessingOrder.OldestFirst;
        o.QueueLimit = 2; // até 2 entram em fila
    });
});

var app = builder.Build();
app.UseRateLimiter();
```

### Política por endpoint (ex.: login mais restrito)

```csharp
// Program.cs (após AddRateLimiter)
builder.Services.AddRateLimiter(options =>
{
    options.AddFixedWindowLimiter("default", o =>
    {
        o.Window = TimeSpan.FromSeconds(10);
        o.PermitLimit = 5;
        o.QueueLimit = 2;
    });

    // Login: 3 req/1 min
    options.AddFixedWindowLimiter("login", o =>
    {
        o.Window = TimeSpan.FromMinutes(1);
        o.PermitLimit = 3;
        o.QueueLimit = 0;
    });
});

var app = builder.Build();
app.UseRateLimiter();
```

No controller:

```csharp
using Microsoft.AspNetCore.RateLimiting;

[ApiController]
[Route("api/[controller]")]
public class AuthController : ControllerBase
{
    [HttpPost("login")]
    [EnableRateLimiting("login")]
    public IActionResult Login([FromBody] LoginDto input)
    {
        // ... autenticação
        return Ok(new { token = "..." });
    }
}
```

### Particionamento por usuário/IP (avançado)

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(context =>
    {
        // Tenta por usuário autenticado, senão IP remoto
        var key = context.User?.Identity?.IsAuthenticated == true
            ? context.User.Identity!.Name!
            : context.Connection.RemoteIpAddress?.ToString() ?? "anon";

        return RateLimitPartition.GetFixedWindowLimiter(
            partitionKey: key,
            factory: _ => new FixedWindowRateLimiterOptions
            {
                Window = TimeSpan.FromSeconds(10),
                PermitLimit = 10,
                QueueLimit = 2
            });
    });
});
```

### Testes rápidos

* **Postman/Insomnia**: envie 6–8 requisições seguidas e verifique `429`.
* **Curl:**

  ```bash
  for i in {1..8}; do curl -i http://localhost:5000/api/auth/login; done
  ```

### Erros comuns

* Não habilitar `app.UseRateLimiter()`.
* Aplicar política muito agressiva em rotas internas (quebras aleatórias).

---

# 🧩 Passo 2 — Validação de dados e ModelState

### Por que importa?

* Evita dados inválidos entrando no domínio (primeira linha de defesa).

### Conceitos‑chave

* `[ApiController]` ativa **validação automática** e retorna **400** com **ProblemDetails**.
* Anotações em DTOs via `System.ComponentModel.DataAnnotations`.

### DTO com validações

```csharp
public record CriarPostDto(
    [property: Required(ErrorMessage = "Título é obrigatório")]
    [property: StringLength(120, ErrorMessage = "Título até 120 caracteres")]
    string Titulo,

    [property: Required(ErrorMessage = "Conteúdo é obrigatório")]
    [property: StringLength(5000, ErrorMessage = "Conteúdo até 5000 caracteres")]
    string Conteudo,

    [property: Required]
    [property: EmailAddress(ErrorMessage = "E-mail inválido")]
    string AutorEmail
);
```

### Controller com `[ApiController]`

```csharp
[ApiController]
[Route("api/[controller]")]
public class PostsController : ControllerBase
{
    [HttpPost]
    public IActionResult Criar([FromBody] CriarPostDto dto)
    {
        // Se DTO inválido, 400 é retornado automaticamente
        return CreatedAtAction(nameof(BuscarPorId), new { id = 1 }, dto);
    }

    [HttpGet("{id:int}")]
    public IActionResult BuscarPorId(int id) => Ok(new { id });
}
```

### Customizando a resposta de validação (opcional)

```csharp
builder.Services.AddControllers().ConfigureApiBehaviorOptions(options =>
{
    options.InvalidModelStateResponseFactory = context =>
    {
        var errors = context.ModelState
            .Where(ms => ms.Value?.Errors.Count > 0)
            .ToDictionary(k => k.Key, v => v.Value!.Errors.Select(e => e.ErrorMessage));
        return new BadRequestObjectResult(new { message = "Dados inválidos", errors });
    };
});
```

### Testes

* Envie payloads faltando `Titulo`/`Conteudo` e verifique `400` + mensagens.

---

# 🧩 Passo 3 — HTTPS e HSTS

### Por que importa?

* Criptografa tráfego, evita sniffing e ataques Man‑in‑the‑Middle.
* **HSTS** força o navegador a sempre usar **HTTPS**.

### Configuração básica

```csharp
var app = builder.Build();
app.UseHttpsRedirection();
app.UseHsts(); // ideal apenas em produção
```

* **launchSettings.json**: garanta a porta HTTPS (ex.: `7043`).

### Boas práticas

* Ativar HSTS **somente em Produção** (em Dev pode atrapalhar testes em HTTP).
* Em produção, use **reverse proxy** (Nginx/Traefik) com TLS válido (Let’s Encrypt).

### Testes

* Acessar `http://` → deve redirecionar para `https://`.

---

# 🧩 Passo 4 — Cache em memória (IMemoryCache)

### Por que importa?

* Reduz custo de I/O e CPU em leituras frequentes, melhorando latência.

### Registro e uso básico

```csharp
builder.Services.AddMemoryCache();

public class PostService
{
    private readonly IMemoryCache _cache;
    private readonly AppDbContext _ctx;
    public PostService(IMemoryCache cache, AppDbContext ctx)
    {
        _cache = cache; _ctx = ctx;
    }

    public async Task<IEnumerable<Post>> ListarAsync(int page, int pageSize)
    {
        var key = $"posts:p{page}:s{pageSize}";
        if (!_cache.TryGetValue(key, out IEnumerable<Post>? dados))
        {
            dados = await _ctx.Posts
                .OrderByDescending(p => p.Id)
                .Skip((page - 1) * pageSize)
                .Take(pageSize)
                .ToListAsync();

            _cache.Set(key, dados, new MemoryCacheEntryOptions
            {
                AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5),
                Size = dados.Count() // habilite size limit se usar .Size
            });
        }
        return dados!;
    }
}
```

### Dicas de invalidação

* **Após criar/editar/excluir**, remova chaves afetadas:

```csharp
_cache.Remove($"posts:p{page}:s{pageSize}"); // ou use prefixos/etiquetas
```

* Use **Absolute** + **Sliding Expiration** para equilibrar frescor e desempenho.
* Inclua **filtros** (ex.: `autor`, `query`) na chave do cache.

### Erros comuns

* Cachear **para sempre** (stale data).
* Não invalidar ao alterar dados.

---

# 🧩 Passo 5 — Headers de segurança (CSP, X‑Frame‑Options etc.)

### Por que importa?

* Eleva a segurança no **contexto do navegador** (XSS, clickjacking, MIME sniffing).

### Middleware simples de headers

```csharp
app.Use(async (context, next) =>
{
    context.Response.Headers["X-Content-Type-Options"] = "nosniff";
    context.Response.Headers["X-Frame-Options"] = "DENY"; // ou use frame-ancestors na CSP
    context.Response.Headers["Referrer-Policy"] = "no-referrer";
    context.Response.Headers["Content-Security-Policy"] =
        "default-src 'self'; img-src 'self' data:; script-src 'self'; style-src 'self' 'unsafe-inline'";
    await next();
});
```

### Notas importantes

* **CSP** é poderosa: ajuste de acordo com seu frontend (evite `unsafe-inline`).
* `X-Frame-Options` é legado; preferir `frame-ancestors` na **CSP**.
* Esses headers protegem **frontends** e UIs; para APIs puras, o impacto é menor, mas ainda válido.

### Testes

* Navegador → DevTools → **Network** → verifique os headers nas respostas.

---

# 🧪 Mini‑projeto — API de Posts com segurança e performance

## Descrição

Construir uma API completa de posts com **rate limiting**, **validação**, **HTTPS/HSTS**, **cache** e **headers de segurança**.

## Requisitos

1. **CRUD de Post**: `Id`, `Titulo`, `Conteudo`, `AutorEmail`.
2. **Rate limiting global**: máx. **5 req/10s** (fila até 2).
3. **Validação**: `[Required]`, `[StringLength]`, `[EmailAddress]` nos DTOs.
4. **HTTPS + HSTS** habilitados.
5. **Cache** para `GET /api/posts?page=&pageSize=`.
6. **Headers de segurança** aplicados via middleware.

## Passo a passo sugerido

1. Criar entidade `Post` e DTOs (`CriarPostDto`, `PostReadDto`).
2. Implementar `PostsController` com `GET/POST/PUT/DELETE`.
3. Adicionar **validação** via `[ApiController]` + `DataAnnotations`.
4. Ligar o **RateLimiter** (default + política para login se tiver).
5. Ligar **HTTPS/HSTS**.
6. Implementar **IMemoryCache** no serviço de listagem (+ invalidação após mudanças).
7. Aplicar **headers de segurança**.
8. Documentar tudo no **Swagger**.

## Critérios de aceite (checklist)

* [ ] `429` retornado quando o limite é excedido.
* [ ] `400` com mensagens claras quando DTO inválido.
* [ ] Redirecionamento para HTTPS funcionando.
* [ ] Listagem com cache reduzindo hits ao banco.
* [ ] Headers de segurança presentes em todas as respostas.

## Desafios (opcionais)

* Adicionar **ETag**/`If-None-Match` na listagem para economia de banda.
* Adotar **Sliding Window** ou **Token Bucket** no rate limit.
* Criar **particionamento** por usuário (claim) ao invés de IP.
* Expor métricas de cache/hits via **logging estruturado** (Serilog).

---

## 🧰 Snippets úteis

### Modelo `Post`

```csharp
public class Post
{
    public int Id { get; set; }
    public string Titulo { get; set; } = string.Empty;
    public string Conteudo { get; set; } = string.Empty;
    public string AutorEmail { get; set; } = string.Empty;
}
```

### DTOs

```csharp
public record PostReadDto(int Id, string Titulo, string Conteudo, string AutorEmail);

public record AtualizarPostDto(
    [property: Required]
    [property: StringLength(120)]
    string Titulo,

    [property: Required]
    [property: StringLength(5000)]
    string Conteudo
);
```

### Controller base (exemplo resumido)

```csharp
[ApiController]
[Route("api/[controller]")]
public class PostsController : ControllerBase
{
    private static readonly List<Post> _posts = new();

    [HttpGet]
    public ActionResult<IEnumerable<PostReadDto>> Listar([FromQuery] int page = 1, [FromQuery] int pageSize = 10)
    {
        var data = _posts
            .OrderByDescending(p => p.Id)
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .Select(p => new PostReadDto(p.Id, p.Titulo, p.Conteudo, p.AutorEmail));
        return Ok(data);
    }

    [HttpGet("{id:int}")]
    public ActionResult<PostReadDto> Get(int id)
    {
        var p = _posts.FirstOrDefault(x => x.Id == id);
        if (p is null) return NotFound();
        return Ok(new PostReadDto(p.Id, p.Titulo, p.Conteudo, p.AutorEmail));
    }

    [HttpPost]
    public IActionResult Criar([FromBody] CriarPostDto dto)
    {
        var novo = new Post
        {
            Id = _posts.Count == 0 ? 1 : _posts.Max(x => x.Id) + 1,
            Titulo = dto.Titulo,
            Conteudo = dto.Conteudo,
            AutorEmail = dto.AutorEmail
        };
        _posts.Add(novo);
        return CreatedAtAction(nameof(Get), new { id = novo.Id }, new PostReadDto(novo.Id, novo.Titulo, novo.Conteudo, novo.AutorEmail));
    }

    [HttpPut("{id:int}")]
    public IActionResult Atualizar(int id, [FromBody] AtualizarPostDto dto)
    {
        var p = _posts.FirstOrDefault(x => x.Id == id);
        if (p is null) return NotFound();
        p.Titulo = dto.Titulo;
        p.Conteudo = dto.Conteudo;
        return NoContent();
    }

    [HttpDelete("{id:int}")]
    public IActionResult Remover(int id)
    {
        var p = _posts.FirstOrDefault(x => x.Id == id);
        if (p is null) return NotFound();
        _posts.Remove(p);
        return NoContent();
    }
}
```

---

## 📚 Encerramento

* Você adicionou **limites de requisição**, **validação forte**, **HTTPS/HSTS**, **cache** e **headers de segurança**.
* Esses pilares aumentam a **resiliência**, **segurança** e **performance** do seu backend.

> **Próximo passo:** integrar logs estruturados (Serilog) e métricas, e partir para **Integrações e Serviços** (ETAPA 8) — caso ainda não tenha feito.
