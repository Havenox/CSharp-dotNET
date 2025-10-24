# ETAPA 9 — Testes e Deploy (AULA COMPLETA)

[💬 **Chat** 💬](https://chatgpt.com/share/68fb3b23-dd50-800e-a66b-626c24f1d00c)

> **Objetivo da etapa:** garantir qualidade, estabilidade e capacidade de entrega contínua. Ao final, você terá uma API .NET containerizada, testada (unitário + integração) e publicada com HTTPS.

---

## Visão Geral (o Avô)

* **Testes unitários (xUnit + Moq)**
* **Testes de integração (EF Core InMemory)**
* **Containerização com Docker e Docker Compose**
* **Deploy (Azure, Render, Railway ou VPS + Nginx Proxy Manager)**
* **Mini-projeto final:** API CRUD com JWT, testada e publicada em um ambiente real

> **Pré-requisitos:** concluir etapas 1–8, ter um projeto Web API com Controllers, EF Core, JWT, Swagger e logs.

---

## 🧩 Passo 1 — Testes Unitários com xUnit

### 1.1 O que é e por que testar

* **Teste unitário:** valida **uma unidade** de código (método/classe) de forma **isolada**.
* **Benefícios:** confiança em refactors, documentação viva, regressões evitadas.
* **Regra de ouro:** *Rápidos, Isolados, Determinísticos.*

### 1.2 Criando o projeto de testes

```bash
# na solução raiz
 dotnet new xunit -n MeuProjeto.Tests
 dotnet sln add MeuProjeto.Tests/MeuProjeto.Tests.csproj
 dotnet add MeuProjeto.Tests reference MeuProjeto.API/MeuProjeto.API.csproj
```

> **Dica:** mantenha nomes consistentes (`MeuProjeto.API`, `MeuProjeto.Domain`, etc.).

### 1.3 Anatomia de um teste com xUnit

* Atributos principais:

  * `[Fact]` — teste único
  * `[Theory]` + `[InlineData]` — parametrizado
* Assertivas comuns: `Assert.Equal`, `Assert.NotNull`, `Assert.True`, `Assert.Throws<T>()`.

### 1.4 Exemplo prático (testando uma regra de negócio)

```csharp
// MeuProjeto.Tests/ProdutoServiceTests.cs
using Xunit;
using MeuProjeto.Application;
using MeuProjeto.Domain;

public class ProdutoServiceTests
{
    [Fact]
    public void CalcularPrecoComDesconto_Deve_AplicarDescontoValido()
    {
        // arrange
        var service = new ProdutoService(null!); // dependência será mockada no Passo 2
        var preco = 100m;
        var descontoPercentual = 10m;

        // act
        var final = service.CalcularPrecoComDesconto(preco, descontoPercentual);

        // assert
        Assert.Equal(90m, final);
    }

    [Theory]
    [InlineData(-1)]
    [InlineData(101)]
    public void CalcularPrecoComDesconto_Deve_Lancar_ParaPercentualInvalido(decimal perc)
    {
        var service = new ProdutoService(null!);
        Assert.Throws<ArgumentOutOfRangeException>(() => service.CalcularPrecoComDesconto(100m, perc));
    }
}
```

### 1.5 Boas práticas

* **AAA (Arrange-Act-Assert)**: organize mentalmente os blocos dos testes.
* **Um cenário por teste**: facilita leitura e manutenção.
* **Sem I/O real**: nada de rede, arquivos ou DB nos *unit tests*.

### 1.6 Checklist de conclusão

* [ ] Projeto xUnit criado e referenciado
* [ ] Pelo menos 5 testes unitários cobrindo regras de negócio
* [ ] Execução local com `dotnet test`

---

## 🧩 Passo 2 — Mocking com Moq

### 2.1 Quando e por que mockar

* Substitui dependências **externas** (repositórios, gateways, serviços HTTP) por **dublês** controláveis.
* Permite focar **somente** na lógica da classe sob teste.

### 2.2 Instalando o Moq

```bash
 dotnet add MeuProjeto.Tests package Moq
```

### 2.3 Exemplo (mockando um repositório)

```csharp
// MeuProjeto.Tests/ProdutoServiceComMoqTests.cs
using Xunit;
using Moq;
using MeuProjeto.Domain;
using MeuProjeto.Application;

public class ProdutoServiceComMoqTests
{
    [Fact]
    public async Task ObterPorId_Deve_RetornarProduto_QuandoExiste()
    {
        var repo = new Mock<IProdutoRepository>();
        repo.Setup(r => r.GetByIdAsync(1))
            .ReturnsAsync(new Produto { Id = 1, Nome = "Teste", Preco = 50m });

        var service = new ProdutoService(repo.Object);
        var produto = await service.ObterPorIdAsync(1);

        Assert.NotNull(produto);
        Assert.Equal(1, produto!.Id);
    }

    [Fact]
    public async Task Criar_Deve_ChamarAddAsync_UmaVez()
    {
        var repo = new Mock<IProdutoRepository>();
        var service = new ProdutoService(repo.Object);

        await service.CriarAsync(new Produto { Nome = "Novo", Preco = 10m });

        repo.Verify(r => r.AddAsync(It.IsAny<Produto>()), Times.Once);
    }
}
```

### 2.4 Erros comuns

* **NRE por Setup incorreto**: confira o `Returns`/`ReturnsAsync`.
* **Verificar chamadas com parâmetros específicos**: use `It.Is<T>(predicate)`.

### 2.5 Checklist de conclusão

* [ ] Moq instalado e funcionando
* [ ] Pelo menos 3 testes usando `Mock<>`
* [ ] Cobertura de cenários de sucesso e erro (ex.: item não encontrado)

---

## 🧩 Passo 3 — Testes de Integração (EF Core InMemory)

### 3.1 Objetivo

* Validar a **integração** entre camadas (Repository ↔ DbContext ↔ Service ↔ Controller) **sem** tocar no banco real.

### 3.2 Instalar provider InMemory

```bash
 dotnet add MeuProjeto.Tests package Microsoft.EntityFrameworkCore.InMemory
```

### 3.3 Sobe o contexto em memória e testa fluxo real

```csharp
// MeuProjeto.Tests/ProdutosIntegrationTests.cs
using Xunit;
using Microsoft.EntityFrameworkCore;
using MeuProjeto.Infrastructure;
using MeuProjeto.Domain;
using MeuProjeto.Application;

public class ProdutosIntegrationTests
{
    private AppDbContext BuildContext()
    {
        var options = new DbContextOptionsBuilder<AppDbContext>()
            .UseInMemoryDatabase(databaseName: Guid.NewGuid().ToString())
            .Options;
        return new AppDbContext(options);
    }

    [Fact]
    public async Task CRUD_Produto_Com_InMemory_Deve_Funcionar()
    {
        using var ctx = BuildContext();
        var repo = new ProdutoRepository(ctx);
        var service = new ProdutoService(repo);

        // Create
        var criado = await service.CriarAsync(new Produto { Nome = "Camisa", Preco = 79.9m });
        Assert.True(criado.Id > 0);

        // Read
        var achado = await service.ObterPorIdAsync(criado.Id);
        Assert.NotNull(achado);

        // Update
        achado!.Preco = 69.9m;
        await service.AtualizarAsync(achado);

        // Delete
        await service.ExcluirAsync(achado.Id);
        var apagado = await service.ObterPorIdAsync(achado.Id);
        Assert.Null(apagado);
    }
}
```

### 3.4 Boas práticas

* Gera **novo DB por teste** (`Guid.NewGuid()`), evita “vazamento” de dados entre testes.
* Popule dados no *Arrange* para cenários complexos.

### 3.5 Checklist de conclusão

* [ ] Provider InMemory instalado
* [ ] Pelo menos 1 teste de integração CRUD completo
* [ ] Nenhuma dependência do banco real ou variáveis locais

---

## 🧩 Passo 4 — Docker (containerização da API)

### 4.1 Conceitos

* **Imagem:** snapshot do ambiente + app (imutável)
* **Container:** instância da imagem (executável)
* **Benefício:** ambiente reproduzível e portável

### 4.2 Dockerfile para Web API .NET 8

```dockerfile
# Dockerfile (na raiz do projeto API)
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 80

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY . .
RUN dotnet restore
RUN dotnet publish -c Release -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "MeuProjeto.API.dll"]
```

### 4.3 Build e run

```bash
docker build -t minhaapi:latest .
docker run -d -p 8080:80 --name minhaapi minhaapi:latest
```

Acesse: `http://localhost:8080`

### 4.4 Dicas e problemas comuns

* **Porta não abre:** confira firewall e `EXPOSE`/`-p` corretos.
* **Variáveis de ambiente:** use `-e` no `docker run` ou `docker-compose.yml`.

### 4.5 Checklist de conclusão

* [ ] Dockerfile criado e build concluído
* [ ] Container rodando localmente
* [ ] Swagger acessível via navegador

---

## 🧩 Passo 5 — Docker Compose (API + Banco)

### 5.1 Por que usar Compose?

* Orquestra **múltiplos containers** (API, DB, Redis) com um arquivo declarativo.

### 5.2 Arquivo `docker-compose.yml`

```yaml
version: "3.9"
services:
  db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      SA_PASSWORD: "MinhaSenha123!"
      ACCEPT_EULA: "Y"
    ports:
      - "1433:1433"
    volumes:
      - mssqldata:/var/opt/mssql

  api:
    build: .
    depends_on:
      - db
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
      - ConnectionStrings__DefaultConnection=Server=db;Database=MeuDb;User=sa;Password=MinhaSenha123!;TrustServerCertificate=True
    ports:
      - "8080:80"

volumes:
  mssqldata:
```

### 5.3 Subindo tudo

```bash
docker compose up -d
```

* Teste a conexão da API com o DB: Swagger `GET /health` (se tiver health checks) ou CRUD normal.

### 5.4 Checklist de conclusão

* [ ] Compose funcionando (API + DB)
* [ ] Volume persistindo dados
* [ ] Variáveis de ambiente configuradas

---

## 🧩 Passo 6 — Deploy em Ambiente Real

### 6.1 Opções de hospedagem

* **Azure App Service:** fácil CI/CD, *pay-as-you-go*.
* **Render/Railway:** simples, *free tiers* limitados.
* **VPS Linux + Nginx Proxy Manager (NPM):** controle total, custo baixo.

> **Sugestão para iniciantes:** VPS + Docker + NPM oferece flexibilidade e aprendizado prático.

### 6.2 Fluxo de deploy manual (VPS)

1. **Enviar imagem/artefatos**

```bash
docker build -t minhaapi:latest .
docker save minhaapi:latest | gzip > minhaapi.tar.gz
scp minhaapi.tar.gz usuario@meu-servidor:/home/usuario/
```

2. **Carregar e executar no servidor**

```bash
ssh usuario@meu-servidor
sudo docker load -i minhaapi.tar.gz
sudo docker run -d --name minhaapi -p 8080:80 \
  -e ASPNETCORE_ENVIRONMENT=Production \
  -e ConnectionStrings__DefaultConnection="Server=localhost;Database=MeuDb;User=sa;Password=MinhaSenha123!;TrustServerCertificate=True" \
  minhaapi:latest
```

3. **Configurar proxy reverso (Nginx Proxy Manager)**

   * Crie um *Proxy Host* apontando `meudominio.com → http://127.0.0.1:8080`.
   * Ative **SSL** com Let’s Encrypt e force HTTPS.

### 6.3 Deploy com Docker Compose no servidor

```bash
scp docker-compose.yml usuario@meu-servidor:/home/usuario/
ssh usuario@meu-servidor
sudo docker compose up -d
```

### 6.4 Variáveis sensíveis

* Use **secrets**/variáveis de ambiente no provedor.
* Nunca versione chaves/connection strings.

### 6.5 Checklist de conclusão

* [ ] API publicada e acessível por domínio próprio (HTTPS)
* [ ] Logs e health OK
* [ ] Persistência do banco confirmada

---

## 🔧 Apêndice A — Pipeline CI/CD (GitHub Actions) **(Opcional, Recomendado)**

### A.1 Workflow básico (.NET + Docker)

```yaml
name: ci-cd
on:
  push:
    branches: [ "main" ]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '8.0.x'
      - name: Restore
        run: dotnet restore
      - name: Test
        run: dotnet test --no-build --verbosity normal
      - name: Build Docker image
        run: |
          docker build -t ghcr.io/${{ github.repository }}/minhaapi:latest .
      - name: Login GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Push image
        run: docker push ghcr.io/${{ github.repository }}/minhaapi:latest
```

> Depois, faça o **pull** e **deploy** no servidor apontando para `ghcr.io/.../minhaapi:latest`.

---

## 🧪 Dicas de Troubleshooting

* **`System.InvalidOperationException: Unable to resolve service for type`**

  * Registre o serviço no DI: `builder.Services.AddScoped<IMeuService, MeuService>();`
* **`JwtBearer` não autentica no Swagger**

  * Adicione `AddSecurityDefinition` + `AddSecurityRequirement` no Swagger e prefixe o token com `Bearer`.
* **Erro de conexão com DB dentro do container**

  * No Compose, use `Server=db` (nome do serviço) em vez de `localhost`.
* **Porta ocupada**

  * Pare containers antigos: `docker ps -a` → `docker rm -f <id>`; ajuste mapeamento `-p`.

---

## ✅ Mini-projeto da Etapa — API CRUD com JWT em container Docker

### Descrição geral

API completa com autenticação JWT, testada e publicada em ambiente real (VPS ou PaaS). Inclui testes unitários e de integração, Dockerfile e docker-compose.

### Requisitos funcionais

1. **Testes unitários** cobrindo regras de negócio principais.
2. **Testes de integração** com EF Core InMemory para CRUD.
3. **Dockerfile** funcional para build da API.
4. **docker-compose** com SQL Server + API (variáveis por env).
5. **Deploy** em VPS/Render/Railway com **HTTPS**.
6. **Swagger** acessível no ambiente público (rota `/swagger`).

### Critérios de aceitação

* [ ] `dotnet test` passa local e no CI
* [ ] `docker compose up -d` sobe API + DB e CRUD funciona
* [ ] Domínio responde em HTTPS; autenticação JWT válida
* [ ] Logs registram requisições e erros

### Entregáveis

* `MeuProjeto.API/` (código fonte)
* `MeuProjeto.Tests/` (unit + integração)
* `Dockerfile` (raiz da API)
* `docker-compose.yml` (raiz do repo)
* `README.md` com instruções de run e deploy

---

## 📚 Checklist final da ETAPA 9

* [ ] Unit tests (xUnit) criados e executando
* [ ] Mocks (Moq) cobrindo fluxos críticos
* [ ] Integração (InMemory) validando CRUD
* [ ] Dockerfile buildando imagem
* [ ] Compose orquestrando API + DB com volumes
* [ ] Deploy feito (HTTPS via NPM/Let’s Encrypt ou PaaS)
* [ ] (Opcional) CI/CD empurrando imagem para registry

---

### Próximo passo

Quando finalizar esta etapa, **responda “sim”** para eu liberar a **ETAPA 10 — Avançado/Profissional** como aulas passo a passo (CQRS, Event-driven, SignalR, gRPC/GraphQL e Multi-tenant).
