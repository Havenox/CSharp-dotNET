# ETAPA 5 — Autenticação e Autorização (JWT)

[💬 **Chat** 💬](https://chatgpt.com/share/68fb3ae4-360c-800e-acb2-9befca9740a0)

> **Objetivo:** Proteger rotas, implementar login real, validar tokens e controlar o acesso de usuários com papéis (roles). No final, você terá uma **API de Usuários** com **JWT + Roles + Refresh Token** usando **.NET 8**.

---

## Índice

1. [Visão geral e conceitos](#visao-geral)
2. [Setup inicial do projeto](#setup)
3. [Passo 1 — Autenticação vs Autorização (aula conceitual)](#passo1)
4. [Passo 2 — Registro com senha criptografada (BCrypt)](#passo2)
5. [Passo 3 — Geração de JWT (TokenService)](#passo3)
6. [Passo 4 — Validar token e proteger rotas com `[Authorize]`](#passo4)
7. [Passo 5 — Refresh Token e expiração](#passo5)
8. [Mini‑Projeto — API de Usuários com JWT](#miniprojeto)
9. [Testes no Postman/Insomnia](#testes)
10. [Erros comuns e soluções](#erros)
11. [Checklist de conclusão](#checklist)

---

<a id="visao-geral"></a>

## 1) Visão geral e conceitos

* **Autenticação**: comprovar *quem é* o usuário (login/senha, SSO, etc.).
* **Autorização**: decidir *o que ele pode fazer* (roles/claims/policies).
* **JWT** (JSON Web Token): token assinado que carrega **claims** (ex.: `sub`, `email`, `role`) e expira após um período.
* **Stateless**: o servidor não guarda sessão. O **token** é a prova de identidade e permissão.
* **Refresh Token**: token opaco/aleatório salvo no banco para **trocar** por novo JWT quando o access token expira.

**Fluxo básico**

1. `POST /api/usuarios/registrar` → salva usuário com **hash de senha** (nunca texto puro).
2. `POST /api/login` → valida credenciais → **gera JWT** (curta duração) e opcionalmente um **refresh token**.
3. Cliente envia `Authorization: Bearer <token>` para acessar rotas **[Authorize]**.
4. Quando expirar, `POST /api/refresh` com o **refresh token** para obter novo JWT.

---

<a id="setup"></a>

## 2) Setup inicial do projeto

### Pacotes necessários

```bash
# EF Core + SQL Server
 dotnet add package Microsoft.EntityFrameworkCore
 dotnet add package Microsoft.EntityFrameworkCore.SqlServer
 dotnet add package Microsoft.EntityFrameworkCore.Tools
 dotnet add package Microsoft.EntityFrameworkCore.Design

# BCrypt para hashing de senha
 dotnet add package BCrypt.Net-Next

# JWT
 dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
 dotnet add package System.IdentityModel.Tokens.Jwt
```

### appsettings.json (seção JWT)

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=AuthDb;Trusted_Connection=True;"
  },
  "Jwt": {
    "Key": "chave_super_secreta_123456",  
    "Issuer": "MeuSistema",
    "Audience": "MeuSistemaUsuarios",
    "AccessTokenMinutes": 15
  },
  "Logging": { "LogLevel": { "Default": "Information", "Microsoft.AspNetCore": "Warning" } },
  "AllowedHosts": "*"
}
```

> **Dica:** a `Key` deve vir de **variável de ambiente/secret** em produção.

### Estrutura sugerida

```
/src
  /Domain
    Usuario.cs
    RefreshToken.cs
  /Infrastructure
    AppDbContext.cs
    Migrations/...
    Repositories/...
  /Application
    Dtos/UsuarioCreateDto.cs, UsuarioLoginDto.cs, UsuarioReadDto.cs
    Services/TokenService.cs, UsuarioService.cs, RefreshTokenService.cs
  /Presentation
    Controllers/UsuariosController.cs, AuthController.cs
  Program.cs
```

---

<a id="passo1"></a>

## 3) Passo 1 — Conceitos de autenticação e autorização

### O que você precisa fixar

* **Autenticação** responde *quem é você?*
* **Autorização** responde *você pode fazer isso?*
* **Claims** carregam atributos do usuário (ex.: `name`, `email`, `role`).
* **Roles** são rótulos de permissão (ex.: `Admin`, `Editor`).
* **Policies** permitem regras mais finas (ex.: "idade >= 18").

### Exercício rápido

* Desenhe um fluxograma com: Registrar → Login → Receber JWT → Chamar rota `[Authorize]` → Expirar → Refresh.

---

<a id="passo2"></a>

## 4) Passo 2 — Criação de usuário com senha criptografada (BCrypt)

### Entidades de domínio

```csharp
// Domain/Usuario.cs
public class Usuario
{
    public int Id { get; set; }
    public string Nome { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty; // unique
    public string SenhaHash { get; set; } = string.Empty;
    public string Role { get; set; } = "User"; // User, Admin, etc.
    public DateTime CriadoEm { get; set; } = DateTime.UtcNow;
}

// Domain/RefreshToken.cs
public class RefreshToken
{
    public int Id { get; set; }
    public string Token { get; set; } = string.Empty; // aleatório/opaco
    public DateTime ExpiraEm { get; set; }
    public bool Revogado { get; set; }

    public int UsuarioId { get; set; }
    public Usuario Usuario { get; set; } = null!;
}
```

### DbContext e mapeamento

```csharp
// Infrastructure/AppDbContext.cs
using Microsoft.EntityFrameworkCore;
using Domain;

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) {}

    public DbSet<Usuario> Usuarios => Set<Usuario>();
    public DbSet<RefreshToken> RefreshTokens => Set<RefreshToken>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Usuario>()
            .HasIndex(u => u.Email)
            .IsUnique();

        modelBuilder.Entity<RefreshToken>()
            .HasOne(r => r.Usuario)
            .WithMany()
            .HasForeignKey(r => r.UsuarioId);
    }
}
```

### DTOs

```csharp
// Application/Dtos/UsuarioCreateDto.cs
public record UsuarioCreateDto(string Nome, string Email, string Senha);

// Application/Dtos/UsuarioLoginDto.cs
public record UsuarioLoginDto(string Email, string Senha);

// Application/Dtos/UsuarioReadDto.cs
public record UsuarioReadDto(int Id, string Nome, string Email, string Role, DateTime CriadoEm);
```

### Registro (hash de senha)

```csharp
// Application/Services/UsuarioService.cs
using BCrypt.Net;
using Microsoft.EntityFrameworkCore;
using Domain;

public class UsuarioService
{
    private readonly AppDbContext _ctx;
    public UsuarioService(AppDbContext ctx) => _ctx = ctx;

    public async Task<UsuarioReadDto> RegistrarAsync(UsuarioCreateDto dto)
    {
        if (await _ctx.Usuarios.AnyAsync(u => u.Email == dto.Email))
            throw new InvalidOperationException("E-mail já cadastrado");

        var usuario = new Usuario
        {
            Nome = dto.Nome,
            Email = dto.Email,
            SenhaHash = BCrypt.Net.BCrypt.HashPassword(dto.Senha),
            Role = "User"
        };

        _ctx.Usuarios.Add(usuario);
        await _ctx.SaveChangesAsync();

        return new UsuarioReadDto(usuario.Id, usuario.Nome, usuario.Email, usuario.Role, usuario.CriadoEm);
    }
}
```

> **Regra de ouro:** nunca armazene `Senha` — apenas `SenhaHash`.

### Endpoint de registro

```csharp
// Presentation/Controllers/UsuariosController.cs
[ApiController]
[Route("api/[controller]")]
public class UsuariosController : ControllerBase
{
    private readonly UsuarioService _usuarios;
    public UsuariosController(UsuarioService usuarios) => _usuarios = usuarios;

    [HttpPost("registrar")]
    [AllowAnonymous]
    public async Task<ActionResult<UsuarioReadDto>> Registrar([FromBody] UsuarioCreateDto dto)
    {
        var result = await _usuarios.RegistrarAsync(dto);
        return Created($"/api/usuarios/{result.Id}", result);
    }
}
```

---

<a id="passo3"></a>

## 5) Passo 3 — Gerar token JWT (TokenService)

### Configuração no `Program.cs`

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));

builder.Services.AddControllers();

// Serviços de domínio
builder.Services.AddScoped<UsuarioService>();
builder.Services.AddScoped<TokenService>();
builder.Services.AddScoped<RefreshTokenService>();

// Auth JWT
builder.Services.AddAuthentication("Bearer")
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ClockSkew = TimeSpan.FromSeconds(30), // tolerância de clock
            ValidateIssuerSigningKey = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidAudience = builder.Configuration["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Key"]!)
            )
        };
    });

builder.Services.AddAuthorization();

var app = builder.Build();

app.UseHttpsRedirection();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

### Serviço de geração de token

```csharp
// Application/Services/TokenService.cs
using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;
using Microsoft.IdentityModel.Tokens;

public class TokenService
{
    private readonly IConfiguration _config;
    public TokenService(IConfiguration config) => _config = config;

    public string GerarAccessToken(Usuario usuario)
    {
        var claims = new List<Claim>
        {
            new Claim(JwtRegisteredClaimNames.Sub, usuario.Id.ToString()),
            new Claim(JwtRegisteredClaimNames.Email, usuario.Email),
            new Claim(ClaimTypes.Name, usuario.Nome),
            new Claim(ClaimTypes.Role, usuario.Role)
        };

        var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_config["Jwt:Key"]!));
        var creds = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

        var expires = DateTime.UtcNow.AddMinutes(int.Parse(_config["Jwt:AccessTokenMinutes"]!));

        var token = new JwtSecurityToken(
            issuer: _config["Jwt:Issuer"],
            audience: _config["Jwt:Audience"],
            claims: claims,
            expires: expires,
            signingCredentials: creds
        );

        return new JwtSecurityTokenHandler().WriteToken(token);
    }
}
```

### Login (gera JWT + refresh token opcional)

```csharp
// Presentation/Controllers/AuthController.cs
[ApiController]
[Route("api/[controller]")]
public class AuthController : ControllerBase
{
    private readonly AppDbContext _ctx;
    private readonly TokenService _tokens;
    private readonly RefreshTokenService _refreshTokens;

    public AuthController(AppDbContext ctx, TokenService tokens, RefreshTokenService refreshTokens)
    {
        _ctx = ctx; _tokens = tokens; _refreshTokens = refreshTokens;
    }

    [HttpPost("login")]
    [AllowAnonymous]
    public async Task<ActionResult<object>> Login([FromBody] UsuarioLoginDto dto)
    {
        var usuario = await _ctx.Usuarios.FirstOrDefaultAsync(u => u.Email == dto.Email);
        if (usuario is null) return Unauthorized(new { erro = "Credenciais inválidas" });
        if (!BCrypt.Net.BCrypt.Verify(dto.Senha, usuario.SenhaHash))
            return Unauthorized(new { erro = "Credenciais inválidas" });

        var accessToken = _tokens.GerarAccessToken(usuario);
        var refreshToken = await _refreshTokens.EmitirAsync(usuario);

        return Ok(new
        {
            access_token = accessToken,
            token_type = "Bearer",
            expires_in_minutes = int.Parse(HttpContext.RequestServices
                .GetRequiredService<IConfiguration>()
                ["Jwt:AccessTokenMinutes"]!),
            refresh_token = refreshToken.Token
        });
    }
}
```

---

<a id="passo4"></a>

## 6) Passo 4 — Validar token e proteger rotas com `[Authorize]`

### Usando `[Authorize]` e `[AllowAnonymous]`

```csharp
// Presentation/Controllers/PerfilController.cs
[ApiController]
[Route("api/[controller]")]
public class PerfilController : ControllerBase
{
    private readonly AppDbContext _ctx;
    public PerfilController(AppDbContext ctx) => _ctx = ctx;

    [HttpGet]
    [Authorize]
    public async Task<ActionResult<object>> GetPerfil()
    {
        var userId = User.FindFirstValue(JwtRegisteredClaimNames.Sub);
        if (userId is null) return Unauthorized();

        var id = int.Parse(userId);
        var usuario = await _ctx.Usuarios.FindAsync(id);
        if (usuario is null) return NotFound();

        return Ok(new { usuario.Id, usuario.Nome, usuario.Email, usuario.Role });
    }

    [HttpGet("admin")]
    [Authorize(Roles = "Admin")]
    public IActionResult OnlyAdmin()
        => Ok(new { mensagem = "Bem-vindo, Admin!" });
}
```

> **Pipeline obrigatório:** `UseAuthentication()` **antes** de `UseAuthorization()`.

**Header a ser enviado pelo cliente**

```
Authorization: Bearer <seu_access_token>
```

---

<a id="passo5"></a>

## 7) Passo 5 — Refresh Token e expiração

### Serviço de Refresh Token

```csharp
// Application/Services/RefreshTokenService.cs
using Microsoft.EntityFrameworkCore;
using System.Security.Cryptography;

public class RefreshTokenService
{
    private readonly AppDbContext _ctx;
    private readonly IConfiguration _config;
    public RefreshTokenService(AppDbContext ctx, IConfiguration config)
    { _ctx = ctx; _config = config; }

    public async Task<RefreshToken> EmitirAsync(Usuario usuario)
    {
        var tokenBytes = RandomNumberGenerator.GetBytes(64);
        var token = Convert.ToBase64String(tokenBytes);

        var rt = new RefreshToken
        {
            Token = token,
            UsuarioId = usuario.Id,
            ExpiraEm = DateTime.UtcNow.AddDays(7),
            Revogado = false
        };
        _ctx.RefreshTokens.Add(rt);
        await _ctx.SaveChangesAsync();
        return rt;
    }

    public async Task<(bool ok, Usuario? usuario)> ValidarAsync(string token)
    {
        var rt = await _ctx.RefreshTokens.Include(r => r.Usuario)
            .FirstOrDefaultAsync(r => r.Token == token);
        if (rt is null || rt.Revogado || rt.ExpiraEm < DateTime.UtcNow) return (false, null);
        return (true, rt.Usuario);
    }

    public async Task RevogarAsync(string token)
    {
        var rt = await _ctx.RefreshTokens.FirstOrDefaultAsync(r => r.Token == token);
        if (rt is null) return; rt.Revogado = true; await _ctx.SaveChangesAsync();
    }
}
```

### Endpoint `/api/refresh`

```csharp
// Presentation/Controllers/AuthController.cs (continuação)

[HttpPost("refresh")]
[AllowAnonymous]
public async Task<ActionResult<object>> Refresh([FromBody] string refreshToken)
{
    var (ok, usuario) = await _refreshTokens.ValidarAsync(refreshToken);
    if (!ok || usuario is null) return Unauthorized(new { erro = "Refresh inválido" });

    var accessToken = _tokens.GerarAccessToken(usuario);
    // opcional: girar refresh token (rotate)
    await _refreshTokens.RevogarAsync(refreshToken);
    var novo = await _refreshTokens.EmitirAsync(usuario);

    return Ok(new { access_token = accessToken, refresh_token = novo.Token });
}
```

> **Boas práticas**
>
> * **Expiração curta** do access token (10–30 min).
> * **Rotação** do refresh token (revoga o antigo ao emitir o novo).
> * Salvar refresh tokens com vínculo ao usuário e data de expiração.

---

<a id="miniprojeto"></a>

## 8) Mini‑Projeto — API de Usuários com JWT

### Requisitos

* `POST /api/usuarios/registrar` → cria usuário com **BCrypt**.
* `POST /api/login` → autentica e retorna **access_token** + **refresh_token**.
* `GET /api/perfil` → retorna dados do usuário logado (**[Authorize]**).
* `GET /api/perfil/admin` → acesso restrito a **Admin** (**[Authorize(Roles="Admin")]**).
* `POST /api/refresh` → troca refresh por novo access token (e gira o refresh).
* Persistência via **EF Core** + **Migrations**.

### Rotas sugeridas (Resumo)

```
POST   /api/usuarios/registrar
POST   /api/auth/login
POST   /api/auth/refresh
GET    /api/perfil           [Authorize]
GET    /api/perfil/admin     [Authorize(Roles="Admin")]
```

---

<a id="testes"></a>

## 9) Testes no Postman/Insomnia (passo a passo)

1. **Registrar** → `POST /api/usuarios/registrar` com body JSON:

   ```json
   { "nome": "Eduardo", "email": "edu@ex.com", "senha": "123456" }
   ```
2. **Login** → `POST /api/auth/login` com body JSON:

   ```json
   { "email": "edu@ex.com", "senha": "123456" }
   ```

   Copie `access_token` e `refresh_token`.
3. **Rota protegida** → `GET /api/perfil` com header:

   ```
   Authorization: Bearer <access_token>
   ```
4. **Rota de Admin** → `GET /api/perfil/admin` (garanta `Role = "Admin"` no usuário).
5. **Refresh** → `POST /api/auth/refresh` com body (texto JSON simples):

   ```json
   "<refresh_token>"
   ```

---

<a id="erros"></a>

## 10) Erros comuns e soluções

* **401 Unauthorized**: token ausente ou inválido → verifique `Authorization: Bearer ...`.
* **403 Forbidden**: usuário autenticado, mas sem permissão → verifique `Roles`/`Claims`.
* **Assinatura inválida**: `Jwt:Key` diferente entre emissão e validação.
* **Lifetime/expiração**: ajuste `AccessTokenMinutes` e **ClockSkew**.
* **CORS bloqueando front**: configure `builder.Services.AddCors()` e `app.UseCors(...)`.
* **E-mail duplicado**: índice único em `Email` garante unicidade.

---

<a id="checklist"></a>

## 11) Checklist de conclusão

* [ ] Registro com **BCrypt** funcionando.
* [ ] Login gerando **JWT** com claims (`sub`, `email`, `role`).
* [ ] Pipeline com `UseAuthentication()` e `UseAuthorization()`.
* [ ] Rotas com `[Authorize]` e `[Authorize(Roles="Admin")]`.
* [ ] Refresh token **emitido**, **validado**, **rotacionado** e **revogado**.
* [ ] Testes no Postman **ok** (registrar → login → perfil → refresh).
* [ ] Configurações sensíveis fora do repositório (secrets/env).

---

## Próximos passos

* Adicionar **policies** de autorização (ex.: `[Authorize(Policy = "IdadeMinima")]`).
* Emitir **JWT com scopes/permissions** (claims específicas de recurso).
* Registrar tentativas de login e auditoria (logs/Serilog).
* Integrar **Swagger** com bearer auth (para testar pelo navegador).

> Quando concluir esta etapa (com o mini‑projeto rodando), me diga **“sim”** que eu te guio para a próxima etapa ou revisamos pontos específicos que ficaram com dúvidas.
