# ETAPA 4 — Banco de Dados + Entity Framework Core (Aulas completas)

[💬 **Chat** 💬](https://chatgpt.com/share/68fb3a8f-5054-800e-aa00-6405250ee9e9)

> **Objetivo da etapa:** conectar seu projeto a um banco real, modelar entidades, aplicar migrations, consultar com LINQ e organizar o acesso a dados com um repositório genérico. No final, você terá uma API de Produtos persistente e pronta para evoluir.

---

## Aula 0 — Visão geral e checklist

**Ao concluir a etapa, você será capaz de:**

* Explicar o que é um ORM, o que o EF Core faz e quando usá‑lo.
* Configurar `DbContext` e `DbSet<T>` com SQL Server LocalDB.
* Criar e aplicar **migrations** de forma segura.
* Escrever consultas LINQ (filtro, projeção, include, paginação).
* Implementar um **Repositório Genérico** e injetá‑lo nos serviços/controllers.
* Entregar uma **API de Produtos** com CRUD completo + DTOs + AutoMapper.

**Checklist rápido:**

* [ ] Pacotes EF Core instalados.
* [ ] Connection string definida no `appsettings.json`.
* [ ] `AppDbContext` registrado no `Program.cs`.
* [ ] Entidades mapeadas (anotações ou Fluent API).
* [ ] Migrations criadas e aplicadas.
* [ ] Repositório genérico + Service + Controller funcionando.
* [ ] Queries LINQ com `Where`, `Select`, `Include` e paginação.

---

## Aula 1 — Instalar e configurar o Entity Framework Core

### 1.1 Conceitos (explicação simples)

* **ORM** (Object‑Relational Mapper): biblioteca que converte **objetos** C# em **linhas**/tabelas do banco e vice‑versa, gerando SQL para você.
* **EF 6** × **EF Core**: EF6 é legado (.NET Framework). **EF Core** é moderno, multiplataforma e acompanha o .NET atual.
* **DbContext**: unidade de trabalho/conexão com o banco. **DbSet<T>** representa uma tabela (coleção de entidades do tipo T).

### 1.2 Instalação (CLI)

```bash
# dentro do projeto Web API
 dotnet add package Microsoft.EntityFrameworkCore
 dotnet add package Microsoft.EntityFrameworkCore.SqlServer
 dotnet add package Microsoft.EntityFrameworkCore.Tools
 dotnet add package Microsoft.EntityFrameworkCore.Design
```

> Se usar Postgres, troque `SqlServer` por `Npgsql.EntityFrameworkCore.PostgreSQL`.

### 1.3 Connection String (`appsettings.json`)

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=LojaDB;Trusted_Connection=True;"
  }
}
```

* **LocalDB** funciona muito bem no Windows para desenvolvimento.
* Em Linux/Mac, considere um container SQL Server/Postgres (ver *Apêndice A*).

### 1.4 Registro do DbContext (`Program.cs`)

```csharp
using Microsoft.EntityFrameworkCore;

builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection"))
);
```

### 1.5 Verificação rápida

* O projeto **compila**?
* O serviço `AppDbContext` aparece no **DI** sem erros?
* Se der erro de `Design`, veja a seção **Erros comuns**.

**Exercício prático**

1. Instale os pacotes.
2. Configure a connection string.
3. Registre o `AppDbContext` e rode o projeto.

---

## Aula 2 — Criando o `DbContext` e as Entidades

### 2.1 Criando a entidade `Produto`

```csharp
namespace MinhaApi.Domain;

public class Produto
{
    public int Id { get; set; }
    public string Nome { get; set; } = string.Empty;
    public decimal Preco { get; set; }
    public int Estoque { get; set; }
}
```

> Dica: para valores monetários, use `decimal` e **configure a precisão** no mapeamento (ver 2.3/Apêndice B).

### 2.2 Criando o `AppDbContext`

```csharp
using Microsoft.EntityFrameworkCore;
using MinhaApi.Domain;

