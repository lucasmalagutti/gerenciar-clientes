# Gerenciamento de Clientes

Aplicacao web ASP.NET Core MVC para cadastrar, consultar, editar e inativar clientes. O projeto tambem gerencia enderecos residenciais e de cobranca, cartoes associados e transacoes do dominio.

## Recursos

- Listagem de clientes ativos com busca por nome, CPF, e-mail ou telefone
- Cadastro de cliente maior de idade com validacao de CPF e e-mail
- Consulta dos dados detalhados de um cliente
- Edicao dos dados cadastrais
- Alteracao de senha
- Inativacao de clientes
- Cadastro de enderecos adicionais
- Associacao de cartoes com armazenamento apenas dos quatro ultimos digitos
- Dados iniciais de pais, estados e cidades em ambiente de desenvolvimento

## Tecnologias

- .NET 8
- ASP.NET Core MVC
- Razor Views
- Entity Framework Core 9
- EF Core InMemory
- Bootstrap
- jQuery Validation
- DocsBRValidator

## Estrutura

```text
CRUD_Cliente2.sln
CRUD_Cliente2.Web/
  Controllers/       Controladores MVC
  Data/              DbContext, DAOs e inicializador de dados
  Facade/            Fachada usada pelos controladores
  Models/            Entidades do dominio
  Strategy/          Regras de cadastro, edicao e operacoes auxiliares
  Validators/        Validacoes de documentos, e-mail e idade
  ViewModels/        Modelos de entrada e apresentacao das telas
  Views/             Views Razor
  wwwroot/           Arquivos estaticos
```

O projeto usa `ClienteFacade` para centralizar as operacoes da tela. Persistencia e consultas ficam nos DAOs, enquanto regras de negocio de cada operacao sao distribuidas em classes Strategy.

## Requisitos

- SDK do .NET 8
- Navegador web

## Executando o projeto

Na raiz do repositorio:

```bash
dotnet restore CRUD_Cliente2.sln
dotnet run --project CRUD_Cliente2.Web
```

O perfil de desenvolvimento pode estar disponivel em:

- HTTPS: `https://localhost:7123`
- HTTP: `http://localhost:5123`

Tambem e possivel iniciar um dos perfis configurados em `launchSettings.json`:

```bash
dotnet run --project CRUD_Cliente2.Web --launch-profile https
```

O perfil `https` usa `https://localhost:7105` e `http://localhost:5097`.

## Banco de dados

A aplicacao configura o Entity Framework Core com um banco em memoria:

```csharp
options.UseInMemoryDatabase("AppDb");
```

Os dados sao perdidos quando a aplicacao termina. Na inicializacao, `DbInitializer` cria os registros iniciais de Brasil, Sao Paulo, Rio de Janeiro, Mogi das Cruzes e Santos.

> Nao ha configuracao de SQL Server, SQLite nem migrations neste projeto.

## Validacoes

Os principais pontos de validacao sao:

- Nome, CPF, e-mail, genero, telefone e senha obrigatorios
- Senha com pelo menos oito caracteres
- CPF com formato numerico e validade documental
- E-mail valido
- Cliente maior de 18 anos
- Enderecos residencial e de cobranca obrigatorios no cadastro

## Build

Compilar em modo Debug:

```bash
dotnet build CRUD_Cliente2.sln
```

Atualmente o repositorio nao possui um projeto de testes automatizados.
