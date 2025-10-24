# ETAPA 2 — Fundamentos de ASP.NET Core Web API

[💬 **Chat** 💬](https://chatgpt.com/share/68fb3a6e-c124-800e-94e6-2a806e4cd8f3)

> **Formato:** Aula completa, passo a passo, em Markdown.
> **Objetivo geral:** Entender o que é uma API, dominar a estrutura base do ASP.NET Core, controllers, rotas e respostas HTTP, e criar uma API simples funcional (To‑Do API) para praticar.

---

## 🧭 Visão Geral da Etapa (Avô)

**Você vai aprender a:**

* Criar um projeto Web API com `dotnet new webapi`.
* Entender o `Program.cs` e o pipeline de **middlewares**.
* Criar **Controllers** e rotas anotadas com atributos.
* Testar endpoints com **Postman** / **Insomnia**.
* Retornar **códigos HTTP** corretos (`200`, `201`, `204`, `400`, `404`).

**Mini‑projeto:** uma **To‑Do API** com armazenamento em memória.

---

# 🧑‍🏫 AULA 1 – Criando o projeto e entendendo a estrutura

### 1. O que é uma Web API e para que serve

* **API (Application Programming Interface)**: camada que expõe **recursos** (dados/ações) via HTTP para outros sistemas/clients (web, mobile, serviços).
* **REST**: estilo arquitetural. Na Web API, geralmente aplicamos princípios REST (recursos, métodos HTTP, status codes, representações JSON).

> **Contraste rápido**
>
> * **Web API**: foca em **servir dados** (JSON), sem views.
> * **MVC**: tem **Controllers + Views** (HTML Razor) para renderizar páginas.
> * **Minimal API**: define rotas diretamente no `Program.cs`, sem classes `Controller` – útil para serviços pequenos.

---

### 2. Criando o projeto

```bash
# Cria solução (opcional, mas recomendado)
dotnet new sln -n TodoSolution

# Cria o projeto Web API
dotnet new webapi -n TodoApi

# Adiciona o projeto à solução
dotnet sln TodoSolution.sln add TodoApi/TodoApi.csproj

# Executa a API (de dentro da pasta do projeto)
cd TodoApi
dotnet run
```

Acesse: `https://localhost:<porta>/weatherforecast` (endpoint gerado pelo template).

---

### 3. Estrutura gerada automaticamente (o que é cada arquivo)

* **`Program.cs`**: ponto de entrada do app. Onde registramos serviços (`builder.Services`) e montamos o pipeline (`app.Use...`).
* **`Controllers/WeatherForecastController.cs`**: exemplo de controller/rota.
* **`appsettings.json`**: configurações (ex.: connection strings, chaves JWT, flags).
* **`appsettings.Development.json`**: override para ambiente de dev.
* **`Properties/launchSettings.json`**: perfis de execução (IIS Express, `httpsPort`, variáveis local).
* **`TodoApi.csproj`**: metadados do projeto (target framework, pacotes NuGet, etc.).

> **Kestrel**: servidor web embutido do .NET que processa as requisições.

---

### 4. Prática guiada

1. Rode `dotnet run` e confirme o endpoint `/weatherforecast`.
2. Abra cada arquivo citado e escreva um **resumo de 1–2 linhas** do papel dele.

> **Checklist de conclusão da Aula 1**
>
> * [ ] Consigo rodar o projeto e acessar `/weatherforecast`.
> * [ ] Sei o que são `Program.cs`, `appsettings.json` e `launchSettings.json`.
> * [ ] Entendo a diferença entre Web API, MVC e Minimal API.

---

# 🧑‍🏫 AULA 2 – Program.cs e o Pipeline de Middlewares

### 1. O que é o pipeline

* Cada requisição **entra** e **atravessa** uma cadeia de **middlewares** (autenticação, roteamento, logs, CORS, etc.).
* A **ordem importa**: quem vem antes pode influenciar quem vem depois (ex.: autenticação precisa vir antes de autorização).

### 2. Seções principais do `Program.cs`

```csharp
var builder = WebApplication.CreateBuilder(args);
// 1) Registrar serviços
builder.Services.AddControllers();
// builder.Services.AddCors(); // Exemplo
// builder.Services.AddSwaggerGen(); // Exemplo

var app = builder.Build();

// 2) Montar o pipeline de middlewares
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseRouting();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

> **Memorize**: `builder.Services` (**configuração** de serviços) vs `app.Use...` (**execução**/pipeline).

### 3. Criando um middleware customizado de exemplo

```csharp
app.Use(async (context, next) =>
{
    Console.WriteLine($"➡️ {DateTime.Now:HH:mm:ss} {context.Request.Method} {context.Request.Path}");
    await next();
    Console.WriteLine($"⬅️ {DateTime.Now:HH:mm:ss} {context.Response.StatusCode}");
});
```

### 4. Prática guiada

* Adicione `app.UseHttpsRedirection()` e verifique o redirecionamento.
* Crie o middleware acima e **observe** a ordem das mensagens no console ao chamar endpoints.

> **Checklist de conclusão da Aula 2**
>
> * [ ] Sei o que é um middleware e por que a ordem importa.
> * [ ] Sei configurar serviços vs montar o pipeline.
> * [ ] Consegui criar e testar um middleware custom.

---

# 🧑‍🏫 AULA 3 – Controllers, Rotas e Retornos

### 1. Anatomia de um Controller

* **`[ApiController]`**: liga validação automática do **ModelState** e binding mais seguro.
* **`[Route("api/[controller]")]`**: rota base (substitui `[controller]` por `Tarefas` se a classe for `TarefasController`).
* **Ações**: métodos marcados com `[HttpGet]`, `[HttpPost]`, etc.
* **Retornos**: usar `ActionResult<T>` e helpers como `Ok()`, `Created()`, `NotFound()`.

### 2. Exemplo – `TarefasController`

```csharp
using Microsoft.AspNetCore.Mvc;

namespace TodoApi.Controllers
{
    [ApiController]
    [Route("api/[controller]")]
    public class TarefasController : ControllerBase
    {
        private static readonly List<string> _tarefas = new();

        [HttpGet]
        public ActionResult<List<string>> Get() => Ok(_tarefas);

        [HttpPost]
        public ActionResult Add([FromBody] string nome)
        {
            if (string.IsNullOrWhiteSpace(nome))
                return BadRequest(new { message = "Nome da tarefa é obrigatório." });

            _tarefas.Add(nome);
            // Como não temos rota específica do recurso, retornamos Created com body
            return Created(string.Empty, new { nome });
        }
    }
}
```

> **Boas práticas**
>
> * Use **DTOs** para entradas/saídas (mesmo que simples) – veremos melhor nas próximas etapas.
> * Valide entradas e **nunca** retorne exceptions cruas.

### 3. Prática guiada

* Crie o controller acima.
* Teste `GET /api/tarefas` e `POST /api/tarefas`.

> **Checklist de conclusão da Aula 3**
>
> * [ ] Sei criar um controller com rotas via atributos.
> * [ ] Sei retornar `Ok`, `Created`, `BadRequest` corretamente.
> * [ ] Testei manualmente os endpoints do controller.

---

# 🧑‍🏫 AULA 4 – Testando com Postman / Insomnia

### 1. Conceitos essenciais

* **Métodos HTTP**: `GET` (buscar), `POST` (criar), `PUT` (atualizar), `DELETE` (remover).
* **Headers**: `Content-Type: application/json` ao enviar JSON.
* **Body**: formato **raw JSON** no `POST/PUT`.
* **Status Codes** comuns:

  * `200 OK`, `201 Created`, `204 No Content`
  * `400 Bad Request`, `404 Not Found`, `500 Internal Server Error`

### 2. Roteiro de testes (passo a passo)

1. **GET** `http://localhost:xxxx/api/tarefas` → deve retornar `[]` inicialmente.
2. **POST** `http://localhost:xxxx/api/tarefas` com body:

```json
"Estudar ASP.NET Core"
```

3. **GET** novamente → deve retornar `[
     "Estudar ASP.NET Core"
   ]`.

> **Dica:** crie uma **Collection** no Postman com requests salvos (facilita regressão).

### 3. Erros comuns e como evitar

* **415 Unsupported Media Type** → faltou `Content-Type: application/json`.
* **400 Bad Request** em body simples → garanta JSON válido (inclusive aspas) e/ou use DTO.

> **Checklist de conclusão da Aula 4**
>
> * [ ] Sei configurar e enviar requisições no Postman/Insomnia.
> * [ ] Mapeei códigos de status esperados para cada operação.

---

# 🧑‍🏫 AULA 5 – Boas práticas de respostas HTTP

### 1. Mapear ações → status codes

* **Criar**: `POST` → geralmente `201 Created` (com **Location** do novo recurso).
* **Atualizar**: `PUT` → `200 OK` (retornando o recurso) ou `204 No Content`.
* **Remover**: `DELETE` → `204 No Content` se sucesso.
* **Buscar**: `GET` → `200 OK` ou `404 Not Found` se não existir.
* **Erro de validação**: `400 Bad Request` com detalhes.

### 2. Validando entrada: `[FromBody]` e `[FromQuery]`

```csharp
[HttpGet("buscar")]
public ActionResult Buscar([FromQuery] string termo)
{
    if (string.IsNullOrWhiteSpace(termo))
        return BadRequest(new { message = "Informe um termo para busca." });

    // ...
    return Ok(new { resultados = Array.Empty<object>() });
}
```

### 3. Melhorando o controller de tarefas (com DTO)

```csharp
public record TarefaDto(int Id, string Nome, bool Concluida);
public record CriarTarefaDto(string Nome);
public record AtualizarTarefaDto(string Nome, bool Concluida);

[ApiController]
[Route("api/[controller]")]
public class TarefasController : ControllerBase
{
    private static readonly List<TarefaDto> _tarefas = new();
    private static int _id = 1;

    [HttpGet]
    public ActionResult<IEnumerable<TarefaDto>> Listar() => Ok(_tarefas);

    [HttpPost]
    public ActionResult<TarefaDto> Criar([FromBody] CriarTarefaDto dto)
    {
        if (dto is null || string.IsNullOrWhiteSpace(dto.Nome))
            return BadRequest(new { message = "Nome da tarefa é obrigatório." });

        var tarefa = new TarefaDto(_id++, dto.Nome.Trim(), false);
        _tarefas.Add(tarefa);

        // Ideal: Location apontando para GET /api/tarefas/{id}
        return Created($"/api/tarefas/{tarefa.Id}", tarefa);
    }

    [HttpPut("{id:int}")]
    public IActionResult Atualizar(int id, [FromBody] AtualizarTarefaDto dto)
    {
        var idx = _tarefas.FindIndex(t => t.Id == id);
        if (idx < 0) return NotFound(new { message = "Tarefa não encontrada." });

        _tarefas[idx] = _tarefas[idx] with { Nome = dto.Nome, Concluida = dto.Concluida };
        return NoContent();
    }

    [HttpDelete("{id:int}")]
    public IActionResult Remover(int id)
    {
        var removed = _tarefas.RemoveAll(t => t.Id == id) > 0;
        return removed ? NoContent() : NotFound(new { message = "Tarefa não encontrada." });
    }

    [HttpPatch("{id:int}/concluir")]
    public IActionResult Concluir(int id)
    {
        var tarefa = _tarefas.FirstOrDefault(t => t.Id == id);
        if (tarefa is null) return NotFound(new { message = "Tarefa não encontrada." });
        var atualizada = tarefa with { Concluida = true };
        _tarefas[_tarefas.FindIndex(t => t.Id == id)] = atualizada;
        return Ok(atualizada);
    }
}
```

> **Observações**
>
> * Usamos **records** para DTOs (imutáveis, concisos) – pode usar `class` se preferir.
> * `Created(location, body)` informa ao client onde recuperar o recurso criado.

> **Checklist de conclusão da Aula 5**
>
> * [ ] Sei escolher o status code adequado por ação.
> * [ ] Sei validar entradas com `[FromBody]`/`[FromQuery]`.
> * [ ] Refatorei para usar DTO e rotas mais RESTful.

---

# 🧪 LAB – Mini‑Projeto: To‑Do API (Memória)

### Descrição

Crie uma API para gerenciar **tarefas** em memória, com CRUD completo e códigos HTTP apropriados.

### Requisitos mínimos

* `GET /api/tarefas` → listar todas.
* `POST /api/tarefas` → criar nova.
* `PUT /api/tarefas/{id}` → atualizar nome/estado.
* `DELETE /api/tarefas/{id}` → remover.
* Armazenamento em `List<TarefaDto>` estática (apenas nesta etapa).

### Extras opcionais

* Campo `bool Concluida` e rota `PATCH /api/tarefas/{id}/concluir`.
* Mensagens padronizadas para erros (ex.: `{ message: "..." }`).
* Coleção do Postman exportada (provas de teste).

### Critérios de qualidade

* **Status codes** corretos (`201` ao criar; `404` ao não encontrar; `204` ao atualizar/remover sem body).
* **Validação**: rejeitar entrada inválida com `400` + mensagem.
* **Organização**: controller enxuto e nomes claros.

---

## 🧩 Erros comuns (e correções rápidas)

1. **415 Unsupported Media Type** → faltou `Content-Type: application/json`.
2. **400 Bad Request** com string no body → envolva em **aspas** (JSON válido) ou use DTO.
3. **405 Method Not Allowed** → rota/atributo HTTP incorreto (confira `[HttpPost]`, `[HttpPut]`, etc.).
4. **404 Not Found** → endpoint/rota divergente do `[Route]`.
5. **HTTPS obrigatório** → `UseHttpsRedirection()` ativa redirecionamento; ajuste porta no `launchSettings.json`.

---

## 🧪 Auto‑avaliação (Quick Quiz)

* O que o atributo `[ApiController]` habilita automaticamente?
* Quando devo retornar `201 Created` vs `200 OK`?
* Qual a diferença entre `builder.Services` e `app.Use...` no `Program.cs`?
* Por que usar DTO em vez de expor diretamente as entidades?

---

## ✅ Conclusão da Etapa 2

Se você completou os checklists e o lab, você está pronto para seguir.

> **Próximo passo sugerido (Etapa 3):** Introduzir **DTOs formais**, separar o projeto em **camadas**, configurar **AutoMapper/Mapster**, e criar **Services/Repositories** (mantendo ainda em memória), preparando terreno para o EF Core.

---

### Anexos úteis (opcional)

* Esqueleto de `launchSettings.json` com HTTPS.
* Snippets de `HttpClient`/Coleção Postman (a completar nas próximas etapas).
