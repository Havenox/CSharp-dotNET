# ETAPA 1 — Fundamentos essenciais de C# e .NET (Aulas completas)

[💬 **Chat** 💬](https://chatgpt.com/share/68fb3a35-0528-800e-ac85-be702512b656)

> **Avô (sumário da etapa):** Dominar a linguagem C#, entender a base da plataforma .NET e consolidar conceitos essenciais de programação antes de criar APIs.
>
> **Pai (plano da etapa):** 5 passos teóricos‑práticos + 1 mini‑projeto integrador.

---

## 🔰 Como usar estas aulas

* Cada **Passo** abaixo é uma **aula** com: objetivos, explicação, exemplos, armadilhas comuns, exercícios guiados, checklist e desafio extra.
* Ao final, faça o **Mini‑projeto** consolidando tudo.

---

## 🧩 Passo 1 — Tipos de dados, condicionais, loops, arrays e listas

### 🎯 Objetivos de aprendizagem

* Entender e usar tipos primitivos, operadores e conversões.
* Tomar decisões com condicionais e repetir tarefas com loops.
* Armazenar coleções com **array** e **List<T>**.

### 📚 Conteúdo explicado

#### 1) Tipos primitivos

* **Inteiros**: `byte`, `short`, `int`, `long`
* **Ponto flutuante**: `float`, `double`, `decimal` (use `decimal` para dinheiro)
* **Lógico**: `bool`
* **Texto**: `char`, `string`

> **Dica:** Prefira `var` quando o tipo é óbvio e melhora a leitura — mas não esconda tipos em código pedagógico.

#### 2) Operadores

* **Aritméticos**: `+ - * / %`
* **Comparação**: `== != > < >= <=`
* **Lógicos**: `&& || !`
* **Atribuição composta**: `+= -= *= /=` e **incremento** `++`, `--`

#### 3) Conversões

* **Explícitas** (podem perder dados): `(int) 3.14`
* **`Parse`/`TryParse`** (para strings):

```csharp
if (int.TryParse(input, out var numero)) { /* ok */ } else { /* inválido */ }
```

* **Formatação**: `preco.ToString("C", new CultureInfo("pt-BR"))`

#### 4) Condicionais

```csharp
if (preco <= 0) {
    Console.WriteLine("Preço inválido");
} else if (preco < 100) {
    Console.WriteLine("Item acessível");
} else {
    Console.WriteLine("Item premium");
}

switch (categoria) {
    case "eletronicos": /* ... */ break;
    case "livros": /* ... */ break;
    default: /* ... */ break;
}
```

#### 5) Loops

```csharp
for (int i = 0; i < 10; i++) { /* ... */ }

int j = 0;
while (j < 10) { j++; }

do { j++; } while (j < 20);

foreach (var p in produtos) { Console.WriteLine(p.Nome); }
```

#### 6) Arrays e List<T>

```csharp
var arr = new int[3] {1,2,3};
var lista = new List<string> { "PS5", "Switch" };
lista.Add("Xbox");
lista.Remove("Switch");
Console.WriteLine(lista.Count);
```

### 🧪 Exemplo guiado — Cadastro mínimo em memória

```csharp
var produtos = new List<(int Id, string Nome, decimal Preco)>();
int proximoId = 1;

void Adicionar(string nome, decimal preco) => produtos.Add((proximoId++, nome, preco));
void Listar() { foreach (var p in produtos) Console.WriteLine($"#{p.Id} {p.Nome} - R$ {p.Preco:0.00}"); }
void Remover(int id) => produtos.RemoveAll(p => p.Id == id);
```

### ⚠️ Armadilhas comuns

* Usar `double` para dinheiro (prefira **`decimal`**).
* `Parse` sem tratar falha → `FormatException`.
* Loop infinito (`while(true)` sem `break`).

### 📝 Exercícios

1. Leia `n` produtos do console usando `TryParse`.
2. Imprima só produtos com preço **≥ R$ 100**.
3. Remova por `Id` com validação.

### ✅ Checklist de domínio

* [ ] Sei declarar e converter tipos corretamente.
* [ ] Domino `if/switch` e `for/foreach/while`.
* [ ] Sei usar `List<T>` com `Add/Remove/Count`.

---

## 🧩 Passo 2 — Programação orientada a objetos (POO)

### 🎯 Objetivos

* Modelar o domínio com **classes**, **propriedades**, **métodos** e **encapsulamento**.
* Aplicar **herança**, **polimorfismo**, **interfaces** e **responsabilidade única**.

### 📚 Conteúdo explicado

#### 1) Classes e objetos

```csharp
public class Produto {
    public int Id { get; private set; }
    public string Nome { get; private set; }
    public decimal Preco { get; private set; }

    public Produto(int id, string nome, decimal preco) {
        if (string.IsNullOrWhiteSpace(nome)) throw new ArgumentException("Nome obrigatório");
        if (preco <= 0) throw new ArgumentException("Preço deve ser positivo");
        Id = id; Nome = nome; Preco = preco;
    }
}
```

#### 2) Encapsulamento e imutabilidade

* Preferir `private set` ou métodos para alterar estado, mantendo invariantes.

#### 3) Herança e polimorfismo

```csharp
public abstract class ItemEstoque { public int Id { get; protected set; } }
public class ProdutoFisico : ItemEstoque { public decimal PesoKg { get; set; } }
public class ProdutoDigital : ItemEstoque { public long TamanhoBytes { get; set; } }
```

#### 4) Interfaces e SRP (Single Responsibility Principle)

```csharp
public interface IEstoqueRepository {
    Produto? ObterPorId(int id);
    void Salvar(Produto p);
}
```

> **SRP:** cada classe com uma razão única para mudar (ex.: `Produto` não deve saber gravar no arquivo; o repositório sabe).

### 🧪 Exemplo guiado — Compra e atualização de estoque

```csharp
public class EstoqueService {
    private readonly Dictionary<int, int> _estoque = new();
    public void Atualizar(int produtoId, int delta) {
        _estoque.TryGetValue(produtoId, out var atual);
        var novo = atual + delta;
        if (novo < 0) throw new InvalidOperationException("Estoque não pode ser negativo");
        _estoque[produtoId] = novo;
    }
}
```

### ⚠️ Armadilhas comuns

* Propriedades `public set` expostas sem validação.
* Classes “de Deus” (fazem tudo).
* Abusar de herança quando **composição** resolve melhor.

### 📝 Exercícios

1. Crie `Pedido`, `ItemPedido` e calcule total.
2. Implemente `IEstoqueRepository` com uma lista em memória.
3. Troque herança por composição em um caso do seu código.

### ✅ Checklist

* [ ] Sei modelar classes com invariantes.
* [ ] Sei quando usar interface vs classe abstrata.
* [ ] Aplico SRP e composição quando necessário.

---

## 🧩 Passo 3 — Namespaces, assemblies e estrutura de projetos

### 🎯 Objetivos

* Organizar o código em **namespaces** e pastas coerentes.
* Entender o papel do **.csproj**, **bin** e **obj**.

### 📚 Conteúdo explicado

#### 1) Namespaces e organização

```
ProjetoAula/
  Domain/
    Models/
    Services/
  Infra/
    Repositories/
  Presentation/
    ConsoleApp/
```

```csharp
namespace ProjetoAula.Domain.Models { /* classes de domínio */ }
namespace ProjetoAula.Infra.Repositories { /* persistência */ }
```

#### 2) Arquivo .csproj (metadados do projeto)

* Target Framework (`net8.0`), dependências, `Nullable`, `ImplicitUsings`.

#### 3) Pastas **bin** e **obj**

* **bin**: saídas compiladas.
* **obj**: artefatos intermediários do build.

### 🧪 Exemplo guiado — Reorganização do projeto

1. Crie pastas `Domain`, `Infra`, `Presentation`.
2. Mova classes para seus lugares.
3. Ajuste os `namespace` e `using`.

### ⚠️ Armadilhas comuns

* Misturar classes de domínio com infraestrutura.
* `using` desnecessários (mantenha o código limpo).

### 📝 Exercícios

1. Separe modelos, serviços e repositórios.
2. Gere um **diagrama simples** (até em texto) da estrutura.

### ✅ Checklist

* [ ] Estrutura por responsabilidade.
* [ ] Namespaces refletem a pasta.
* [ ] Entendo o papel do `.csproj`.

---

## 🧩 Passo 4 — Async/Await e tarefas assíncronas

### 🎯 Objetivos

* Diferenciar **concorrência** de **paralelismo**.
* Usar `async/await` corretamente para operações de I/O.

### 📚 Conteúdo explicado

#### 1) Task, async, await

* Uma `Task` representa um trabalho assíncrono.
* `await` libera a thread enquanto aguarda I/O.

#### 2) Quando **não** usar async

* Cálculos CPU‑bound puros (use paralelismo/`Parallel`/`TPL`) — não ganham com `await`.

#### 3) Padrões comuns

```csharp
async Task<List<Produto>> CarregarAsync() {
    await Task.Delay(2000); // simula I/O remoto
    return new List<Produto>();
}
```

### 🧪 Exemplo guiado — Carregamento + Relatório simultâneo

```csharp
var carregamento = CarregarAsync();
Console.WriteLine("Gerando relatório...");
// faz algo enquanto carrega
var dados = await carregamento;
Console.WriteLine($"Carregados {dados.Count} produtos");
```

### ⚠️ Armadilhas comuns

* Bloquear com `.Result` ou `.Wait()` → **deadlocks** em apps UI/ASP.NET.
* `async void` (evite; use `async Task`).

### 📝 Exercícios

1. Ler arquivo grande com `ReadAllTextAsync`.
2. Fazer duas tasks em paralelo com `Task.WhenAll`.

### ✅ Checklist

* [ ] Sei criar e aguardar `Task`.
* [ ] Evito `.Result`/`.Wait()` no fluxo.

---

## 🧩 Passo 5 — Exceções, logs e boas práticas

### 🎯 Objetivos

* Tratar erros de forma previsível e registrar informações úteis.
* Criar exceções de domínio e padronizar mensagens.

### 📚 Conteúdo explicado

#### 1) Fluxo de exceções

```csharp
try {
    // código que pode falhar
}
catch (FormatException ex) {
    Console.WriteLine($"Entrada inválida: {ex.Message}");
}
catch (Exception ex) {
    Console.WriteLine($"Erro inesperado: {ex.Message}");
}
finally {
    Console.WriteLine("Sempre executa");
}
```

#### 2) Exceções de domínio

```csharp
public class ProdutoInvalidoException : Exception {
    public ProdutoInvalidoException(string msg) : base(msg) {}
}
```

#### 3) Logs mínimos

```csharp
File.AppendAllText("log.txt", $"[{DateTime.Now:yyyy-MM-dd HH:mm:ss}] Criado produto X\n");
```

#### 4) Boas práticas rápidas

* Mensagens claras e acionáveis.
* Não capture exceção para **ignorar** o erro.
* Nunca logue senhas/tokens.

### 🧪 Exemplo guiado — Validação no cadastro

```csharp
Produto CriarProduto(int id, string nome, decimal preco) {
    if (preco <= 0) throw new ProdutoInvalidoException("Preço deve ser positivo");
    return new Produto(id, nome, preco);
}
```

### ⚠️ Armadilhas comuns

* `catch (Exception) {}` vazio.
* Poluir o console com logs sem contexto.

### 📝 Exercícios

1. Padronize mensagens de erro em um helper.
2. Registre todas as operações de CRUD em `log.txt` com timestamp.

### ✅ Checklist

* [ ] Sei criar exceções customizadas.
* [ ] Tenho padrão de logging simples.
* [ ] Não engulo erros silenciosamente.

---

## 🧪 Mini‑projeto — Sistema de Controle de Estoque (Console App)

### 🎯 Objetivo

Consolidar os tópicos da etapa em um aplicativo de console com **CRUD de produtos**, **persistência em JSON**, **logs** e **tratamento de erros**.

### 📐 Requisitos funcionais

* **Cadastrar** produto (`Id`, `Nome`, `Preco`).
* **Listar** todos os produtos.
* **Atualizar** preço e nome por `Id`.
* **Remover** por `Id`.
* **Persistir** em `data.json` (ler na inicialização, salvar a cada operação).
* **Logar** operações em `log.txt` com timestamp.

### 🧱 Esqueleto sugerido

```
ProjetoEstoque/
  Domain/
    Produto.cs
  Infra/
    ProdutoRepository.cs  (carrega/salva JSON)
    LogService.cs         (anexa em log.txt)
  Presentation/
    Program.cs            (menu e I/O)
```

### 🧪 Trechos úteis

**Persistência JSON**

```csharp
public class ProdutoRepository {
    private const string PathData = "data.json";
    private List<Produto> _cache = new();

    public ProdutoRepository() {
        if (File.Exists(PathData)) {
            var json = File.ReadAllText(PathData);
            _cache = JsonSerializer.Deserialize<List<Produto>>(json) ?? new();
        }
    }

    public IReadOnlyList<Produto> Listar() => _cache;

    public void SalvarTodos() {
        var json = JsonSerializer.Serialize(_cache, new JsonSerializerOptions { WriteIndented = true });
        File.WriteAllText(PathData, json);
    }

    public void Adicionar(Produto p) { _cache.Add(p); SalvarTodos(); }
    public void Remover(int id) { _cache.RemoveAll(x => x.Id == id); SalvarTodos(); }
}
```

**Menu básico**

```csharp
while (true) {
    Console.WriteLine("1-Listar  2-Adicionar  3-Atualizar  4-Remover  0-Sair");
    var opc = Console.ReadLine();
    switch (opc) {
        case "1": /* listar */ break;
        case "2": /* adicionar */ break;
        case "3": /* atualizar */ break;
        case "4": /* remover */ break;
        case "0": return;
        default: Console.WriteLine("Opção inválida"); break;
    }
}
```

**Log simples**

```csharp
public static class LogService {
    public static void Info(string msg) => File.AppendAllText("log.txt", $"[{DateTime.Now:yyyy-MM-dd HH:mm:ss}] {msg}\n");
}
```

### 🧠 Critérios de qualidade

* Nenhuma operação quebra o app com entradas inválidas (use `TryParse`).
* JSON legível e consistente (usar `WriteIndented`).
* Código organizado por **responsabilidade** (Domain/Infra/Presentation).

### 🧗 Desafios extra (opcional)

* Implementar **busca** por nome (case‑insensitive).
* Exportar relatórios CSV.
* Implementar **undo** simples com cópia de segurança do JSON.

---

## 🏁 Encerramento da Etapa 1 — Autoavaliação

* [ ] Sei manipular coleções e controlar fluxo com loops/condicionais.
* [ ] Modelei classes com invariantes e usei interfaces quando necessário.
* [ ] Organizei o projeto em namespaces e pastas lógicas.
* [ ] Usei `async/await` corretamente para I/O.
* [ ] Tratei exceções e registrei logs úteis.
* [ ] Consegui concluir o mini‑projeto com persistência JSON.

> Quando marcar **tudo** acima, seguimos para a **ETAPA 2 — Fundamentos de ASP.NET Core Web API**.
