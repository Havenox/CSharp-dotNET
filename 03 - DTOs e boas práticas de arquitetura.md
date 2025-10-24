# ETAPA 3 — DTOs e Boas Práticas de Arquitetura (Aulas completas)

[💬 **Chat** 💬](https://chatgpt.com/share/68fb3a80-dca0-800e-b9bc-b84139702765)

> **Objetivo da etapa**: organizar o código de forma escalável e profissional, separando responsabilidades (camadas), implementando **DTOs**, **Services**, **Repositories** e **Injeção de Dependência**. No final, você terá um **CRUD de Usuários** em memória, com mapeamento entre Entidades e DTOs usando **AutoMapper**.

---

## Sumário (Avô)

* [Passo 1 — DTOs](#passo-1--entender-e-usar-dtos-data-transfer-objects)
* [Passo 2 — Camadas](#passo-2--separação-em-camadas-domain-application-infrastructure-presentation)
* [Passo 3 — AutoMapper](#passo-3--automapper-ou-mapster-mapeamento-de-entidades--dtos)
* [Passo 4 — Injeção de Dependência](#passo-4--injeção-de-dependência-builderservicesaddscoped)
* [Passo 5 — Services e Repositories](#passo-5--services-e-repositories)
* [Mini Projeto — CRUD de Usuários (sem banco)](#mini-projeto--crud-completo-de-usuários-sem-banco)

---

## Passo 1 — Entender e usar DTOs (Data Transfer Objects)

### Por que DTOs?

* **Isolamento do domínio**: não exponha entidades (regras de negócio) diretamente ao mundo externo.
* **Contrato claro com o cliente** (frontend): versão, formato e campos controlados.
* **Validação**: facilita aplicar atributos como `[Required]`, `[EmailAddress]` somente nas bordas.

### Tipos comuns

* **Input DTO** (Create/Update): somente os campos que o cliente pode enviar.
* **Output DTO** (Read/View): campos retornados ao cliente.

### Exemplo de Entidade e DTOs

```csharp
// Domain/Entities/Usuario.cs
namespace Domain.Entities;

public class Usuario
{
    public int Id { get; set; }
    public string Nome { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public DateTime DataCadastro { get; set; } = DateTime.UtcNow;
}
```

```csharp
// Application/DTOs/UsuarioCreateDto.cs
using System.ComponentModel.DataAnnotations;

namespace Application.DTOs;

public class UsuarioCreateDto
{
    [Required]
    [StringLength(100)]
    public string Nome { get; set; } = string.Empty;

    [Required]
    [EmailAddress]
    public string Email { get; set; } = string.Empty;
}
```

```csharp
// Application/DTOs/UsuarioReadDto.cs
namespace Application.DTOs;

public class UsuarioReadDto
{
    public int Id { get; set; }
    public string Nome { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public DateTime DataCadastro { get; set; }
}
```

### Exercício rápido

* Crie um `UsuarioUpdateDto` com campos opcionais para atualização parcial (`Nome?`, `Email?`).
* Discuta: quando **não** usar DTOs? (Ex.: APIs internas de baixo acoplamento e pouco risco) — ainda assim, geralmente compensa usar.

> **Checklist**
>
> * [ ] Entidade **não** vazou no controller
> * [ ] DTO de entrada tem **somente** campos editáveis
> * [ ] DTO de saída inclui metadados (ex.: `DataCadastro`)

---

## Passo 2 — Separação em camadas (Domain, Application, Infrastructure, Presentation)

### Motivação

* Separar responsabilidades para manter o projeto **legível, testável** e pronto para crescer.

### Estrutura proposta

```
/src
  /Domain
    /Entities
  /Application
    /DTOs
    /Interfaces
    /Services
    /Mappings
  /Infrastructure
    /Repositories
  /Presentation
    /Controllers
```

**Função de cada camada**

* **Domain**: modelos de negócio (Entidades, Value Objects, Regras puras).
* **Application**: casos de uso (Services), DTOs, Mapeamentos, Interfaces.
* **Infrastructure**: implementações técnicas (Repositories, acesso a dados, APIs externas).
* **Presentation**: Controllers/Endpoints, validações e retorno HTTP.

### Exercício

* Pegue a sua API de tarefas e reorganize as pastas e namespaces conforme a estrutura acima. Ajuste os `using` e namespaces para refletir a nova arquitetura.

> **Pitfalls comuns**
>
> * Colocar lógica de negócio em Controllers
> * Repositório chamando Services (inverta: Service usa Repositório)
> * Misturar DTOs com Entidades

---

## Passo 3 — AutoMapper (ou Mapster): mapeamento Entidades ↔ DTOs

### O que é e por que usar

* Automatiza conversões repetitivas entre tipos.
* Reduz boilerplate e erros de mapeamento manual.

### Instalação (AutoMapper)

```bash
dotnet add package AutoMapper.Extensions.Microsoft.DependencyInjection
```

### Profile de Mapeamento

```csharp
// Application/Mappings/UsuarioProfile.cs
using AutoMapper;
using Application.DTOs;
using Domain.Entities;

namespace Application.Mappings;

public class UsuarioProfile : Profile
{
    public UsuarioProfile()
    {
        CreateMap<Usuario, UsuarioReadDto>();
        CreateMap<UsuarioCreateDto, Usuario>();
        // Se criar UpdateDto: CreateMap<UsuarioUpdateDto, Usuario>();
    }
}
```

### Registro no Program.cs

```csharp
// Presentation/Program.cs
using Application.Mappings;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddAutoMapper(typeof(UsuarioProfile).Assembly);

var app = builder.Build();
app.MapControllers();
app.Run();
```

### Uso no Controller

```csharp
// Presentation/Controllers/UsuariosController.cs
using AutoMapper;
using Microsoft.AspNetCore.Mvc;
using Application.DTOs;
using Application.Interfaces;

namespace Presentation.Controllers;

[ApiController]
[Route("api/[controller]")]
public class UsuariosController : ControllerBase
{
    private readonly IUsuarioService _service;
    private readonly IMapper _mapper;

    public UsuariosController(IUsuarioService service, IMapper mapper)
    {
        _service = service;
        _mapper = mapper;
    }

    [HttpGet]
    public ActionResult<IEnumerable<UsuarioReadDto>> Get()
    {
        var usuarios = _service.ListarTodos();
        var dtos = _mapper.Map<IEnumerable<UsuarioReadDto>>(usuarios);
        return Ok(dtos);
    }
}
```

> **Dica**: perfis separados por domínio ajudam a manter o projeto limpo (ex.: `ProdutoProfile`, `PedidoProfile`).

---

## Passo 4 — Injeção de Dependência (`builder.Services.AddScoped<>()`)

### Conceito

* O **container de DI** da ASP.NET Core cria e gerencia dependências.
* Ciclos de vida:

  * **Transient**: nova instância sempre
  * **Scoped**: 1 por **requisição** (padrão para services/repositórios)
  * **Singleton**: 1 por aplicação (cuidado com estado compartilhado)

### Interfaces e Registro

```csharp
// Application/Interfaces/IUsuarioService.cs
using Domain.Entities;

namespace Application.Interfaces;

public interface IUsuarioService
{
    IEnumerable<Usuario> ListarTodos();
    Usuario Criar(string nome, string email);
    bool Excluir(int id);
}
```

```csharp
// Application/Interfaces/IUsuarioRepository.cs
using Domain.Entities;

namespace Application.Interfaces;

public interface IUsuarioRepository
{
    List<Usuario> GetAll();
    Usuario? GetById(int id);
    Usuario Add(Usuario usuario);
    bool Delete(int id);
}
```

```csharp
// Presentation/Program.cs (registro)
using Application.Interfaces;
using Application.Services;
using Infrastructure.Repositories;

builder.Services.AddScoped<IUsuarioService, UsuarioService>();
builder.Services.AddScoped<IUsuarioRepository, UsuarioRepository>();
```

> **Regra de ouro**: Controller depende de **Services** (interfaces); Services dependem de **Repositories** (interfaces). Infraestrutura implementa as interfaces.

---

## Passo 5 — Services e Repositories

### Repositório em memória (Infra)

```csharp
// Infrastructure/Repositories/UsuarioRepository.cs
using Application.Interfaces;
using Domain.Entities;

namespace Infrastructure.Repositories;

public class UsuarioRepository : IUsuarioRepository
{
    private static readonly List<Usuario> _usuarios = new();
    private static int _id = 1;

    public List<Usuario> GetAll() => _usuarios;

    public Usuario? GetById(int id) => _usuarios.FirstOrDefault(u => u.Id == id);

    public Usuario Add(Usuario usuario)
    {
        usuario.Id = _id++;
        usuario.DataCadastro = DateTime.UtcNow;
        _usuarios.Add(usuario);
        return usuario;
    }

    public bool Delete(int id)
    {
        var u = GetById(id);
        if (u is null) return false;
        _usuarios.Remove(u);
        return true;
    }
}
```

### Service de domínio (Application)

```csharp
// Application/Services/UsuarioService.cs
using Application.Interfaces;
using Domain.Entities;

namespace Application.Services;

public class UsuarioService : IUsuarioService
{
    private readonly IUsuarioRepository _repo;

    public UsuarioService(IUsuarioRepository repo)
    {
        _repo = repo;
    }

    public IEnumerable<Usuario> ListarTodos() => _repo.GetAll();

    public Usuario Criar(string nome, string email)
    {
        // Regras simples de negócio poderiam ir aqui
        var usuario = new Usuario { Nome = nome, Email = email };
        return _repo.Add(usuario);
    }

    public bool Excluir(int id) => _repo.Delete(id);
}
```

### Controller completo (Presentation)

```csharp
// Presentation/Controllers/UsuariosController.cs
using AutoMapper;
using Microsoft.AspNetCore.Mvc;
using Application.DTOs;
using Application.Interfaces;
using Domain.Entities;

namespace Presentation.Controllers;

[ApiController]
[Route("api/[controller]")]
public class UsuariosController : ControllerBase
{
    private readonly IUsuarioService _service;
    private readonly IMapper _mapper;

    public UsuariosController(IUsuarioService service, IMapper mapper)
    {
        _service = service;
        _mapper = mapper;
    }

    [HttpGet]
    public ActionResult<IEnumerable<UsuarioReadDto>> Get()
    {
        var entidades = _service.ListarTodos();
        var dtos = _mapper.Map<IEnumerable<UsuarioReadDto>>(entidades);
        return Ok(dtos);
    }

    [HttpGet("{id:int}")]
    public ActionResult<UsuarioReadDto> GetById(int id)
    {
        var usuario = _service.ListarTodos().FirstOrDefault(u => u.Id == id);
        if (usuario is null) return NotFound(new { message = "Usuário não encontrado" });
        return Ok(_mapper.Map<UsuarioReadDto>(usuario));
    }

    [HttpPost]
    public ActionResult<UsuarioReadDto> Post([FromBody] UsuarioCreateDto input)
    {
        if (!ModelState.IsValid) return BadRequest(ModelState);
        var criado = _service.Criar(input.Nome, input.Email);
        var dto = _mapper.Map<UsuarioReadDto>(criado);
        return Created($"/api/usuarios/{dto.Id}", dto);
    }

    [HttpDelete("{id:int}")]
    public IActionResult Delete(int id)
    {
        var ok = _service.Excluir(id);
        return ok ? NoContent() : NotFound(new { message = "Usuário não encontrado" });
    }
}
```

> **Observação**: Atualização (`PUT/PATCH`) entrará no mini-projeto (abaixo). Mantivemos simples aqui para fixar a arquitetura.

---

## Mini Projeto — CRUD completo de Usuários (sem banco)

### Descrição

API CRUD separada por camadas, com DTOs, Services, Repositories em memória e mapeamento via AutoMapper.

### Requisitos funcionais

* **GET** `/api/usuarios` — listar usuários
* **GET** `/api/usuarios/{id}` — obter por id
* **POST** `/api/usuarios` — criar (entrada via `UsuarioCreateDto`)
* **PUT** `/api/usuarios/{id}` — atualizar dados
* **DELETE** `/api/usuarios/{id}` — remover usuário
* Lógica de negócio no `UsuarioService`
* Repositório injetado no service
* AutoMapper para mapear Entidade ↔ DTOs

### Implementando Update (PUT)

```csharp
// Application/DTOs/UsuarioUpdateDto.cs
using System.ComponentModel.DataAnnotations;

namespace Application.DTOs;

public class UsuarioUpdateDto
{
    [StringLength(100)]
    public string? Nome { get; set; }

    [EmailAddress]
    public string? Email { get; set; }
}
```

```csharp
// Application/Mappings/UsuarioProfile.cs (adicionar)
CreateMap<UsuarioUpdateDto, Usuario>()
    .ForAllMembers(opt => opt.Condition((src, dest, srcMember) => srcMember != null));
```

```csharp
// Application/Interfaces/IUsuarioService.cs (adicionar)
Usuario? Atualizar(int id, string? nome, string? email);
```

```csharp
// Application/Services/UsuarioService.cs (adicionar)
public Usuario? Atualizar(int id, string? nome, string? email)
{
    var usuario = _repo.GetById(id);
    if (usuario is null) return null;

    if (!string.IsNullOrWhiteSpace(nome)) usuario.Nome = nome;
    if (!string.IsNullOrWhiteSpace(email)) usuario.Email = email;

    // Em memória já está atualizado. Em BD real: _repo.Update(usuario)
    return usuario;
}
```

```csharp
// Presentation/Controllers/UsuariosController.cs (adicionar)
[HttpPut("{id:int}")]
public ActionResult<UsuarioReadDto> Put(int id, [FromBody] UsuarioUpdateDto input)
{
    var atualizado = _service.Atualizar(id, input.Nome, input.Email);
    if (atualizado is null) return NotFound(new { message = "Usuário não encontrado" });
    return Ok(_mapper.Map<UsuarioReadDto>(atualizado));
}
```

### Passo a passo para rodar

1. Crie um projeto Web API: `dotnet new webapi -n Etapa3Api`
2. Crie as pastas conforme a estrutura.
3. Adicione os arquivos conforme os códigos desta aula.
4. Instale AutoMapper: `dotnet add package AutoMapper.Extensions.Microsoft.DependencyInjection`
5. Registre os services/repositories no `Program.cs`.
6. Rode: `dotnet run` e teste com Postman/Insomnia/Swagger.

### Validações e mensagens

* Use `[ApiController]` para validação automática do `ModelState`.
* Retorne mensagens amigáveis em `BadRequest`/`NotFound`.

### Extras opcionais

* Adicione exceções customizadas `UsuarioNaoEncontradoException` e um middleware simples para converter em `ProblemDetails`.
* Crie um `PagedResult<T>` e adicione **paginação** ao `GET /api/usuarios`.
* Adicione **filtros** por `nome` e ordenação por `Nome`.

### Critérios de aceite (checklist final)

* [ ] Arquitetura em 4 camadas implementada
* [ ] Entidades **não** expostas nos controllers
* [ ] DTOs de **Create**, **Read** e **Update** funcionando
* [ ] AutoMapper configurado e testado
* [ ] DI com `AddScoped` para Service e Repository
* [ ] CRUD completo operando (com respostas HTTP corretas)
* [ ] Código legível, organizado e comentado quando necessário

---

## Encerramento da Etapa 3

**Você concluiu as aulas da Etapa 3.** Agora você possui:

* Domínio de DTOs (entrada/saída)
* Arquitetura em camadas clara e acoplamento baixo
* Mapeamento automático com AutoMapper
* Services e Repositories em memória via DI

> **Próximo passo**: avançar para **ETAPA 4 — Banco de Dados + Entity Framework Core**, levando esta arquitetura para persistência real com migrations e consultas LINQ.
