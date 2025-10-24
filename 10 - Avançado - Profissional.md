# ETAPA 10 — Avançado / Profissional

[💬 **Chat** 💬](https://chatgpt.com/share/68fb3b31-4e80-800e-8b5a-6d0014b98e6f)

> **Objetivo da etapa:** dominar padrões e tecnologias de alto nível (CQRS + MediatR, Event‑Driven com RabbitMQ/Kafka, SignalR, gRPC/GraphQL e Multi‑Tenant), concluindo com um **projeto SaaS RESTful completo** pronto para produção.

---

## Visão geral da trilha desta etapa

1. [CQRS + MediatR](#aula-1-cqrs--mediatr)
2. [Arquitetura orientada a eventos (RabbitMQ/Kafka)](#aula-2-arquitetura-orientada-a-eventos-rabbitmqkafka)
3. [Tempo real com SignalR](#aula-3-tempo-real-com-signalr)
4. [gRPC **ou** GraphQL](#aula-4-grpc-ou-graphql)
5. [Multi‑tenancy e modularidade](#aula-5-multi-tenancy-e-modularidade)
6. [Projeto Final — SaaS RESTful completo](#projeto-final--sistema-saas-restful-completo)

> **Formato das aulas:** cada aula traz **explicação conceitual**, **arquitetura**, **passo a passo de implementação**, **snippets** prontos, **checklist de validação**, **erros comuns** e **tarefas práticas**.

---

## Aula 1 — CQRS + MediatR

### 1) Por que CQRS?

* **Separação de responsabilidades:** comandos (escrita) e consultas (leitura) não compartilham a mesma camada de serviço.
* **Escalabilidade:** leitura pode escalar de forma independente de escrita.
* **Evolução segura:** facilita versionamento de endpoints e mudanças de regra.

> **Regra de ouro:** *Command não retorna modelos ricos de leitura; Query não altera estado.*

### 2) Componentes-chave

* **Command:** intenção de mudança de estado (ex.: *CriarUsuario*).
* **Query:** obtenção de dados (ex.: *ObterUsuarioPorId*).
* **Handler:** classe que processa o Command/Query.
* **Mediator (MediatR):** roteia a mensagem para o handler correto, reduzindo acoplamento.

### 3) Setup do MediatR

```bash
# Na camada Web/API (Presentation)
dotnet add package MediatR.Extensions.Microsoft.DependencyInjection
```

```csharp
// Program.cs
using MediatR;

builder.Services.AddMediatR(cfg =>
{
    cfg.RegisterServicesFromAssembly(typeof(Program).Assembly);
});
```

> Se seus handlers estiverem em outra camada (ex.: Application), registre o assembly dessa camada.

### 4) Estrutura de pastas sugerida

```
/src
  /Domain
  /Application
    /Users
      /Commands
        CriarUsuarioCommand.cs
        AtualizarUsuarioCommand.cs
      /Queries
        ObterUsuarioPorIdQuery.cs
        ListarUsuariosQuery.cs
      /Handlers
        CriarUsuarioHandler.cs
        ObterUsuarioPorIdHandler.cs
  /Infrastructure
  /Presentation (API)
```

### 5) Exemplo completo — Criar Usuário (Command)

```csharp
// Application/Users/Commands/CriarUsuarioCommand.cs
using MediatR;

public sealed record CriarUsuarioCommand(string Nome, string Email) : IRequest<UsuarioDto>;
```

```csharp
// Application/Users/Handlers/CriarUsuarioHandler.cs
using MediatR;

public sealed class CriarUsuarioHandler : IRequestHandler<CriarUsuarioCommand, UsuarioDto>
{
    private readonly AppDbContext _context;
    private readonly IMapper _mapper; // AutoMapper

    public CriarUsuarioHandler(AppDbContext context, IMapper mapper)
    {
        _context = context;
        _mapper = mapper;
    }

    public async Task<UsuarioDto> Handle(CriarUsuarioCommand request, CancellationToken ct)
    {
        if (string.IsNullOrWhiteSpace(request.Nome))
            throw new DomainException("Nome é obrigatório.");

        var entity = new Usuario { Nome = request.Nome.Trim(), Email = request.Email.Trim() };
        _context.Usuarios.Add(entity);
        await _context.SaveChangesAsync(ct);

        return _mapper.Map<UsuarioDto>(entity);
    }
}
```

```csharp
// Presentation/Controllers/UsuariosController.cs
[ApiController]
[Route("api/[controller]")]
public sealed class UsuariosController : ControllerBase
{
    private readonly IMediator _mediator;
    public UsuariosController(IMediator mediator) => _mediator = mediator;

    [HttpPost]
    public async Task<ActionResult<UsuarioDto>> Criar([FromBody] CriarUsuarioCommand cmd)
    {
        var result = await _mediator.Send(cmd);
        return CreatedAtAction(nameof(ObterPorId), new { id = result.Id }, result);
    }

    [HttpGet("{id:int}")]
    public async Task<ActionResult<UsuarioDto>> ObterPorId([FromRoute] int id)
    {
        var dto = await _mediator.Send(new ObterUsuarioPorIdQuery(id));
        return dto is null ? NotFound() : Ok(dto);
    }
}
```

### 6) Query de exemplo

```csharp
public sealed record ObterUsuarioPorIdQuery(int Id) : IRequest<UsuarioDto?>;

public sealed class ObterUsuarioPorIdHandler : IRequestHandler<ObterUsuarioPorIdQuery, UsuarioDto?>
{
    private readonly AppDbContext _context;
    private readonly IMapper _mapper;

    public ObterUsuarioPorIdHandler(AppDbContext context, IMapper mapper)
    { _context = context; _mapper = mapper; }

    public async Task<UsuarioDto?> Handle(ObterUsuarioPorIdQuery request, CancellationToken ct)
    {
        var entity = await _context.Usuarios.AsNoTracking()
            .FirstOrDefaultAsync(u => u.Id == request.Id, ct);
        return entity is null ? null : _mapper.Map<UsuarioDto>(entity);
    }
}
```

### 7) Checklist

* [ ] Commands **não** retornam entidades de domínio cruas.
* [ ] Queries usam `AsNoTracking()` quando apenas leitura.
* [ ] Controllers usam **IMediator** ao invés de chamar serviços diretamente.
* [ ] Validações de domínio concentradas nos handlers/serviços de aplicação.

### 8) Erros comuns

* Misturar leitura/escrita no mesmo handler.
* Controller orquestrando regra em vez de enviar **uma única mensagem** ao Mediator.
* Esquecer `CancellationToken` e `AsNoTracking()` nas consultas.

### 9) Tarefa prática

* Converter o módulo de **Produtos** para CQRS (criar/atualizar/excluir/listar/obter por id) usando **MediatR** + **AutoMapper**.

---

## Aula 2 — Arquitetura orientada a eventos (RabbitMQ/Kafka)

### 1) Quando usar Event‑Driven?

* Notificações assíncronas (e‑mail/SMS/push).
* Integrações entre serviços desacoplados.
* Processamento em lote/assíncrono (ex.: geração de relatórios).

### 2) Conceitos

* **Produtor → Exchange → Queue → Consumidor** (RabbitMQ).
* **Eventual consistency:** o sistema converge sem transação distribuída.

### 3) Subindo o RabbitMQ com Docker

```yaml
# docker-compose.yml (trecho)
version: "3.9"
services:
  rabbit:
    image: rabbitmq:3-management
    ports:
      - "5672:5672"   # protocolo AMQP
      - "15672:15672" # painel web
    environment:
      RABBITMQ_DEFAULT_USER: guest
      RABBITMQ_DEFAULT_PASS: guest
```

> Painel: [http://localhost:15672](http://localhost:15672) (guest/guest)

### 4) Produzindo eventos (Publisher)

```csharp
// Infrastructure/Messaging/RabbitPublisher.cs
using RabbitMQ.Client;
using System.Text;

public sealed class RabbitPublisher : IEventPublisher
{
    private readonly IConnection _conn;
    public RabbitPublisher()
    {
        var factory = new ConnectionFactory { HostName = "localhost" };
        _conn = factory.CreateConnection();
    }

    public void Publish(string queue, string message)
    {
        using var channel = _conn.CreateModel();
        channel.QueueDeclare(queue, durable: true, exclusive: false, autoDelete: false);
        var body = Encoding.UTF8.GetBytes(message);
        channel.BasicPublish(exchange: "", routingKey: queue, body: body);
    }
}
```

### 5) Consumindo eventos (Subscriber)

```csharp
// Infrastructure/Messaging/RabbitSubscriber.cs
using RabbitMQ.Client;
using RabbitMQ.Client.Events;
using System.Text;

public sealed class RabbitSubscriber
{
    private readonly IConnection _conn;
    public RabbitSubscriber()
    {
        var factory = new ConnectionFactory { HostName = "localhost" };
        _conn = factory.CreateConnection();
    }

    public void Start(string queue, Action<string> onMessage)
    {
        var channel = _conn.CreateModel();
        channel.QueueDeclare(queue, durable: true, exclusive: false, autoDelete: false);

        var consumer = new EventingBasicConsumer(channel);
        consumer.Received += (_, ea) =>
        {
            var body = ea.Body.ToArray();
            var msg = Encoding.UTF8.GetString(body);
            onMessage(msg);
            channel.BasicAck(ea.DeliveryTag, multiple: false);
        };

        channel.BasicConsume(queue, autoAck: false, consumer);
    }
}
```

> **Dica:** inicie o subscriber como **BackgroundService** (Hosted Service) para rodar em segundo plano.

### 6) Integração com o domínio (exemplo)

* Ao criar um usuário (Command Handler), publique `UserCreated`.
* Um **Consumer** independente envia o e‑mail de boas‑vindas.

```csharp
// No handler de criação de usuário (_publisher injetado)
_publisher.Publish("user.created", JsonSerializer.Serialize(new { userId = entity.Id, entity.Email }));
```

### 7) Kafka (alternativa enterprise)

* Para alto throughput e retenção de eventos.
* Use **Confluent.Kafka** no .NET e suba o stack via Docker.

### 8) Checklist

* [ ] Eventos são **imutáveis** e descritivos (ex.: `user.created`).
* [ ] Publisher **não** conhece o consumidor.
* [ ] Retentativa/Dead‑letter para falhas (configurar no broker).

### 9) Erros comuns

* Tentar usar eventos para transação síncrona.
* Publicar payloads enormes (prefira IDs + metadados essenciais).

### 10) Tarefa prática

* Publicar `order.created` quando um pedido for criado; consumidor grava log + envia e‑mail.

---

## Aula 3 — Tempo real com SignalR

### 1) O que é SignalR?

* Abstrai WebSockets/Server‑Sent Events/Long Polling, oferecendo **comunicação bidirecional**.
* Ideal para notificações, dashboards ao vivo, chats, tracking em tempo real.

### 2) Instalação & Configuração

```bash
dotnet add package Microsoft.AspNetCore.SignalR
```

```csharp
// Program.cs
builder.Services.AddSignalR();
app.MapHub<NotificacoesHub>("/hubs/notify");
```

```csharp
// Hubs/NotificacoesHub.cs
using Microsoft.AspNetCore.SignalR;

public sealed class NotificacoesHub : Hub
{
    public async Task Ping(string msg) => await Clients.Caller.SendAsync("pong", msg);
}
```

### 3) Client HTML/JS mínimo

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/microsoft-signalr/7.0.5/signalr.min.js"></script>
<script>
  const conn = new signalR.HubConnectionBuilder()
    .withUrl("/hubs/notify")
    .build();

  conn.on("novaNotificacao", payload => {
    console.log("Notificação:", payload);
  });

  conn.start().then(() => console.log("Conectado"));
</script>
```

### 4) Disparando eventos do servidor

```csharp
// Em um controller/serviço
private readonly IHubContext<NotificacoesHub> _hub;
public PedidosController(IHubContext<NotificacoesHub> hub) => _hub = hub;

[HttpPost]
public async Task<IActionResult> CriarPedido(CriarPedidoDto dto)
{
    // ... criar pedido ...
    await _hub.Clients.All.SendAsync("novaNotificacao", new { tipo = "pedido", id = 123 });
    return Created("/api/pedidos/123", null);
}
```

### 5) Segurança & Escopo

* Use **grupos** por usuário/tenant para isolar mensagens.
* Combine com **[Authorize]** para hubs privados.

### 6) Checklist

* [ ] Hub mapeado e alcançável (`/hubs/notify`).
* [ ] Cliente reconecta automaticamente em caso de queda.
* [ ] Mensagens específicas por grupo/usuário.

### 7) Erros comuns

* Broadcast desnecessário para todos os clientes.
* Não tratar reconexão/perda de conexão no client.

### 8) Tarefa prática

* Notificar em tempo real quando um **post** for criado/atualizado (somente para usuários autenticados).

---

## Aula 4 — gRPC **ou** GraphQL

> Escolha o que faz mais sentido para o seu cenário. **gRPC** é excelente para comunicação entre serviços (binário, veloz). **GraphQL** é ótimo quando o **cliente escolhe** os campos e quer reduzir *over‑fetching*.

### Opção A — gRPC

#### 1) Projeto & contrato

```bash
dotnet new grpc -n CatalogoGrpc
```

**catalogo.proto** (exemplo)

```proto
syntax = "proto3";
option csharp_namespace = "CatalogoGrpc";

service Produtos {
  rpc ObterProduto (ProdutoRequest) returns (ProdutoReply);
}

message ProdutoRequest { int32 id = 1; }
message ProdutoReply { int32 id = 1; string nome = 2; double preco = 3; }
```

#### 2) Implementação do serviço

```csharp
public class ProdutosService : Produtos.ProdutosBase
{
    private readonly AppDbContext _ctx;
    public ProdutosService(AppDbContext ctx) => _ctx = ctx;

    public override async Task<ProdutoReply> ObterProduto(ProdutoRequest request, ServerCallContext context)
    {
        var p = await _ctx.Produtos.FindAsync(request.Id);
        if (p is null) throw new RpcException(new Status(StatusCode.NotFound, "Produto não encontrado"));
        return new ProdutoReply { Id = p.Id, Nome = p.Nome, Preco = (double)p.Preco };
    }
}
```

#### 3) Configuração

```csharp
app.MapGrpcService<ProdutosService>();
app.MapGet("/", () => "Use um client gRPC para se conectar.");
```

#### 4) Checklist

* [ ] `.proto` versionado e publicado para clientes.
* [ ] Tratamento de erros com `RpcException`.
* [ ] TLS habilitado em produção.

### Opção B — GraphQL (Hot Chocolate)

#### 1) Instalação & setup

```bash
dotnet add package HotChocolate.AspNetCore
```

```csharp
// Program.cs
builder.Services.AddGraphQLServer()
    .AddQueryType<Query>()
    .AddMutationType<Mutation>()
    .AddFiltering()
    .AddSorting();

app.MapGraphQL("/graphql");
```

#### 2) Schema mínimo

```csharp
public sealed class Query
{
    public IQueryable<Produto> GetProdutos([Service] AppDbContext ctx) => ctx.Produtos.AsNoTracking();
}

public sealed class Mutation
{
    public async Task<Produto> CriarProduto([Service] AppDbContext ctx, string nome, decimal preco)
    {
        var p = new Produto { Nome = nome, Preco = preco };
        ctx.Produtos.Add(p);
        await ctx.SaveChangesAsync();
        return p;
    }
}
```

#### 3) Exemplos de queries/mutations

```graphql
# Query
{ produtos(order: { nome: ASC }) { id nome preco } }

# Mutation
mutation { criarProduto(nome: "Teclado", preco: 199.9) { id nome preco } }
```

#### 4) Checklist

* [ ] Habilitar paginação, filtros e ordenação quando relevante.
* [ ] Autorização por campo (attribute-based) se necessário.
* [ ] Lidar com N+1 (DataLoader) para relacionamentos.

---

## Aula 5 — Multi‑tenancy e modularidade

### 1) Modelos de multi‑tenant

* **Banco compartilhado + `TenantId`** nas tabelas (mais simples/econômico).
* **Banco por tenant** (isolamento forte, custo maior, migrações por cliente).

### 2) Identificação do tenant (middleware)

```csharp
app.Use(async (context, next) =>
{
    // 1) Header, subdomínio, rota ou token
    var tenant = context.Request.Headers["X-Tenant"].FirstOrDefault();
    if (string.IsNullOrWhiteSpace(tenant))
        tenant = "default";

    context.Items["Tenant"] = tenant;
    await next();
});
```

### 3) Filtro global por tenant (EF Core)

```csharp
// Domain
public interface ITenantProvider { string CurrentTenant { get; } }

// Infrastructure
public sealed class HttpTenantProvider : ITenantProvider
{
    private readonly IHttpContextAccessor _http;
    public HttpTenantProvider(IHttpContextAccessor http) => _http = http;
    public string CurrentTenant => _http.HttpContext?.Items["Tenant"]?.ToString() ?? "default";
}

// Startup
builder.Services.AddHttpContextAccessor();
builder.Services.AddScoped<ITenantProvider, HttpTenantProvider>();
```

```csharp
// AppDbContext
private readonly ITenantProvider _tenant;
public AppDbContext(DbContextOptions<AppDbContext> options, ITenantProvider tenant) : base(options) { _tenant = tenant; }

protected override void OnModelCreating(ModelBuilder mb)
{
    mb.Entity<Produto>().HasQueryFilter(p => p.TenantId == _tenant.CurrentTenant);
}
```

> **Atenção:** inclua `TenantId` em **todas** as entidades acessíveis por usuários.

### 4) Modularidade

* Organize domínios em **módulos**: `Users`, `Billing`, `Catalog`, `Orders`.
* Cada módulo com **Controllers, Commands/Queries, Handlers, Mappings** e testes próprios.

### 5) Checklist

* [ ] Tenant resolvido por **header/subdomínio/rota**.
* [ ] QueryFilter aplicado e coberto por testes.
* [ ] Migrations compatíveis para multi‑tenant.

### 6) Erros comuns

* Esquecer de setar `TenantId` ao criar novas entidades.
* Misturar dados de tenants em operações em lote.
* Falta de índice em `TenantId` (impacto de performance).

### 7) Tarefa prática

* Converter módulo de **Posts** para multi‑tenant (filtro global + `TenantId`).

---

## Projeto Final — Sistema SaaS RESTful completo

### 1) Descrição

Construir um **SaaS multi‑tenant** com autenticação JWT, CQRS, mensageria, tempo real e pipeline de deploy.

### 2) Entregáveis técnicos

* **Auth**: JWT + Refresh.
* **API**: REST com **versionamento** (v1, v2) e **Swagger**.
* **CQRS + MediatR**: Commands/Queries por módulo.
* **EF Core + Migrations**: repositórios e LINQ.
* **Eventos (RabbitMQ)**:

  * `user.created`, `order.created`, `billing.invoice.generated`.
* **SignalR**: notificações em tempo real (por tenant/usuário).
* **Hardening**:

  * Rate Limit, CORS, HTTPS/HSTS, validação, headers de segurança.
* **Observabilidade**: logs estruturados (Serilog) + Health Checks.
* **Deploy**: Docker + Compose + GitHub Actions (CI/CD) + ambiente produtivo.
* **Multi‑tenant**: `TenantId` + QueryFilter + Middleware.

### 3) Estrutura de solução sugerida

```
/src
  /Domain
  /Application
    /Users
    /Catalog
    /Orders
  /Infrastructure
  /Presentation (API)
/tests
  /Application.Tests
  /Integration.Tests
```

### 4) Configurações essenciais

**appsettings.Production.json (exemplo)**

```json
{
  "ConnectionStrings": { "Default": "Server=db;Database=saas;User Id=sa;Password=SuaSenha!;TrustServerCertificate=True" },
  "Jwt": { "Key": "<chave-32+caracteres>", "Issuer": "SaaS", "Audience": "SaaS" },
  "Cors": { "Origins": ["https://app.seusaas.com"] },
  "Serilog": { "MinimumLevel": "Information" }
}
```

### 5) Docker Compose (API + DB + Rabbit + Redis + Nginx opcional)

```yaml
version: "3.9"
services:
  db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      SA_PASSWORD: "SuaSenha!"
      ACCEPT_EULA: "Y"
    ports: ["1433:1433"]

  rabbit:
    image: rabbitmq:3-management
    ports: ["5672:5672", "15672:15672"]

  cache:
    image: redis:7
    ports: ["6379:6379"]

  api:
    build: .
    depends_on: [db, rabbit, cache]
    environment:
      ASPNETCORE_ENVIRONMENT: "Production"
      ConnectionStrings__Default: "Server=db;Database=saas;User Id=sa;Password=SuaSenha!;TrustServerCertificate=True"
    ports: ["8080:80"]
```

### 6) GitHub Actions (pipeline básico)

```yaml
name: ci
on: [push]
jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with: { dotnet-version: '8.0.x' }
      - run: dotnet restore
      - run: dotnet build --no-restore -c Release
      - run: dotnet test --no-build -c Release --collect:"XPlat Code Coverage"
      - run: docker build -t seu-org/seu-saas:${{ github.sha }} .
```

### 7) Versionamento de API + Swagger com Auth

```csharp
// Program.cs
builder.Services.AddApiVersioning(o =>
{
    o.DefaultApiVersion = new ApiVersion(1, 0);
    o.AssumeDefaultVersionWhenUnspecified = true;
    o.ReportApiVersions = true;
});

builder.Services.AddSwaggerGen(o =>
{
    o.SwaggerDoc("v1", new() { Title = "SaaS API", Version = "v1" });
    o.AddSecurityDefinition("Bearer", new() {
        Name = "Authorization", Type = SecuritySchemeType.ApiKey,
        Scheme = "Bearer", BearerFormat = "JWT", In = ParameterLocation.Header
    });
    o.AddSecurityRequirement(new() {
      { new() { Reference = new() { Type = ReferenceType.SecurityScheme, Id = "Bearer" } }, new string[]{} }
    });
});
```

### 8) Hardening mínimo (segurança/performance)

* **Rate Limit** (middleware nativo .NET 8).
* **CORS restrito** aos domínios do app.
* **HTTPS + HSTS** e headers de segurança (CSP, `X-Frame-Options`, `X-Content-Type-Options`).
* **Validação** (DataAnnotations/FluentValidation) e **tratamento global de exceções** (ProblemDetails).
* **Cache** (MemoryCache/Redis) para listas e consultas frequentes.

### 9) Checklists finais

**Qualidade**

* [ ] Testes unitários + integração.
* [ ] HealthChecks em `/health` e `/health/ready`.
* [ ] Logs estruturados (correlationId por request).

**Infra**

* [ ] Compose sobe API, DB, Rabbit e Redis sem intervenção.
* [ ] Variáveis sensíveis via secrets/KeyVault.
* [ ] Build reprodutível via Dockerfile.

**Funcionais**

* [ ] Auth JWT + Refresh token funcionando.
* [ ] CQRS em módulos críticos.
* [ ] Eventos publicados/consumidos.
* [ ] SignalR notificando somente o tenant/usuário correto.

### 10) Erros comuns

* Falta de isolamento por tenant (vazamento de dados!).
* Misturar responsabilidades (quebre por módulos e camadas).
* Não monitorar jobs e consumidores (visibilidade baixa de falhas).

### 11) Rubrica de avaliação (o que garante que está “pronto”)

* **A**: Passa em todos os testes, zero vulnerabilidades críticas, deploy automatizado, observabilidade OK.
* **B**: Passa em testes, deploy manual, logs básicos.
* **C**: Falhas intermitentes, sem automação, sem métricas.

---

## Próximo passo

Quando finalizar as tarefas desta etapa, me diga **“pronto etapa 10”**. Se quiser, eu preparo um **plano de execução do Projeto Final** com sprints de 1 semana, épicos, tarefas e critérios de aceite.
