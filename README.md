# CelularApi

API REST para cadastro e gerenciamento de celulares, desenvolvida em **C# / ASP.NET Core** com **Entity Framework Core** e banco de dados **SQLite**.

## Funcionalidades

- Listagem de todos os celulares cadastrados
- Busca de um celular por ID
- Cadastro de celular com upload de imagem (ou URL de imagem)
- Atualização de celular existente
- Remoção de celular
- Documentação interativa via Swagger (ambiente de desenvolvimento)

## Tecnologias

- C# / ASP.NET Core (Minimal APIs)
- Entity Framework Core
- SQLite
- Swagger / OpenAPI

## Estrutura do projeto

```
CelularApi/
├── AppDbContext.cs         # Contexto do Entity Framework
├── Celular.cs               # Modelo de dados do celular
├── CelularForm.cs           # DTO usado no upload (multipart/form-data)
├── Program.cs                # Configuração da API e definição das rotas
├── Migrations/                # Migrations do EF Core
├── wwwroot/imagens/          # Imagens enviadas via upload
├── celulares.db               # Banco de dados SQLite
├── dados.sql                   # Script com dados de exemplo
├── metodos.http                # Requisições de exemplo para testar a API
└── celular-app/                # Aplicação front-end
```

## Modelo de dados

| Campo          | Tipo    | Descrição                          |
|----------------|---------|-------------------------------------|
| Id             | int     | Identificador do celular            |
| Marca          | string  | Marca do celular                    |
| Modelo         | string  | Modelo do celular                   |
| Memoria        | int     | Memória RAM (GB)                    |
| Armazenamento  | int     | Armazenamento interno (GB)          |
| Preco          | double  | Preço do celular                    |
| ImagemUrl      | string  | Caminho/URL da imagem do celular    |

## Rotas da API

| Método | Rota                    | Descrição                             |
|--------|-------------------------|-----------------------------------------|
| GET    | `/celulares`            | Lista todos os celulares                |
| GET    | `/celulares/{id}`       | Busca um celular pelo ID                |
| POST   | `/celulares/upload`     | Cadastra um celular (com imagem)        |
| PUT    | `/celulares/{id}`       | Atualiza um celular existente           |
| DELETE | `/celulares/{id}`       | Remove um celular                       |

## Como executar

### Pré-requisitos

- [.NET SDK](https://dotnet.microsoft.com/download) (compatível com net9.0)

### Passos

```bash
# Clone o repositório
git clone https://github.com/Jau9090/CelularApi.git
cd CelularApi

# Restaure as dependências
dotnet restore

# Aplique as migrations (caso necessário)
dotnet ef database update

# Execute a API
dotnet run
```

Com a API em execução no ambiente de desenvolvimento, a documentação Swagger fica disponível para testar os endpoints diretamente pelo navegador.

Também é possível testar as rotas usando o arquivo `metodos.http` incluído no projeto.

## Front-end

O projeto conta com uma aplicação front-end na pasta `celular-app`, que consome esta API.

## Licença

Projeto acadêmico/pessoal, sem licença definida.
