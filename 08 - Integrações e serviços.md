# 🧩 ETAPA 8 — Integrações e Serviços

[💬 **Chat** 💬](https://chatgpt.com/share/68fb3b17-be54-800e-af3e-223830158415)

## 🎯 Objetivo

Aprender a consumir APIs externas, fazer upload/download de arquivos, enviar e-mails automatizados e executar tarefas em segundo plano. Essas são habilidades essenciais para qualquer backend real que interage com sistemas externos e executa rotinas automáticas.

---

## 📘 Aula 1 — HttpClient e HttpClientFactory

### 🔍 Conceitos Fundamentais

O **HttpClient** é a classe usada no .NET para realizar requisições HTTP — como GET, POST, PUT e DELETE — a outros serviços e APIs.

No entanto, instanciar diretamente `HttpClient` em cada requisição pode causar **vazamento de conexões (socket exhaustion)**, pois cada instância cria uma nova conexão TCP. Para resolver isso, o .NET oferece o **HttpClientFactory**, que gerencia as conexões de forma eficiente e segura.

### 🧠 Estrutura da Requisição

* **HttpRequestMessage** → representa a requisição (método, headers, body).
* **HttpResponseMessage** → representa a resposta da API (status, conteúdo, etc).

### ⚙️ Configurando o HttpClientFactory

```csharp
builder.Services.AddHttpClient("GitHub", client =>
{
    client.BaseAddress = new Uri("https://api.github.com/");
    client.DefaultRequestHeaders.Add("User-Agent", "HttpClientFactory");
});
```

### 🧩 Exemplo de Uso

```csharp
public class GitHubService
{
    private readonly HttpClient _httpClient;

    public GitHubService(IHttpClientFactory factory)
    {
        _httpClient = factory.CreateClient("GitHub");
    }

    public async Task<string> GetReposAsync(string user)
    {
        var response = await _httpClient.GetAsync($"users/{user}/repos");
        return await response.Content.ReadAsStringAsync();
    }
}
```

### 🧪 Prática

1. Crie um serviço chamado `PublicApiService`.
2. Use `HttpClientFactory` para consumir uma API pública, como a **PokeAPI** ou **OpenWeather**.
3. Retorne o JSON obtido diretamente no Swagger.

---

## 📘 Aula 2 — Upload e Download de Arquivos

### 📂 Upload de Arquivos

O upload é feito via `IFormFile`, que representa o arquivo enviado pelo cliente.

#### Exemplo de endpoint:

```csharp
[HttpPost("upload")]
public async Task<IActionResult> Upload(IFormFile file)
{
    if (file == null || file.Length == 0)
        return BadRequest("Arquivo inválido");

    var path = Path.Combine("uploads", file.FileName);
    using var stream = new FileStream(path, FileMode.Create);
    await file.CopyToAsync(stream);

    return Ok(new { file.FileName, file.Length });
}
```

### 📥 Download de Arquivos

Permite que o cliente baixe um arquivo previamente armazenado.

```csharp
[HttpGet("download/{nome}")]
public IActionResult Download(string nome)
{
    var path = Path.Combine("uploads", nome);
    if (!System.IO.File.Exists(path)) return NotFound();

    var bytes = System.IO.File.ReadAllBytes(path);
    return File(bytes, "application/octet-stream", nome);
}
```

### ⚠️ Boas Práticas de Segurança

* Valide extensões permitidas (.jpg, .png, .pdf).
* Defina limite de tamanho de upload.
* Armazene arquivos fora da pasta pública da aplicação.

### 🧪 Prática

1. Crie endpoints `/upload` e `/download`.
2. Teste com Postman (form-data → file).
3. Valide extensão e tamanho do arquivo.

---

## 📘 Aula 3 — Envio de E-mails via SMTP

### 📧 Conceitos Básicos

* **SMTP (Simple Mail Transfer Protocol)** é o protocolo usado para envio de e-mails.
* O .NET usa `System.Net.Mail.SmtpClient` para enviar mensagens.

### ⚙️ Configuração do SmtpClient

```csharp
var client = new SmtpClient("smtp.gmail.com", 587)
{
    Credentials = new NetworkCredential("seuemail@gmail.com", "app-password"),
    EnableSsl = true
};

var mail = new MailMessage(
    from: "seuemail@gmail.com",
    to: "destinatario@gmail.com",
    subject: "Upload recebido!",
    body: "Seu arquivo foi enviado com sucesso."
);

await client.SendMailAsync(mail);
```

### 🔐 Segurança e Produção

* O Gmail exige **App Passwords** (senhas específicas para apps).
* Em produção, prefira serviços como **SendGrid**, **Mailgun** ou **Amazon SES**.

### 🧪 Prática

1. Crie um `EmailService` com método `EnviarEmailAsync`.
2. Configure o SMTP do Gmail.
3. Crie endpoint `/api/email/teste` que envia um e-mail.
4. Trate erros de envio (ex: servidor offline, credenciais incorretas).

---

## 📘 Aula 4 — Jobs em Segundo Plano (IHostedService e Hangfire)

### 🧠 Diferença entre Execução Síncrona e Jobs

* **Síncrono:** Executa e bloqueia a thread.
* **Assíncrono:** Executa em paralelo, sem bloquear.
* **Background jobs:** Tarefas recorrentes, automáticas e independentes da requisição.

### ⚙️ Usando IHostedService (nativo)

```csharp
public class EmailJob : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            Console.WriteLine($"Job rodando às {DateTime.Now}");
            await Task.Delay(TimeSpan.FromMinutes(1), stoppingToken);
        }
    }
}

builder.Services.AddHostedService<EmailJob>();
```

### ⚙️ Usando Hangfire (avançado)

```bash
dotnet add package Hangfire
dotnet add package Hangfire.MemoryStorage
```

```csharp
builder.Services.AddHangfire(x => x.UseMemoryStorage());
builder.Services.AddHangfireServer();
app.UseHangfireDashboard();

BackgroundJob.Enqueue(() => Console.WriteLine("Tarefa executada!"));
```

### 💡 Quando usar cada um:

* **IHostedService:** Tarefas simples e contínuas.
* **Hangfire:** Agendamentos, filas e recorrências.

### 🧪 Prática

1. Crie job que envia e-mails automáticos a cada 5 minutos.
2. Configure Hangfire Dashboard em `/hangfire`.
3. Monitore execuções e falhas.

---

## 🧩 Mini Projeto — API de Upload de Imagens com E-mail de Confirmação Assíncrono

### 🧱 Descrição

Crie uma API que permita o upload de imagens e envie automaticamente um e-mail confirmando o envio — tudo de forma assíncrona.

### ✅ Requisitos

1. Endpoint `POST /api/upload` para receber imagem (`IFormFile`).
2. Após o upload, um job é disparado para envio de e-mail.
3. O e-mail deve conter o nome do arquivo e o horário do envio.
4. Logs registram sucesso ou falha no envio.
5. A execução deve ser totalmente assíncrona.

### 🌟 Extras (opcionais)

* Adicionar Hangfire Dashboard para monitorar tarefas.
* Salvar arquivos em nuvem (Cloudinary, S3, Azure Blob).
* Enviar e-mails em HTML.

### 🏁 Resultado Esperado

Uma **API profissional e robusta**, com:

* Upload seguro e validado.
* Disparo automático de e-mails.
* Execução assíncrona e monitorável.
* Código modular e limpo — base sólida para qualquer integração futura.
