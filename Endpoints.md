A seguir cada endpoint é descrito em detalhes. Os endpoints estão organizados em categorias correspondentes as funcionalidades da API. Dar mais detalhes de como os endpoints estão estruturados e explicar se necessário alguma sintaxe ou informação que estamos usando nas descrições dos endpoints.

## List of Endpoints

- Accounts
  - [Create Account](#create-account)
  - [Delete Account](#delete-account)
  - [Acessar perfil de uma conta](#acessar-perfil-de-uma-conta)

## Criar conta

### Método HTTP

`POST`

### Caminho da URL

`/accounts`

### Descrição

Esse endpoint permite que uma nova conta seja criada. O objetivo desse endpoint é possibilitar o registro de novos usuários na aplicação.

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter as informações necessárias para a criação da nova conta.

#### Exemplo

```json
{
  "username": "cthulhu002",
  "email": "example@gmail.com",
  "password": "4h8d2l0g",
  "personal_name": "José Antônio",
  "bio": "Estudante de Farmácia\n24 anos"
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

## Excluir conta

### Método HTTP

`DELETE`

### Caminho da URL

`/accounts`

### Descrição

Deleting a user will also delete all related posts and comments.

## Acessar perfil de uma conta

## Acessar configurações da conta

## Editar configurações da conta

## Seguir conta

## Deixar de seguir conta

## Acessar seguidores da conta

## Acessar contas seguidas pela conta

## Acessar filmes curtidos por uma conta

## Acessar filmes assistidos por uma conta

## Acessar avaliações de uma conta

## Acessar avaliações curtidas por uma conta

## Acessar comentários em avaliações de uma conta









### Criar comentário em uma avaliação

#### Descrição

To create a comment, first retrieve the post ID with /posts, then use the ID here to add a comment.

## Verificar username

## Log in