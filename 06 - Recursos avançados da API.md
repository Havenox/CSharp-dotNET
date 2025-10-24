# 🔹 ETAPA 6 — Recursos avançados da API (Aulas completas)

[💬 **Chat** 💬](https://chatgpt.com/share/68fb3af3-cba4-800e-8e80-bf57a17526de)

> **Objetivo da etapa**: preparar o backend para uso real com paginação, filtros e ordenação, CORS, tratamento global de exceções, logs estruturados e documentação com Swagger. Ao fim, você entrega uma **API de Catálogo de Filmes** pronta para rodar em produção.

---

## 📦 Pré‑requisitos e setup rápido

* Projeto Web API (.NET 8+) criado (ex.: `dotnet new webapi -n Filmes.Api`).
* EF Core configurado (ver etapas anteriores).
* Pacotes que usaremos nesta etapa:

  ```bash
  dotnet add package Serilog.AspNetCore
  dotnet add package Serilog.Sinks.Console
  dotnet add package Serilog.Sinks.File
  dotnet add package Swashbuckle.AspNetCore
  ```

---

## 🧩 Passo 1 — Paginação (page, pageSize)

### 🎓 O que você vai construir

Uma resposta padronizada com `items` + metadados (`page`, `pageSize`, `totalItems`, `totalPages`) para qualquer listagem.

### 🧠 Conceitos‑chave

* **Paginar** evita trazer milhares de registros de uma vez.
* **Metadados** retornados ajudam o frontend a montar paginação navegável.

### 🛠️ Implementação passo a passo

1. **Crie um tipo de retorno genérico** `PagedResult<T>`:

```csharp
public sealed class PagedResult<T>
{
    public IReadOnlyList<T> Items { get; init; } = Array.Empty<T>();
    public int Page { get; init; }
    public int PageSize { get; init; }
    public long TotalItems { get; init; }
    public int TotalPages => (int)Math.Ceiling((double)TotalItems / PageSize);
}
```

2. **Crie um helper de paginação** como extensão LINQ:

```csharp
public static class QueryablePagingExtensions
{
    public static async Task<PagedResult<T>> ToPagedResultAsync<T>(
        this IQueryable<T> query, int page, int pageSize, CancellationToken ct = default)
    {
        page = page < 1 ? 1 : page;
        pageSize = pageSize is < 1 or > 200 ? 10 : pageSize; // proteção

        var total = await query.LongCountAsync(ct);
        var items = await query
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .ToListAsync(ct);

        return new PagedResult<T>
        {
            Items = items,
            Page = page,
            PageSize = pageSize,
            TotalItems = total
        };
    }
}
```

> **Dica**: limite `pageSize` (ex.: máx. 200) para evitar abusos.

3. **Use no Controller** (ex.: `FilmesController`):

```csharp
[HttpGet]
public async Task<ActionResult<PagedResult<FilmeReadDto>>> Listar(
    [FromQuery] int page = 1,
    [FromQuery] int pageSize = 10)
{
    var query = _context.Filmes.AsNoTracking().OrderBy(f => f.Id);
    var pageResult = await query
        .Select(f => _mapper.Map<FilmeReadDto>(f))
        .ToPagedResultAsync(page, pageSize);

    return Ok(pageResult);
}
```

### ✅ Checklist de validação

* [ ] `page` e `pageSize` possuem valores padrão e limites.
* [ ] Retorno inclui metadados de paginação.
* [ ] Consulta usa `AsNoTracking()` para leitura.

### 🧪 Exercícios bônus

* Adicione links de navegação (`first`, `prev`, `next`, `last`) no payload.
* Permita `pageSize` vindo de um **AppSettings** controlado.

---

## 🧩 Passo 2 — Filtros e ordenação dinâmicos

### 🎓 O que você vai construir

Um pipeline de consulta que aplica filtros opcionais e ordenação por campo e direção.

### 🧠 Conceitos‑chave

* **Filtros opcionais**: só aplicados se a query string vier preenchida.
* **Ordenação dinâmica**: escolhida pelo cliente (`sortBy`, `sortDir`).

### 🛠️ Implementação passo a passo

1. **Defina um DTO de consulta**:

```csharp
public sealed class FilmeQuery
{
    public string? Titulo { get; init; }
    public string? Genero { get; init; }
    public int? AnoMin { get; init; }
    public int? AnoMax { get; init; }
    public double? NotaMin { get; init; }
    public string? SortBy { get; init; } = "titulo"; // titulo|ano|nota
    public string? SortDir { get; init; } = "asc";   // asc|desc
    public int Page { get; init; } = 1;
    public int PageSize { get; init; } = 10;
}
```

2. **Crie extensões de filtro**:

```csharp
public static class FilmeFilteringExtensions
{
    public static IQueryable<Filme> ApplyFilter(this IQueryable<Filme> query, FilmeQuery q)
    {
        if (!string.IsNullOrWhiteSpace(q.Titulo))
            query = query.Where(f => f.Titulo.Contains(q.Titulo));
        if (!string.IsNullOrWhiteSpace(q.Genero))
            query = query.Where(f => f.Genero == q.Genero);
        if (q.AnoMin.HasValue)
            query = query.Where(f => f.Ano >= q.AnoMin);
        if (q.AnoMax.HasValue)
            query = query.Where(f => f.Ano <= q.AnoMax);
        if (q.NotaMin.HasValue)
            query = query.Where(f => f.Nota >= q.NotaMin);
        return query;
    }

    public static IQueryable<Filme> ApplySort(this IQueryable<Filme> query, string? sortBy, string? sortDir)
    {
        var asc = string.Equals(sortDir, "asc", StringComparison.OrdinalIgnoreCase);
        return sortBy?.ToLowerInvariant() switch
        {
            "ano"  => asc ? query.OrderBy(f => f.Ano)  : query.OrderByDescending(f => f.Ano),
            "nota" => asc ? query.OrderBy(f => f.Nota) : query.OrderByDescending(f => f.Nota),
            _       => asc ? query.OrderBy(f => f.Titulo) : query.OrderByDescending(f => f.Titulo)
        };
    }
}
```

3. **Use no Controller**:

```csharp
[HttpGet("search")]
public async Task<ActionResult<PagedResult<FilmeReadDto>>> Buscar([FromQuery] FilmeQuery q)
{
    var query = _context.Filmes.AsNoTracking()
        .ApplyFilter(q)
        .ApplySort(q.SortBy, q.SortDir)
        .Select(f => _mapper.Map<FilmeReadDto>(f));

    var result = await query.ToPagedResultAsync(q.Page, q.PageSize);
    return Ok(result);
}
```

### ✅ Checklist de validação

* [ ] Filtros são opcionais e combináveis.
* [ ] Ordenação aceita apenas campos permitidos.
* [ ] Paginação aplicada **depois** dos filtros/ordenação.

### 🧪 Exercícios bônus

* Adicionar busca **full‑text** por título (ex.: `EF.Functions.Like`).
* Permitir múltiplos gêneros (`?genero=Ação&genero=Drama`).

---

## 🧩 Passo 3 — CORS (Cross‑Origin Resource Sharing)

### 🎓 O que você vai construir

Políticas de CORS para permitir que seu frontend (ex.: React em `http://localhost:5173`) consuma a API com segurança.

### 🧠 Conceitos‑chave

* Navegadores **bloqueiam** requisições cross‑origin por padrão.
* Use **políticas nomeadas** para diferentes ambientes.

### 🛠️ Implementação passo a passo

1. **Defina políticas no `Program.cs`**:

```csharp
const string FrontendDev = "FrontendDev";

builder.Services.AddCors(options =>
{
    options.AddPolicy(FrontendDev, policy =>
        policy.WithOrigins("http://localhost:5173")
              .AllowAnyHeader()
              .AllowAnyMethod());
    // Política ampla (cautela):
    options.AddPolicy("AllowAll", p => p.AllowAnyOrigin().AllowAnyHeader().AllowAnyMethod());
});
```

2. **Ative no pipeline** (antes de `MapControllers`):

```csharp
app.UseCors(FrontendDev);
```

3. **Teste** com o seu app React chamando a API. Se precisar liberar credenciais/cookies, use `.AllowCredentials()` e configure os headers.

### ✅ Checklist de validação

* [ ] Política restrita a domínios confiáveis em produção.
* [ ] `UseCors` executa antes dos endpoints.

### 🧪 Exercícios bônus

* Criar política separada para **produção** lendo domínios de `appsettings.json`.

---

## 🧩 Passo 4 — Tratamento global de exceções

### 🎓 O que você vai construir

Uma resposta de erro **padrão** com `ProblemDetails` para qualquer exceção não tratada, sem vazar stack trace.

### 🧠 Conceitos‑chave

* Erros centralizados deixam as respostas consistentes.
* `ProblemDetails` segue especificação RFC 7807.

### 🛠️ Implementação passo a passo

**Opção A — Endpoint `/error` usando `UseExceptionHandler`**

```csharp
app.UseExceptionHandler(appErr =>
{
    appErr.Run(async context =>
    {
        context.Response.ContentType = "application/problem+json";
        var feature = context.Features.Get<IExceptionHandlerFeature>();
        var ex = feature?.Error;

        var problem = new ProblemDetails
        {
            Title = "Erro interno",
            Detail = ex?.Message,
            Status = StatusCodes.Status500InternalServerError,
            Instance = context.Request.Path
        };
        await context.Response.WriteAsJsonAsync(problem);
    });
});
```

**Opção B — Middleware customizado**

```csharp
public sealed class ExceptionHandlingMiddleware : IMiddleware
{
    private readonly ILogger<ExceptionHandlingMiddleware> _logger;
    public ExceptionHandlingMiddleware(ILogger<ExceptionHandlingMiddleware> logger) => _logger = logger;

    public async Task InvokeAsync(HttpContext context, RequestDelegate next)
    {
        try
        {
            await next(context);
        }
        catch (ValidationException ex)
        {
            _logger.LogWarning(ex, "Erro de validação");
            context.Response.StatusCode = StatusCodes.Status400BadRequest;
            await context.Response.WriteAsJsonAsync(new ProblemDetails
            {
                Title = "Dados inválidos",
                Detail = ex.Message,
                Status = 400,
                Instance = context.Request.Path
            });
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Erro inesperado");
            context.Response.StatusCode = StatusCodes.Status500InternalServerError;
            await context.Response.WriteAsJsonAsync(new ProblemDetails
            {
                Title = "Erro interno",
                Detail = "Ocorreu um erro inesperado.",
                Status = 500,
                Instance = context.Request.Path
            });
        }
    }
}
```

**Registro no `Program.cs`**:

```csharp
builder.Services.AddTransient<ExceptionHandlingMiddleware>();
app.UseMiddleware<ExceptionHandlingMiddleware>();
```

### ✅ Checklist de validação

* [ ] Nenhum stack trace é retornado ao cliente em produção.
* [ ] Todos os erros retornam `application/problem+json`.

### 🧪 Exercícios bônus

* Mapear exceções de domínio → 422 Unprocessable Entity.
* Adicionar um `TraceId` no `ProblemDetails` para correlação com logs.

---

## 🧩 Passo 5 — Logs com Serilog

### 🎓 O que você vai construir

Logs **estruturados** em console e arquivo, com contexto por request (correlação) e níveis apropriados.

### 🧠 Conceitos‑chave

* Log estruturado = chave/valor analisável (ótimo para observabilidade).
* Níveis: `Verbose` < `Debug` < `Information` < `Warning` < `Error` < `Fatal`.

### 🛠️ Implementação passo a passo

1. **Bootstrap do Serilog no `Program.cs`** (topo do arquivo):

```csharp
using Serilog;

Log.Logger = new LoggerConfiguration()
    .Enrich.FromLogContext()
    .WriteTo.Console()
    .WriteTo.File("logs/log.txt", rollingInterval: RollingInterval.Day)
    .CreateLogger();

var builder = WebApplication.CreateBuilder(args);
builder.Host.UseSerilog();
```

2. **Logue por request** (middleware simples):

```csharp
app.Use(async (ctx, next) =>
{
    using (Serilog.Context.LogContext.PushProperty("Path", ctx.Request.Path))
    using (Serilog.Context.LogContext.PushProperty("Method", ctx.Request.Method))
    {
        await next();
    }
});
```

3. **Logs de negócio** (ex.: no Service):

```csharp
_logger.LogInformation("Criando filme {Titulo} ({Ano})", dto.Titulo, dto.Ano);
```

> **Dica**: Para ambientes cloud, considere `Serilog.Sinks.Seq` ou `Application Insights`.

### ✅ Checklist de validação

* [ ] Pasta `logs/` criada e arquivos girando por dia.
* [ ] Mensagens com propriedades estruturadas (`{Titulo}`, `{Ano}`).

### 🧪 Exercícios bônus

* Adicionar `RequestId`/`CorrelationId` (ex.: header `X-Correlation-Id`).

---

## 🧩 Passo 6 — Documentação com Swagger

### 🎓 O que você vai construir

Documentação OpenAPI com Swagger UI, título/descrição, e suporte a **JWT** para testar endpoints protegidos.

### 🧠 Conceitos‑chave

* Swagger facilita consumo e testes de endpoints.
* Definições de segurança permitem enviar `Bearer token` pela UI.

### 🛠️ Implementação passo a passo

1. **Ative Swagger**:

```csharp
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1", new Microsoft.OpenApi.Models.OpenApiInfo
    {
        Title = "Catálogo de Filmes API",
        Version = "v1",
        Description = "API para gerenciamento e pesquisa de filmes"
    });

    // JWT
    options.AddSecurityDefinition("Bearer", new Microsoft.OpenApi.Models.OpenApiSecurityScheme
    {
        Name = "Authorization",
        Type = Microsoft.OpenApi.Models.SecuritySchemeType.ApiKey,
        Scheme = "Bearer",
        BearerFormat = "JWT",
        In = Microsoft.OpenApi.Models.ParameterLocation.Header,
        Description = "Insira 'Bearer {seu token}'"
    });
    options.AddSecurityRequirement(new Microsoft.OpenApi.Models.OpenApiSecurityRequirement
    {
        {
            new Microsoft.OpenApi.Models.OpenApiSecurityScheme
            {
                Reference = new Microsoft.OpenApi.Models.OpenApiReference
                {
                    Type = Microsoft.OpenApi.Models.ReferenceType.SecurityScheme,
                    Id = "Bearer"
                }
            },
            Array.Empty<string>()
        }
    });
});

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}
else
{
    // Em produção, você pode manter Swagger com auth ou expor somente internamente
    app.UseSwagger();
    app.UseSwaggerUI();
}
```

2. **Anote os DTOs e endpoints** com comentários XML (opcional, melhora a doc):

* Habilite comentários XML no `.csproj` e adicione `IncludeXmlComments` no Swagger.

### ✅ Checklist de validação

* [ ] UI disponível em `/swagger`.
* [ ] Botão **Authorize** aparece quando JWT configurado.

### 🧪 Exercícios bônus

* Separar documentação por **versões** (`v1`, `v2`).
* Adicionar exemplos de requisição/resposta (Swagger `Examples`).

---

# 🎬 Mini‑projeto da etapa — API de Catálogo de Filmes

## 🎯 Descrição

Uma API real com **CRUD de filmes** usando EF Core, além de **paginação, filtros, CORS, logs, tratamento global de exceções** e **documentação Swagger**.

## 🧱 Modelo de dados

```csharp
public class Filme
{
    public int Id { get; set; }
    public string Titulo { get; set; } = string.Empty;
    public string Genero { get; set; } = string.Empty; // ex.: Ação, Drama, Comédia
    public int Ano { get; set; }
    public double Nota { get; set; } // 0..10
}
```

### DTOs

```csharp
public record FilmeCreateDto(string Titulo, string Genero, int Ano, double Nota);
public record FilmeReadDto(int Id, string Titulo, string Genero, int Ano, double Nota);
public record FilmeUpdateDto(string Titulo, string Genero, int Ano, double Nota);
```

### Profile AutoMapper

```csharp
public sealed class FilmeProfile : Profile
{
    public FilmeProfile()
    {
        CreateMap<Filme, FilmeReadDto>();
        CreateMap<FilmeCreateDto, Filme>();
        CreateMap<FilmeUpdateDto, Filme>();
    }
}
```

## 🧭 Endpoints

```csharp
[ApiController]
[Route("api/[controller]")]
public class FilmesController : ControllerBase
{
    private readonly AppDbContext _context;
    private readonly IMapper _mapper;

    public FilmesController(AppDbContext context, IMapper mapper)
    {
        _context = context;
        _mapper = mapper;
    }

    [HttpGet]
    public async Task<ActionResult<PagedResult<FilmeReadDto>>> Get([FromQuery] int page = 1, [FromQuery] int pageSize = 10)
    {
        var result = await _context.Filmes.AsNoTracking()
            .OrderBy(f => f.Id)
            .Select(f => _mapper.Map<FilmeReadDto>(f))
            .ToPagedResultAsync(page, pageSize);
        return Ok(result);
    }

    [HttpGet("search")]
    public async Task<ActionResult<PagedResult<FilmeReadDto>>> Search([FromQuery] FilmeQuery q)
    {
        var query = _context.Filmes.AsNoTracking()
            .ApplyFilter(q)
            .ApplySort(q.SortBy, q.SortDir)
            .Select(f => _mapper.Map<FilmeReadDto>(f));

        var result = await query.ToPagedResultAsync(q.Page, q.PageSize);
        return Ok(result);
    }

    [HttpGet("{id:int}")]
    public async Task<ActionResult<FilmeReadDto>> GetById(int id)
    {
        var filme = await _context.Filmes.FindAsync(id);
        if (filme is null) return NotFound(new { message = "Filme não encontrado" });
        return Ok(_mapper.Map<FilmeReadDto>(filme));
    }

    [HttpPost]
    public async Task<ActionResult<FilmeReadDto>> Create([FromBody] FilmeCreateDto dto)
    {
        var filme = _mapper.Map<Filme>(dto);
        _context.Filmes.Add(filme);
        await _context.SaveChangesAsync();
        var read = _mapper.Map<FilmeReadDto>(filme);
        return CreatedAtAction(nameof(GetById), new { id = filme.Id }, read);
    }

    [HttpPut("{id:int}")]
    public async Task<IActionResult> Update(int id, [FromBody] FilmeUpdateDto dto)
    {
        var filme = await _context.Filmes.FindAsync(id);
        if (filme is null) return NotFound(new { message = "Filme não encontrado" });
        _mapper.Map(dto, filme);
        await _context.SaveChangesAsync();
        return NoContent();
    }

    [HttpDelete("{id:int}")]
    public async Task<IActionResult> Delete(int id)
    {
        var filme = await _context.Filmes.FindAsync(id);
        if (filme is null) return NotFound(new { message = "Filme não encontrado" });
        _context.Remove(filme);
        await _context.SaveChangesAsync();
        return NoContent();
    }
}
```

## 🧪 Testes manuais sugeridos (Postman/Swagger)

* `POST /api/filmes` com um corpo válido → retorna `201` + `Location` + JSON do filme.
* `GET /api/filmes?page=1&pageSize=5` → retorna metadados corretos.
* `GET /api/filmes/search?genero=Drama&notaMin=8&sortBy=nota&sortDir=desc&page=1&pageSize=3` → aplica todos os critérios.
* `PUT /api/filmes/{id}` → retorna `204` e persiste alteração.
* `DELETE /api/filmes/{id}` → retorna `204`.

## 🔐 CORS

* Política `FrontendDev` para `http://localhost:5173` aplicada no pipeline.

## 🚨 Tratamento global de exceções

* Middleware ativo retornando `ProblemDetails` com `title`, `detail`, `status`, `instance`.

## 🧾 Logs (Serilog)

* Console e `logs/log.txt` com rotação diária.
* Propriedades estruturadas nos logs de negócio.

## 📜 Swagger

* UI ativa em `/swagger` com **Authorize** (se JWT estiver configurado).
* Título, versão e descrição exibidos.

---

## 🧰 Apêndice — Dicas, armadilhas e boas práticas

* **Valide `page` e `pageSize`**: nunca confie em valores do cliente.
* **Ordenação segura**: limite `sortBy` a campos permitidos (switch/case). Evita “injection” de nomes de propriedade.
* **`AsNoTracking()`**: preferir em leituras para performance.
* **Retornos consistentes**: sempre use `ActionResult<T>` e códigos corretos (`200`, `201`, `204`, `400`, `404`, `500`).
* **Não exponha exceções**: em produção, nunca retorne `ex.ToString()`.
* **CORS**: em produção, **não** use `AllowAnyOrigin`; configure domínios confiáveis.
* **Logs sensíveis**: nunca logue credenciais ou tokens.
* **Versione sua API**: ao evoluir contratos, comece a separar `v1`, `v2`.

---

## ✅ Conclusão da Etapa

Você implementou paginação robusta, filtros e ordenação, CORS, tratamento global de exceções, logs com Serilog e documentação Swagger — e consolidou tudo em um mini‑projeto funcional de **Catálogo de Filmes**.

> Quando fechar esta etapa, me diga **“Pronto — seguir para a Etapa 7”** que eu preparo a próxima sequência de aulas.
