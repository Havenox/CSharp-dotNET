# Roteiro Completo de Desenvolvimento .NET + Web API

## 🔹 [ETAPA 1 — Fundamentos essenciais de C# e .NET](./01%20-%20Fundamentos%20essenciais%20de%20C#%20e%20.NET.md)

**Objetivo:** Dominar a linguagem e os conceitos base antes de entrar no desenvolvimento web.

**Aprender e praticar:**

* Tipos de dados, condicionais, loops, arrays e listas.
* Programação orientada a objetos (POO): classes, herança, interfaces, polimorfismo, abstração.
* Namespaces, assemblies e estrutura de projetos.
* Async/await e tarefas assíncronas.
* Exceções (try/catch), logs simples e boas práticas de código limpo.

**Mini projeto:**

> Sistema de controle de estoque em console (CRUD de produtos, salvar em JSON local).

[💬 **Chat** 💬](https://chatgpt.com/share/68fb3a35-0528-800e-ac85-be702512b656)

---

## 🔹 [ETAPA 2 — Fundamentos de ASP.NET Core Web API](./02%20-%20Fundamentos%20de%20ASP.NET%20Core%20Web%20API.md)

**Objetivo:** Entender controllers, rotas e respostas HTTP.

**Aprender e praticar:**

* Criar projeto: `dotnet new webapi`.
* Entender `Program.cs`, pipeline de middlewares.
* Criar Controllers com `[ApiController]` e `[Route]`.
* Testar endpoints com Postman/Insomnia.
* Retornar códigos corretos (`Ok()`, `Created()`, `NotFound()`, `BadRequest()`).

**Mini projeto:**

> API de tarefas (To-Do API) simples, dados salvos em lista na memória.

[💬 **Chat** 💬](https://chatgpt.com/share/68fb3a6e-c124-800e-94e6-2a806e4cd8f3)

---

## 🔹 [ETAPA 3 — DTOs e boas práticas de arquitetura](./03%20-%20DTOs%20e%20boas%20práticas%20de%20arquitetura.md)

**Objetivo:** Estruturar o código para crescer de forma organizada.

**Aprender e praticar:**

* DTOs para entrada e saída.
* Separação em camadas: Domain, Application, Infrastructure, Presentation.
* AutoMapper ou Mapster para mapear entidades ↔ DTOs.
* Injeção de dependência (`builder.Services.AddScoped<>()`).
* Services e Repositories.

**Mini projeto:**

> CRUD completo de usuários (sem banco), usando DTOs e Services.

[💬 **Chat** 💬](https://chatgpt.com/share/68fb3a80-dca0-800e-b9bc-b84139702765)

---

## 🔹 [ETAPA 4 — Banco de Dados + Entity Framework Core](./04%20-%20Banco%20de%20Dados%20+%20Entity%20Framework%20Core.md)

**Objetivo:** Persistir dados e entender o ORM.

**Aprender e praticar:**

* Instalar EF Core (`Microsoft.EntityFrameworkCore.SqlServer`, `Tools`, `Design`).
* Criar `DbContext` e classes de entidade.
* Criar e aplicar migrations (`Add-Migration`, `Update-Database`).
* Fazer consultas com LINQ (`Where`, `Select`, `Include`).
* Criar repositórios genéricos.

**Mini projeto:**

> API de cadastro de produtos com banco SQL Server local.

[💬 **Chat** 💬](https://chatgpt.com/share/68fb3a8f-5054-800e-aa00-6405250ee9e9)

---

## 🔹 [ETAPA 5 — Autenticação e Autorização (JWT)](./05%20-%20Autenticação%20e%20Autorização%20(JWT).md)

[💬 **Chat** 💬](https://chatgpt.com/share/68fb3ae4-360c-800e-acb2-9befca9740a0)

**Objetivo:** Proteger rotas e implementar login real.

**Aprender e praticar:**

* Criar login com verificação de usuário e senha (hash com BCrypt).
* Gerar token JWT (`System.IdentityModel.Tokens.Jwt`).
* Validar token e usar `[Authorize]`.
* Criar endpoints públicos e privados.

**Mini projeto:**

> API de usuários com login JWT, refresh token e roles (admin, editor).

[💬 **Chat** 💬](https://chatgpt.com/share/68fb3ae4-360c-800e-acb2-9befca9740a0)

---

## 🔹 [ETAPA 6 — Recursos avançados da API](./06%20-%20Recursos%20avançados%20da%20API.md)

[💬 **Chat** 💬](https://chatgpt.com/share/68fb3af3-cba4-800e-8e80-bf57a17526de)

**Objetivo:** Preparar o backend para uso real.

**Aprender e praticar:**

* Paginação (`page`, `pageSize`).
* Filtros e ordenação dinâmicos.
* CORS (`builder.Services.AddCors()`).
* Tratamento global de exceções (`UseExceptionHandler` ou middleware custom).
* Logs com Serilog.
* Documentação com Swagger.

**Mini projeto:**

> API de catálogo de filmes com paginação, filtro e documentação Swagger.

[💬 **Chat** 💬](https://chatgpt.com/share/68fb3af3-cba4-800e-8e80-bf57a17526de)

---

## 🔹 [ETAPA 7 — Segurança e performance](./07%20-%20Segurança%20e%20performance.md)

**Objetivo:** Proteger e otimizar.

**Aprender e praticar:**

* Rate limiting (middleware nativo do .NET 8).
* Validação de dados com `[Required]`, `[StringLength]`.
* HTTPS obrigatório e HSTS.
* Cache em memória (`IMemoryCache`).
* Headers de segurança (CSP, X-Frame-Options).

**Mini projeto:**

> API de posts com rate limit e cache.

[💬 **Chat** 💬](https://chatgpt.com/share/68fb3b0c-77e4-800e-90de-5e1fc871749f)

---

## 🔹 [ETAPA 8 — Integrações e serviços](./08%20-%20Integrações%20e%20serviços.md)

**Objetivo:** Comunicar com o mundo externo.

**Aprender e praticar:**

* HttpClient e HttpClientFactory.
* Upload e download de arquivos.
* Envio de e-mails via SMTP.
* Jobs em segundo plano (`IHostedService`, Hangfire).

**Mini projeto:**

> API de upload de imagens com e-mail de confirmação assíncrono.

[💬 **Chat** 💬](https://chatgpt.com/share/68fb3b17-be54-800e-af3e-223830158415)

---

## 🔹 [ETAPA 9 — Testes e Deploy](./09%20-%20Testes%20e%20Deploy.md)

**Objetivo:** Garantir qualidade e levar ao ar.

**Aprender e praticar:**

* Testes unitários (xUnit + Moq).
* Testes de integração com banco em memória.
* Publicar com Docker (`Dockerfile`, `docker-compose`).
* Deploy no Azure, Render, ou VPS Linux com Nginx Proxy Manager.

**Mini projeto:**

> Deploy completo de uma API CRUD com JWT em contêiner Docker.

[💬 **Chat** 💬](https://chatgpt.com/share/68fb3b23-dd50-800e-a66b-626c24f1d00c)

---

## 🔹 [ETAPA 10 — Avançado / Profissional](./10%20-%20Avançado%20-%20Profissional.md)

**Objetivo:** Habilidades de alto nível e arquitetura moderna.

**Aprender e praticar:**

* CQRS + MediatR.
* Event-driven (RabbitMQ, Kafka).
* SignalR (tempo real).
* gRPC ou GraphQL.
* Multi-tenancy e modularidade.

**Projeto final:**

> Sistema completo SaaS RESTful, com:
>
> * Auth JWT + Refresh
> * EF Core + Migrations
> * Swagger
> * Paginação, filtros
> * Cache + Rate limit
> * Docker + CI/CD
> * Deploy em ambiente produtivo.


[💬 **Chat** 💬](https://chatgpt.com/share/68fb3b31-4e80-800e-8b5a-6d0014b98e6f)