namespace MinhaApi.Infrastructure;

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<Produto> Produtos => Set<Produto>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Mapas/constraints (Fluent API) — exemplo:
        modelBuilder.Entity<Produto>(builder =>
        {
            builder.Property(p => p.Nome)
                   .HasMaxLength(100)
                   .IsRequired();

            builder.Property(p => p.Preco)
                   .HasColumnType("decimal(18,2)");
        });
    }
}
```

### 2.3 Convenções úteis

* `Id` ou `ProdutoId` → chave primária por convenção.
* `string` sem `?` é *required*; mas valide/garanta `.IsRequired()` no mapeamento.
* Use **Fluent API** para precisão de `decimal`, índices, relacionamentos, etc.

**Exercício prático**

1. Crie `Produto` e `AppDbContext`.
2. Configure `Nome` obrigatório e `Preco` com `decimal(18,2)`.

---

## Aula 3 — Migrations: criar, aplicar e versionar o esquema

### 3.1 O que é Migration?

* Um **snapshot** do seu modelo + um **script** para evoluir o banco com controle de versão.

### 3.2 Comandos essenciais

```bash
# criar a primeira migration (nome sugestivo)
 dotnet ef migrations add Inicial

# aplicar no banco apontado pela connection string
 dotnet ef database update

# reverter a última (se precisar)
 dotnet ef database update NomeDaMigrationAnterior
```

### 3.3 Onde ficam os arquivos

* Pasta `/Migrations` no projeto onde está o `DbContext`.
* Os arquivos `*.Designer.cs` e `*.cs` mostram o que será criado/alterado.

### 3.4 Boas práticas

* **Commit** as migrations junto com o código.
* Não edite migrations antigas sem necessidade.
* Em time, padronize **nomes** e **responsabilidades** de cada migration.

**Exercício prático**

1. Gere a migration `Inicial`.
2. Aplique com `database update`.
3. Confira a criação da tabela `Produtos` no banco.

---

## Aula 4 — Consultas com LINQ (filtro, projeção, include, paginação)

### 4.1 LINQ em 5 minutos

* **Where**: filtra
* **Select**: projeta
* **OrderBy**/`ThenBy`: ordena
* **FirstOrDefault**/`SingleOrDefault`: pega 1
* **Any**: existe?
* **Include**: carrega relacionamentos (eager loading)

### 4.2 Exemplos práticos (em um Service ou Repository)

```csharp
// 1) buscar todos
var todos = await _ctx.Produtos.AsNoTracking().ToListAsync();

// 2) filtro
var baratos = await _ctx.Produtos
    .Where(p => p.Preco < 50m)
    .OrderBy(p => p.Preco)
    .ToListAsync();

// 3) projeção (selecionar campos específicos)
var nomes = await _ctx.Produtos
    .Select(p => new { p.Id, p.Nome })
    .ToListAsync();

// 4) paginação básica
int page = 1, pageSize = 10;
var data = await _ctx.Produtos
    .Skip((page - 1) * pageSize)
    .Take(pageSize)
    .AsNoTracking()
    .ToListAsync();
```

### 4.3 `IQueryable` × `IEnumerable`

* `IQueryable`: monta a **árvore de expressão** e é traduzido em **SQL** no servidor.
* `IEnumerable`: já está em memória (C#). Evite filtrar **após** materializar sem necessidade.

### 4.4 Dicas de performance

* Use `AsNoTracking()` para **leituras** (evita o change tracker).
* Use **projeções** (`Select`) ao responder DTOs.
* Evite `Include` desnecessário; traga só o que precisa.

**Exercício prático**

1. Liste todos, filtre por preço, projete apenas `Id` e `Nome`.
2. Implemente paginação simples com `page`/`pageSize`.

---

## Aula 5 — Repositório Genérico (DRY + testabilidade)

### 5.1 Por que usar?

* Centraliza operações CRUD repetitivas.
* Facilita **testes** e mantém serviços focados na regra de negócio.

### 5.2 Contrato genérico

```csharp
public interface IRepository<T> where T : class
{
    Task<List<T>> GetAllAsync();
    Task<T?> GetByIdAsync(int id);
    Task<T> AddAsync(T entity);
    Task UpdateAsync(T entity);
    Task DeleteAsync(T entity);
}
```

### 5.3 Implementação base

```csharp
using Microsoft.EntityFrameworkCore;

public class Repository<T> : IRepository<T> where T : class
{
    private readonly AppDbContext _ctx;
    private readonly DbSet<T> _set;

    public Repository(AppDbContext ctx)
    {
        _ctx = ctx;
        _set = _ctx.Set<T>();
    }

