# Endpoints

Neste documento os endpoints implementados na aplicação são documentados.

# Lista de endpoints

- [Autentificação](#autentificação)
  - [Obter token de autentificação](#obter-token-de-autentificação)
- [Contas](#contas)
  - [Criar conta](#criar-conta)
  - [Excluir conta](#excluir-conta)
  - [Obter perfil de uma conta](#obter-perfil-de-uma-conta)
  - [Obter configurações da conta](#obter-configurações-da-conta)
  - [Editar configurações da conta](#editar-configurações-da-conta)
  - [Seguir conta](#seguir-conta)
  - [Deixar de seguir conta](#deixar-de-seguir-conta)
  - [Obter seguidores da conta](#obter-seguidores-da-conta)
  - [Obter contas seguidas pela conta](#obter-contas-seguidas-pela-conta)
  - [Obter filmes curtidos por uma conta](#obter-filmes-curtidos-por-uma-conta)
  - [Obter filmes assistidos por uma conta](#obter-filmes-assistidos-por-uma-conta)
  - [Obter avaliações curtidas por uma conta](#obter-avaliações-curtidas-por-uma-conta)
  - [Obter comentários em avaliações da conta](#obter-comentários-em-avaliações-da-conta)
- [Busca](#busca)
  - [Buscar filmes por título](#buscar-filmes-por-título)
  - [Buscar filmes por filtros](#buscar-filmes-por-filtros)
  - [Buscar contas](#buscar-contas)
- [Watchlist](#watchlist)
  - [Adicionar filme à watchlist](#adicionar-filme-à-watchlist)
  - [Remover filme da watchlist](#remover-filme-da-watchlist)
  - [Obter filmes da watchlist](#obter-filmes-da-watchlist)
- [Lista de filmes](#listas-de-filmes)
  - [Criar lista de filmes](#criar-lista-de-filmes)
  - [Excluir lista de filmes](#excluir-lista-de-filmes)
  - [Obter configurações de uma lista de filmes](#obter-configurações-de-uma-lista-de-filmes)
  - [Editar configurações de uma lista de filmes](#editar-configurações-de-uma-lista-de-filmes)
  - [Obter listas de filmes da conta](#obter-listas-de-filmes-da-conta)
  - [Obter informações de uma lista de filmes](#obter-informações-de-uma-lista-de-filmes)
  - [Adicionar entrada a uma lista de filmes](#adicionar-entrada-a-uma-lista-de-filmes)
  - [Remover entrada de uma lista de filmes](#remover-entrada-de-uma-lista-de-filmes)
  - [Obter configurações de uma entrada de uma lista de filmes](#obter-configurações-de-uma-entrada-de-uma-lista-de-filmes)
  - [Editar configurações de uma entrada de uma lista de filmes](#editar-configurações-de-uma-entrada-de-uma-lista-de-filmes)
  - [Obter entradas de uma lista de filmes](#obter-entradas-de-uma-lista-de-filmes)
- [Filmes](#filmes)
  - [Obter informações de um filme](#obter-informações-de-um-filme)
  - [Curtir filme](#curtir-filme)
  - [Deixar de curtir um filme](#deixar-de-curtir-um-filme)
  - [Marcar filme como assistido](#marcar-filme-como-assistido)
  - [Desmarcar filme como assistido](#desmarcar-filme-como-assistido)
  - [Obter avaliações de um filme](#obter-avaliações-de-um-filme)
- [Avaliações](#avaliações)
  - [Avaliar filme](#avaliar-filme)
  - [Excluir avaliação de um filme](#excluir-avaliação-de-um-filme)
  - [Obter configurações de uma avaliação](#obter-configurações-de-uma-avaliação)
  - [Editar configurações de uma avaliação](#editar-configurações-de-uma-avaliação)
  - [Obter avaliação de uma conta para um filme](#obter-avaliação-de-uma-conta-para-um-filme)
  - [Obter avaliações de uma conta](#obter-avaliações-de-uma-conta)
  - [Adicionar comentário a uma avaliação](#adicionar-comentário-a-uma-avaliação)
  - [Remover comentário de uma avaliação](#remover-comentário-de-uma-avaliação)
  - [Editar comentário de uma avaliação](#editar-comentário-de-uma-avaliação)
  - [Obter comentários de uma avaliação](#obter-comentários-de-uma-avaliação)
  - [Curtir avaliação](#curtir-avaliação)
  - [Deixar de curtir uma avaliação](#deixar-de-curtir-uma-avaliação)
  - [Obter curtidas de uma avaliação](#obter-curtidas-de-uma-avaliação)
- [Histórico de ações](#histórico-de-ações)
  - [Obter histórico das ações da conta](#obter-histórico-das-ações-da-conta)
  - [Obter histórico das ações das contas seguidas pela conta](#obter-histórico-das-ações-das-contas-seguidas-pela-conta)
  - [Obter histórico das ações de outras contas que interagem com a conta](#obter-histórico-das-ações-de-outras-contas-que-interagem-com-a-conta)
- [Outros](#outros)
  - [Verificar username](#verificar-username)

# Autentificação

Nesta seção...

## Obter token de autentificação

# Contas

Nesta seção...

## Criar conta

### Método HTTP

`POST`

### Caminho da URL

`/accounts`

### Descrição

Esse endpoint permite que uma nova conta seja criada.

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
  "personal_name": "Júlio",
  "bio": "Estudante de engenharia\n24 anos"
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

`/accounts/{id}`

### Descrição

Esse endpoint permite que uma conta existente seja excluída. Ao deletar uma conta todas as informações relacionadas a ela também serão excluídas.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `id` | valor | `não` | Id da conta que será excluída. |

#### Cabeçalhos da requisição

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `nâo` | JWT token. |

## Obter perfil de uma conta

### Método HTTP

`GET`

### Caminho da URL

`/accounts/{id}`

### Descrição

Esse endpoint permite obter o perfil de uma conta. O perfil são as informações públicas do perfil que qualquer usuário pode acessar.

### Parâmtros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `id` | valor | `não` | Id da conta a qual o perfil pertence. |

## Obter configurações da conta

### Método HTTP

`GET`

### Caminho da URL

`/accounts/{id}/conf`

### Descrição

Esse endpoint permite obter as configurações de uma conta.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `id` | valor | `não` | Id da conta a qual as configurações pertencem. |

#### Cabeçalhos da requisição

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `nâo` | JWT token. |

## Editar configurações da conta

### Método HTTP

`PUT`

### Caminho da URL

`/accounts/{id}/conf`

### Descrição

Esse endpoint permite editar as configurações de uma conta. Mais de uma configuração da conta pode ser alterada nas mesma requisição. 

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `id` | valor | `não` | Id da conta a qual as configurações pertencem. |

#### Cabeçalhos da requisição

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `nâo` | JWT token. |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter os novos valores para as configurações da conta.

#### Exemplo

```json
{
  "email": "example2@gmail.com",
  "personal_name": "Jhon Doe",
  "bio": "Estudante de engenharia\n24 anos\nPai do Fernando"
}
```

#### Detalhes

| Membro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `email` | `string`, `null` | `sim` | Novo endereço de e-mail. |
| `personal_name` | `string`, `null` | `sim` | Novo nome. |
| `bio` | `string`, `null` | `sim` | Nova biografia. |

## Seguir conta

### Método HTTP

`POST`

### Caminho da URL

`/accounts/{id}/following`

### Descrição

Esse endpoint permite que uma conta começe a seguir outra conta.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `id` | valor | `não` | Id da conta seguidora. |

#### Cabeçalhos da requisição

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `nâo` | JWT token. |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter o id da conta que será seguida.

#### Exemplo

```json
{
  "id": "asdçlfkjasd"
}
```

#### Detalhes

| Membro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `id` | `string` | `não` | Id da conta que será seguida. |

## Deixar de seguir conta

## Obter seguidores da conta

## Obter contas seguidas pela conta

## Obter filmes curtidos por uma conta

## Obter filmes assistidos por uma conta

## Obter avaliações curtidas por uma conta

## Obter comentários em avaliações da conta

# Busca

Nesta seção...

## Buscar filmes por título

## Buscar filmes por filtros

## Buscar contas

# Watchlist

Nesta seção...

## Adicionar filme à watchlist

## Remover filme da watchlist

## Obter filmes da watchlist

### Descrição

Esse endpoint permite obter a lista de filmes que estão presentes na watchlist da conta.

# Listas de filmes

Nesta seção...

## Criar lista de filmes

## Excluir lista de filmes

## Obter configurações de uma lista de filmes

## Editar configurações de uma lista de filmes

## Obter listas de filmes da conta

## Obter informações de uma lista de filmes

## Adicionar entrada a uma lista de filmes

## Remover entrada de uma lista de filmes

## Obter configurações de uma entrada de uma lista de filmes

## Editar configurações de uma entrada de uma lista de filmes

## Obter entradas de uma lista de filmes

# Filmes

Nesta seção...

## Obter informações de um filme

## Curtir filme

## Deixar de curtir filme

## Marcar filme como assistido

## Desmarcar filme como assistido

## Obter avaliações de um filme

# Avaliações

Nesta seção...

## Avaliar filme

## Excluir avaliação de um filme

## Obter configurações de uma avaliação

## Editar configurações de uma avaliação

## Obter avaliação de uma conta para um filme

## Obter avaliações de uma conta

## Adicionar comentário a uma avaliação

#### Descrição

To create a comment, first retrieve the post ID with /posts, then use the ID here to add a comment.

## Remover comentário de uma avaliação

## Editar comentário de uma avaliação

## Obter comentários de uma avaliação

## Curtir avaliação

## Deixar de curtir uma avaliação

## Obter curtidas de uma avaliação

# Histórico de ações

Nesta seção...

## Obter histórico das ações da conta

## Obter histórico das ações das contas seguidas pela conta

## Obter histórico das ações de outras contas que interagem com a conta

# Outros

Nesta seção...

## Verificar username
