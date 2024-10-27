# Endpoints

A seguir cada endpoint é descrito em detalhes. Os endpoints estão organizados em categorias correspondentes as funcionalidades da API. Dar mais detalhes de como os endpoints estão estruturados e explicar se necessário alguma sintaxe ou informação que estamos usando nas descrições dos endpoints.

## Create User

### Path

POST user/create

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