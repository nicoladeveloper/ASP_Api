# Minimal API - Sistema de Gestão de Veículos

<div align="center">

![.NET](https://img.shields.io/badge/.NET-7.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=JSON%20web%20tokens&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)
![License](https://img.shields.io/badge/license-MIT-blue.svg?style=for-the-badge)
![Build](https://img.shields.io/badge/build-passing-brightgreen.svg?style=for-the-badge)
![Version](https://img.shields.io/badge/version-1.0.0-orange.svg?style=for-the-badge)

</div>

<p align="center">
  API RESTful desenvolvida em ASP.NET Core 7.0 utilizando Minimal APIs para gerenciamento de veículos e administradores, com autenticação JWT e autorização baseada em roles.
</p>

<p align="center">
  <a href="#-sobre-o-projeto">Sobre</a> •
  <a href="#-tecnologias-utilizadas">Tecnologias</a> •
  <a href="#-pré-requisitos">Pré-requisitos</a> •
  <a href="#️-configuração">Configuração</a> •
  <a href="#-autenticação">Autenticação</a> •
  <a href="#️-endpoints-principais">Endpoints</a> •
  <a href="#-testes">Testes</a>
</p>

## Sobre o Projeto

Sistema de gerenciamento que permite o cadastro, consulta, atualização e exclusão de veículos, com controle de acesso através de autenticação JWT e diferentes níveis de permissão (Administrador e Editor).

## Tecnologias Utilizadas

### Backend
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-7.0-512BD4?style=flat-square&logo=dotnet)
![Entity Framework](https://img.shields.io/badge/Entity%20Framework%20Core-7.0.14-512BD4?style=flat-square&logo=dotnet)

### Banco de Dados
![MySQL](https://img.shields.io/badge/MySQL-8.0+-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Pomelo](https://img.shields.io/badge/Pomelo.EFCore.MySql-7.0.0-4479A1?style=flat-square)

### Autenticação & Segurança
![JWT](https://img.shields.io/badge/JWT%20Bearer-7.0.14-000000?style=flat-square&logo=jsonwebtokens)
![Authentication](https://img.shields.io/badge/Authentication-Role%20Based-green?style=flat-square)

### Documentação & Testes
![Swagger](https://img.shields.io/badge/Swagger-6.5.0-85EA2D?style=flat-square&logo=swagger&logoColor=black)
![MSTest](https://img.shields.io/badge/MSTest-2.2.10-512BD4?style=flat-square)


## 🔧 Pré-requisitos

- [.NET 7.0 SDK](https://dotnet.microsoft.com/download/dotnet/7.0)
- [MySQL 8.0+](https://www.mysql.com/downloads/)
- IDE de sua preferência (Visual Studio, VS Code, Rider)



A API estará disponível em: `https://localhost:5001`

## Documentação da API

Após iniciar a aplicação, acesse a documentação Swagger em:

```
https://localhost:5001/swagger
```

## Autenticação

A API utiliza JWT (JSON Web Tokens) para autenticação. Para acessar endpoints protegidos:



##  Perfis de Usuário

- **Adm**: Acesso completo a todas as funcionalidades
- **Editor**: Pode criar e visualizar veículos, mas não pode atualizar ou deletar

### Usuários padrão

| Email | Senha | Perfil |
|-------|-------|--------|
| administrador@teste.com | 123456 | Adm |
| joao@teste.com | editor | Editor |

## 🛣️ Endpoints Principais


### Administradores

- `POST /administradores/login` - Autenticação
- `GET /administradores` - Lista administradores (requer perfil Adm)
- `GET /administradores/{id}` - Busca administrador por ID (requer perfil Adm)
- `POST /administradores` - Cria novo administrador (requer perfil Adm)

### Veículos

- `GET /veiculos` - Lista todos os veículos (requer autenticação)
- `GET /veiculos/{id}` - Busca veículo por ID (requer perfil Adm ou Editor)
- `POST /veiculos` - Cria novo veículo (requer perfil Adm ou Editor)
- `PUT /veiculos/{id}` - Atualiza veículo (requer perfil Adm)
- `DELETE /veiculos/{id}` - Remove veículo (requer perfil Adm)


Os testes utilizam mocks para simular os serviços e não dependem do banco de dados.

## Exemplos de Uso

### Criar um veículo

```http
POST /veiculos
Authorization: Bearer {token}
Content-Type: application/json

{
  "nome": "Civic",
  "marca": "Honda",
  "ano": 2023
}
```

### Listar veículos com paginação

```http
GET /veiculos?pagina=1
Authorization: Bearer {token}
```

### Atualizar um veículo

```http
PUT /veiculos/1
Authorization: Bearer {token}
Content-Type: application/json

{
  "nome": "Civic Type R",
  "marca": "Honda",
  "ano": 2023
}
```

## Segurança

- Senhas armazenadas em texto simples ( **apenas para fins educacionais**)
- Autenticação JWT com expiração de 24 horas
- CORS habilitado para todas as origens
- Autorização baseada em roles

**Importante**: Para ambientes de produção, implemente:
- Hash de senhas (bcrypt, Argon2)
- HTTPS obrigatório
- Configuração restritiva de CORS
- Rate limiting
- Validação de entrada robusta


##  Licença

Este projeto é para fins educacionais.

---

Desenvolvido com ❤️ usando ASP.NET Core