    public async Task<List<T>> GetAllAsync() =>
        await _set.AsNoTracking().ToListAsync();

    public async Task<T?> GetByIdAsync(int id) =>
        await _set.FindAsync(id);

    public async Task<T> AddAsync(T entity)
    {
        _set.Add(entity);
        await _ctx.SaveChangesAsync();
        return entity;
    }

    public async Task UpdateAsync(T entity)
    {
        _ctx.Entry(entity).State = EntityState.Modified;
        await _ctx.SaveChangesAsync();
    }

    public async Task DeleteAsync(T entity)
    {
        _set.Remove(entity);
        await _ctx.SaveChangesAsync();
    }
}
```

### 5.4 Registro no DI

```csharp
builder.Services.AddScoped(typeof(IRepository<>), typeof(Repository<>));
```

### 5.5 Usando no Service/Controller

```csharp
public class ProdutoService
{
    private readonly IRepository<Produto> _repo;
    public ProdutoService(IRepository<Produto> repo) => _repo = repo;

    public Task<List<Produto>> ListarAsync() => _repo.GetAllAsync();
    public Task<Produto?> ObterAsync(int id) => _repo.GetByIdAsync(id);
    public Task<Produto> CriarAsync(Produto p) => _repo.AddAsync(p);
    public Task AtualizarAsync(Produto p) => _repo.UpdateAsync(p);
    public async Task RemoverAsync(int id)
    {
        var entidade = await _repo.GetByIdAsync(id);
        if (entidade is null) throw new KeyNotFoundException("Produto não encontrado");
        await _repo.DeleteAsync(entidade);
    }
}
```

**Exercício prático**

1. Implemente o repositório genérico.
2. Registre no DI e consuma em um `ProdutoService`.
3. Faça o CRUD completo via serviço (sem controller ainda).

---

## Aula 6 — Mini‑Projeto: API de Cadastro de Produtos

### 6.1 Especificação

* **Entidade**: `Produto { Id, Nome, Preco (decimal 18,2), Estoque }`.
* **Endpoints**

  * `GET    /api/produtos` → lista paginada (opcional: `?page=&pageSize=`)
  * `GET    /api/produtos/{id}` → detalhe
  * `POST   /api/produtos` → cria
  * `PUT    /api/produtos/{id}` → atualiza
  * `DELETE /api/produtos/{id}` → remove
* **Camadas**: Controller → Service → Repository → DbContext.
* **DTOs**: `ProdutoCreateDto`, `ProdutoReadDto`, `ProdutoUpdateDto`.
* **AutoMapper**: mapeia Entidade ⇄ DTO.

### 6.2 DTOs (exemplo)

```csharp
public record ProdutoCreateDto(string Nome, decimal Preco, int Estoque);
public record ProdutoUpdateDto(string Nome, decimal Preco, int Estoque);
public record ProdutoReadDto(int Id, string Nome, decimal Preco, int Estoque);
```

### 6.3 Perfil do AutoMapper

```csharp
using AutoMapper;
using MinhaApi.Domain;

public class ProdutoProfile : Profile
{
    public ProdutoProfile()
    {
        CreateMap<Produto, ProdutoReadDto>();
        CreateMap<ProdutoCreateDto, Produto>();
        CreateMap<ProdutoUpdateDto, Produto>();
    }
}
```

> Registre no `Program.cs`: `builder.Services.AddAutoMapper(typeof(Program));`

### 6.4 Controller (exemplo enxuto)

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProdutosController : ControllerBase
{
    private readonly ProdutoService _service;
    private readonly IMapper _mapper;
    public ProdutosController(ProdutoService service, IMapper mapper)
    {
        _service = service; _mapper = mapper;
    }

    [HttpGet]
    public async Task<ActionResult<IEnumerable<ProdutoReadDto>>> Get()
    {
        var itens = await _service.ListarAsync();
        return Ok(_mapper.Map<IEnumerable<ProdutoReadDto>>(itens));
    }

    [HttpGet("{id:int}")]
    public async Task<ActionResult<ProdutoReadDto>> GetById(int id)
    {
        var item = await _service.ObterAsync(id);
        if (item is null) return NotFound(new { message = "Produto não encontrado" });
        return Ok(_mapper.Map<ProdutoReadDto>(item));
    }

    [HttpPost]
    public async Task<ActionResult<ProdutoReadDto>> Post([FromBody] ProdutoCreateDto dto)
    {
        var entity = _mapper.Map<Produto>(dto);
        var criado = await _service.CriarAsync(entity);
        var read = _mapper.Map<ProdutoReadDto>(criado);
        return CreatedAtAction(nameof(GetById), new { id = read.Id }, read);
    }

    [HttpPut("{id:int}")]
    public async Task<IActionResult> Put(int id, [FromBody] ProdutoUpdateDto dto)
    {
        var existente = await _service.ObterAsync(id);
        if (existente is null) return NotFound(new { message = "Produto não encontrado" });
        _mapper.Map(dto, existente);
        await _service.AtualizarAsync(existente);
        return NoContent();
    }

    [HttpDelete("{id:int}")]
    public async Task<IActionResult> Delete(int id)
    {
        await _service.RemoverAsync(id);
        return NoContent();
    }
}
```

