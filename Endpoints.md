A seguir cada endpoint é descrito em detalhes. Os endpoints estão organizados em categorias correspondentes as funcionalidades da API. Dar mais detalhes de como os endpoints estão estruturados e explicar se necessário alguma sintaxe ou informação que estamos usando nas descrições dos endpoints.

## List of Endpoints

- Accounts
  - Create Account
  - Delete Account
  - Edit Account
- Movie Lists
  - Create Movie List

## Name of the Endpoint

### Path

POST path/to/resource

### Description

This endpoint creates a new user for the application

### Parameters

#### Path Parameters

| Paremeter | Type | Required | Description |
| :---: | :---: | :---: | :---: |
| `name` | `string` | `yes` | Nome do novo usuário |

#### Query Parameters

| Paremeter | Type | Required | Description |
| :---: | :---: | :---: | :---: |
| `name` | `string` | `yes` | Nome do novo usuário |

#### Header Parameters

| Paremeter | Type | Required | Description |
| :---: | :---: | :---: | :---: |
| `name` | `string` | `yes` | Nome do novo usuário |

### Request Body

#### Content-Type

`text/csv`

#### Example JSON

```json
{
  "name": "type and example value",
  "email": "type and example value"
}
```

### Response

#### Success Response

- Status code: 401
- Description: Description of a successful response

##### Example JSON

```json
{
  "status": "1"
}
```

#### Error Responses

| Status Code | Description |
| :---: | :---: |
| 500 | Um erro ocorreu ao acessar o banco de dados |

##### Example JSON

```json
{
  "error": {
    "message": "Mensagem de erro",
    "code": "Código de erro"
  }
}
```

### Notes

1. sadlfkjaslçdf
2. çlasdkjfaslçdkf

## Criar conta

### Método HTTP

`POST`

### Caminho da URL

`/accounts`

### Descrição

Cria uma nova conta com as informações fornecidas. Utilize esse endpoint quando um usuário deseja se registrar.

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter as informações necessárias para a criação da nova conta.

#### Exemplo

```json
{
  "username": "type and example value",
  "email": "type and example value",
  "password": "",
  "personal_name": "",
  "bio": ""
}
```

#### Detalhes

| Membro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `username` | `string` | `não` | Username da nova conta. |
| `email` | `string` | `não` | Endereço de e-mail da nova conta. |
| `password` | `string` | `não` | Senha da nova conta. |
| `personal_name` | `string`, `null` | `sim` | Nome do usuário. |
| `bio` | `string`, `null` | `sim` | Uma curta biografia do usuário.  |

`username` precisa ser uma string única. A string vazia não é um valor válido.

`password` precisa atender aos seguintes critérios:
- Primeiro critério
- Segundo critério

A string vazia pode ser passada para `personal_name` e `bio`. Eles serão tratados como inexistentes.

## Excluir conta

### Método HTTP

`DELETE`

### Caminho da URL

`/accounts`

### Descrição

Deleting a user will also delete all related posts and comments.

### Criar comentário em uma avaliação

#### Descrição

To create a comment, first retrieve the post ID with /posts, then use the ID here to add a comment.

## Verificar username