### 6.5 Critérios de aceite (o que deve funcionar)

* [ ] Criar tabela via migrations.
* [ ] CRUD completo via Swagger/Postman.
* [ ] Mensagens de erro coerentes (`404`, `400`).
* [ ] `Preco` respeita `decimal(18,2)` no banco.
* [ ] `AsNoTracking` em consultas de listagem.

### 6.6 Extensões úteis (opcional)

* **Categoria** (`Categoria 1—N Produto`) e `Include` em listagem.
* **Paginação + filtros** por nome/preço.
* **Validações** `[Required]`, `[StringLength]`, `[Range]` nos DTOs.

**Exercício prático**

1. Implemente os DTOs e o Profile do AutoMapper.
2. Crie o `ProdutosController` e teste todos os endpoints.
3. Adicione paginação simples na listagem.

---

## Apêndice A — Alternativas de banco/local

### A.1 SQL Server em Docker (Windows/Linux/Mac)

```yaml
# docker-compose.yml
version: "3.9"
services:
  mssql:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=SuaSenha!123
    ports:
      - "1433:1433"
```

**Connection string:**

```
Server=localhost,1433;Database=LojaDB;User Id=sa;Password=SuaSenha!123;TrustServerCertificate=True;
```

### A.2 Postgres em Docker (se preferir)

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      - POSTGRES_PASSWORD=senha
      - POSTGRES_DB=LojaDB
    ports:
      - "5432:5432"
```

**Troque o provider** para `UseNpgsql(...)` e instale o pacote `Npgsql.EntityFrameworkCore.PostgreSQL`.

---

## Apêndice B — Dicas de modelagem e mapeamento

* **Dinheiro**: sempre `decimal` com precisão configurada (`HasColumnType("decimal(18,2)")`).
* **Datas**: padronize UTC no servidor; se precisar, armazene `DateTimeOffset`.
* **Índices**: `builder.HasIndex(p => p.Nome).HasDatabaseName("IX_Produtos_Nome");`
* **Seeds** (dados iniciais):

  ```csharp
  modelBuilder.Entity<Produto>().HasData(
      new Produto { Id = 1, Nome = "Caderno", Preco = 12.90m, Estoque = 100 },
      new Produto { Id = 2, Nome = "Caneta", Preco = 3.50m, Estoque = 300 }
  );
  ```

  > Depois de adicionar `HasData`, crie **nova migration** e atualize o banco.

---

## Apêndice C — Erros comuns e como resolver

* **`Unable to create an object of type 'AppDbContext'`**:

  * Garanta um **construtor** `AppDbContext(DbContextOptions<AppDbContext> options)`;
  * O projeto com o `DbContext` deve ser o **projeto inicial** ao rodar `dotnet ef` (use `--startup-project`).
* **`The Entity Framework tools version ...`**: atualize pacotes EF e SDK do .NET.
* **`Login failed for user`** (SQL Server): revise usuário/senha/porta e `TrustServerCertificate=True;` em dev.
* **Mudou a entidade e esqueceu migration**: crie nova `dotnet ef migrations add AjustesX` e `database update`.
* **Decimal perdendo precisão**: faltou `HasColumnType("decimal(18,2)")` ou configuração específica do provedor.

---

## Próximos passos

* Quando finalizar as aulas + mini‑projeto, me avise com **“pronto”** para seguirmos para a **ETAPA 5 — Autenticação e Autorização (JWT)** com aulas completas.
