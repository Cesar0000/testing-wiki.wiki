# Endpoints

Neste documento...

Explicar a estrutura do documento. Parâmetros em caminhos da URL são sempre obrigatórios e parâmetros da query string são sempre opcionais.

# Lista de endpoints

- [Autentificação](#autentificação)
  - [Obter token de autentificação](#obter-token-de-autentificação)
- [Contas](#contas)
  - [Criar conta](#criar-conta)
  - [Excluir conta](#excluir-conta)
  - [Obter informações de uma conta](#obter-informações-de-uma-conta)
  - [Obter configurações de uma conta](#obter-configurações-de-uma-conta)
  - [Editar configurações de uma conta](#editar-configurações-de-uma-conta)
  - [Seguir conta](#seguir-conta)
  - [Deixar de seguir conta](#deixar-de-seguir-conta)
  - [Obter contas seguidas por uma conta](#obter-contas-seguidas-por-uma-conta)
  - [Obter seguidores de uma conta](#obter-seguidores-de-uma-conta)
  - [Obter filmes curtidos por uma conta](#obter-filmes-curtidos-por-uma-conta)
  - [Obter filmes assistidos por uma conta](#obter-filmes-assistidos-por-uma-conta)
  - [Obter avaliações curtidas por uma conta](#obter-avaliações-curtidas-por-uma-conta)
  - [Obter comentários de uma conta em avaliações](#obter-comentários-de-uma-conta-em-avaliações)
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
  - [Obter listas de filmes de uma conta](#obter-listas-de-filmes-de-uma-conta)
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
  - [Obter histórico das ações de amigos](#obter-histórico-das-ações-de-amigos)
  - [Obter histórico das ações de outras contas direcionadas a conta](#obter-histórico-das-ações-de-outras-contas-direcionadas-a-conta)
- [Outros](#outros)
  - [Verificar username](#verificar-username)

# Autentificação

Nesta seção...

## Obter token de autentificação

<!-- Ver como vai funcionar o sistema de autentificação -->

# Contas

Nesta seção...

## Criar conta

### Método HTTP

`POST`

### Caminho da URL

`/accounts`

### Descrição

Esse endpoint cria uma nova conta na aplicação e retorna o id da conta criada. Novos usuários são registrados através desse endpoint.

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição **deve** conter as informações necessárias para a criação da nova conta.

#### Conteúdo

| Parâmetro | Descrição | Opcional | Valores Permitidos |
| :---: | :--- | :---: | :--- |
| `username` | Username da nova conta. | `não` | Qualquer `string`, exceto a `string` vazia, que forme um username único. |
| `email` | Endereço de e-mail da nova conta. | `não` | Qualquer `string` que corresponda a uma enderço de e-mail válido. |
| `password` | Senha da nova conta. | `não` | Qualquer `string` que satisfaça os critérios descritos abaixo. |
| `personalName` | Nome do usuário. | `sim` | Qualquer `string` ou o valor `null`. `""`, `null` ou a ausência do parâmetro indicam que a conta não possui um nome para o usuário. |
| `bio` | Biografia do usuário. | `sim` | Qualquer `string` ou o valor `null`. `""`, `null` ou a ausência do parâmetro indicam que a conta não possui uma bio. |

`password` precisa satisfazer os seguintes critérios:
- Primeiro critério
- Segundo critério

#### Exemplo

```json
{
  "username": "cthulhu002",
  "email": "exemplo@gmail.com",
  "password": "4h8d2l0g",
  "personalName": "Júlio",
  "bio": "Estudante de engenharia\n24 anos"
}
```

## Excluir conta

### Método HTTP

`DELETE`

### Caminho da URL

`/accounts/{accountId}`

### Descrição

Esse endpoint exclui uma conta existente na aplicação. Ao excluir uma conta todas as informações relacionadas a ela também serão excluídas.

### Parâmetros

#### Caminho da URL

| Parâmetro | Descrição | Valores Permitidos |
| :---: | :--- | :--- |
| `accountId` | Id da conta alvo. | Qualquer string em tal formato que identifique uma conta existente. |

#### HTTP Headers

| Parâmetro | Opcional | Valores Permitidos |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

## Obter informações de uma conta

### Método HTTP

`GET`

### Caminho da URL

`/accounts/{accountId}`

### Descrição

Esse endpoint retorna informações públicas sobre uma conta.

### Parâmetros

#### Caminho da URL

| Parâmetro | Descrição | Valores Permitidos |
| :---: | :--- | :--- |
| `accountId` | Id da conta alvo. | Qualquer string em tal formato que identifique uma conta existente. |

## Obter configurações de uma conta

### Método HTTP

`GET`

### Caminho da URL

`/accounts/{accountId}/conf`

### Descrição

Esse endpoint retorna os valores atuais das configurações de uma conta.

### Parâmetros

#### Caminho da URL

| Parâmetro | Descrição | Valores Permitidos |
| :---: | :--- | :--- |
| `accountId` | Id da conta alvo. | Qualquer string em tal formato que identifique uma conta existente. |

#### HTTP Headers

| Parâmetro | Opcional | Valores Permitidos |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

## Editar configurações de uma conta

### Método HTTP

`PUT`

### Caminho da URL

`/accounts/{accountId}/conf`

### Descrição

Esse endpoint altera os valores atuais das configurações de uma conta.

### Parâmetros

#### Caminho da URL

| Parâmetro | Descrição | Valores Permitidos |
| :---: | :--- | :--- |
| `accountId` | Id da conta alvo. | Qualquer string em tal formato que identifique uma conta existente. |

#### HTTP Headers

| Parâmetro | Opcional | Valores Permitidos |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição **deve** conter os novos valores para as configurações da conta.

#### Conteúdo

| Parâmetro | Descrição | Opcional | Valores Permitidos |
| :---: | :--- | :---: | :--- |
| `email` | Novo endereço de e-mail. | `sim` | Qualquer `string` que corresponda a uma enderço de e-mail válido. |
| `password` | Parâmetro para a alteração da senha da conta. | `sim` | `object` contento a senha atual e a nova senha. |
| `password.currentPassword` | Senha atual da conta. | `sim` | `string` correspondente a senha atual da conta. |
| `password.newPassword` | Nova senha da conta. | `sim` | Qualquer `string` que satisfaça os critérios descritos abaixo. |
| `personalName` | Novo nome do usuário. | `sim` | Qualquer `string` ou o valor `null`. `""` ou `null` apagam o nome antigo e deixam a conta sem um nome para o usuário. |
| `bio` | Nova biografia do usuário. | `sim` | Qualquer `string` ou o valor `null`. `""` ou `null` apagam a antiga biografia e deixam a conta sem uma biografia. |

`password.newPassword` precisa satisfazer os seguintes critérios:
- Primeiro critério
- Segundo critério

#### Exemplo

```json
{
  "email": "new@gmail.com",
  "password": {
    "currentPassword": "4h8d2l0g",
    "newPassword": "2k34s9dfsf"
  },
  "personalName": "Júlio César",
  "bio": "Estudante de engenharia\n24 anos\nCasado"
}
```

## Seguir conta

### Método HTTP

`POST`

### Caminho da URL

`/accounts/{accountId}/following`

### Descrição

Esse endpoint adiciona uma conta à lista de contas seguidas por uma determinada conta.

### Parâmetros

#### Caminho da URL

| Parâmetro | Descrição | Valores Permitidos |
| :---: | :--- | :--- |
| `accountId` | Id da conta alvo. | Qualquer string em tal formato que identifique uma conta existente. |

#### HTTP Headers

| Parâmetro | Opcional | Valores Permitidos |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição **deve** conter o id da conta que será adicionada a lista de contas seguidas.

#### Conteúdo

| Parâmetro | Descrição | Opcional | Valores Permitidos |
| :---: | :--- | :---: | :--- |
| `accountId` | Id da conta que será seguida. | `não` | ... |

#### Exemplo

```json
{
  "accountId": "1234123412"
}
```

## Deixar de seguir conta

### Método HTTP

`DELETE`

### Caminho da URL

`/accounts/{accountId}/following/{followedAccountId}`

#### Descrição

Esse endpoint retira uma conta da lista de contas seguidas por uma determinada conta.

### Parâmetros

#### Caminho da URL

#### Caminho da URL

| Parâmetro | Descrição | Valores Permitidos |
| :---: | :--- | :--- |
| `accountId` | Id da conta alvo. | Qualquer string em tal formato que identifique uma conta existente. |
| `followedAccountId` | Id da conta seguida. | Qualquer string em tal formato que identifique uma conta existente. |

#### HTTP Headers

| Parâmetro | Opcional | Valores Permitidos |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

## Obter contas seguidas por uma conta

### Método HTTP

`GET`

### Caminho da URL

`/accounts/{accountId}/following`

### Descrição

Esse endpoint retorna a lista de contas seguidas por uma determinada conta.

### Parâmetros

#### Caminho da URL

| Parâmetro | Descrição | Valores Permitidos |
| :---: | :--- | :--- |
| `accountId` | Id da conta alvo. | Qualquer string em tal formato que identifique uma conta existente. |

## Obter seguidores de uma conta

### Método HTTP

`GET`

### Caminho da URL

`/accounts/{accountId}/followers`

### Descrição

Esse endpoint retorna a lista de contas seguidas por uma determinada conta.

### Parâmetros

#### Caminho da URL

| Parâmetro | Descrição | Valores Permitidos |
| :---: | :--- | :--- |
| `accountId` | Id da conta alvo. | Qualquer string em tal formato que identifique uma conta existente. |

## Obter filmes curtidos por uma conta

### Método HTTP

`GET`

### Caminho da URL

`/accounts/{accountId}/likes/movies`

### Descrição

Esse endpoint retorna a lista de filmes curtidos por uma conta.

### Parâmetros

#### Caminho da URL

| Parâmetro | Descrição | Valores Permitidos |
| :---: | :--- | :--- |
| `accountId` | Id da conta alvo. | Qualquer string em tal formato que identifique uma conta existente. |

#### Query String

| Parâmetro | Descrição | Valores Permitidos |
| :--- : | :--- | :--- |
| `sortBy` | Define o critério de ordenação dos filmes. | ... |
| `sortOrder` | Define se a ordenação é crescente ou descrecente. | Um dos seguintes: {"cresc", "desc"} |
| `filter` | ... | ... |

## Obter filmes assistidos por uma conta

### Método HTTP

`GET`

### Caminho da URL

`/accounts/{account_id}/watched_movies`

### Descrição

Esse endpoint permite obter a lista de filmes que foram marcados como assistidos por uma determinada conta. A lista de filmes marcados como assistidos é uma informação pública das contas.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |

#### Parâmetros da query string

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `sort_by` | valor | `sim` | Critério de ordenação dos filmes |
| `sort_order` | valor | `sim` | Determina se a ordenação é crescente ou decrescente |
| `filter` | valor | `sim` | descrição |

## Obter avaliações curtidas por uma conta

### Método HTTP

`GET`

### Caminho da URL

`/accounts/{account_id}/likes/comments/reviews`

### Descrição

Esse endpoint permite obter a lista de avaliações de filmes que foram curtidas por uma determinada conta. A lista de avaliações curtidas é uma informação pública das contas.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |

## Obter comentários de uma conta em avaliações

### Método HTTP

`GET`

### Caminho da URL

`/accounts/{account_id}/comments/reviews`

### Descrição

Esse endpoint permite obter a lista de todos os comentários feitos por uma conta em avaliações de filmes.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `nâo` | JWT token |

# Busca

Nesta seção...

## Buscar filmes por título

### Método HTTP

`GET`

### Caminho da URL

`/movies`

### Descrição

Esse endpoint permite buscar filmes pelo título.

### Parâmetros

#### Parâmetros da query string

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `movie_title` | valor | `não` | Título do filme |

## Buscar filmes por filtros

### Método HTTP

`GET`

### Caminho da URL

`/movies`

### Descrição

Esse endpoint permite buscar filmes utilizando filtros.

### Parâmetros

#### Parâmetros da query string

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `sort_by` | valor | `sim` | Critério de ordenação dos filmes |
| `sort_order` | valor | `sim` | Determina se a ordenação é crescente ou decrescente |
| `filter` | valor | `sim` | descrição |

## Buscar contas

### Método HTTP

`GET`

### Caminho da URL

`/accounts`

### Descrição

Esse endpoint permite buscar contas existentes na aplicação. A string de busca passada será buscada nos usernames das contas e nos nomes dos usuários associados com as contas.

### Parâmetros

#### Parâmetros da query string

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `search_string` | valor | `não` | String que será buscada |

# Watchlist

Nesta seção...

## Adicionar filme à watchlist

### Método HTTP

`POST`

### Caminho da URL

`/accounts/{account_id}/watchlist`

### Descrição

Esse endpoint permite adicionar um filme à watchlist da conta.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `nâo` | JWT token |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter o id do filme que será adicionado à watchlist.

#### Exemplo

```json
{
  "movie_id": "3412341234"
}
```

#### Detalhes

| Membro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `movie_id` | `string` | `não` | Id do filme |

## Remover filme da watchlist

### Método HTTP

`DELETE`

### Caminho da URL

`/accounts/{account_id}/watchlist/{movie_id}`

### Descrição

Esse endpoint permite que um filme seja removido da watchlist da conta.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |
| `movie_id` | valor | `não` | Id do filme |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `nâo` | JWT token |

## Obter filmes da watchlist

### Método HTTP

`GET`

### Caminho da URL

`/accounts/{account_id}/watchlist`

### Descrição

Esse endpoint permite obter a lista de filmes que estão presentes na watchlist da conta.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |

# Listas de filmes

Nesta seção...

## Criar lista de filmes

### Método HTTP

`POST`

### Caminho da URL

`accounts/{account_id}/movie_lists`

### Descrição

Esse endpoint permite que uma conta crie uma nova lista de filmes.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `nâo` | JWT token |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter as informações necessárias para a criação da nova lista de filmes.

#### Exemplo

```json
{
  "name": "Filmes de terror favoritos",
  "description": "Lista com os meus filmes de terror favoritos",
  "visibility": "public",
  "is_ranked": false
}
```

#### Detalhes

| Membro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `name` | `string` | `não` | Nome da lista |
| `description` | `string` | `sim` | Descrição da lista |
| `visibility` | `enum` | `sim` | Visibilidade da lista. Valores possíveis: ("public", "private")|
| `is_ranked` | `boolean` | `sim` | Determinada se a lista representa um ranking de filmes ou não |

## Excluir lista de filmes

### Método HTTP

`DELETE`

### Caminho da URL

`accounts/{account_id}/movie_lists/{movie_list_id}`

### Descrição

Esse endpoint permite que uma lista de filmes seja excluída.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |
| `movie_list_id` | valor | `não` | Id da lista |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `nâo` | JWT token |

## Obter configurações de uma lista de filmes

### Método HTTP

`GET`

### Caminho da URL

`accounts/{account_id}/movie_lists/{movie_list_id}/conf`

### Descrição

Esse endpoint permite obter as configurações de uma lista de filmes.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |
| `movie_list_id` | valor | `não` | Id da lista |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `nâo` | JWT token |

## Editar configurações de uma lista de filmes

### Método HTTP

`PUT`

### Caminho da URL

`accounts/{account_id}/movie_lists/{movie_list_id}/conf`

### Descrição

Esse endpoint permite editar as configurações de uma lista de filmes.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |
| `movie_list_id` | valor | `não` | Id da lista |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `nâo` | JWT token |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter os novos valores para as configurações da lista de filmes.

#### Exemplo

```json
{
  "name": "Filmes de terror favoritos",
  "description": "Lista com os meus filmes de terror favoritos",
  "visibility": "public",
  "is_ranked": false
}
```

#### Detalhes

| Membro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `name` | `string` | `não` | Nome da lista |
| `description` | `string` | `sim` | Descrição da lista |
| `visibility` | `enum` | `sim` | Visibilidade da lista. Valores possíveis: ("public", "private")|
| `is_ranked` | `boolean` | `sim` | Determinada se a lista é rankeada ou não |

## Obter listas de filmes de uma conta

### Método HTTP

`GET`

### Caminho da URL

`/accounts/{account_id}/movie_lists`

### Descrição

Esse endpoint permite obter as listas de filmes de uma conta. Se o token de autorização for passado e for válido todas as listas de filmes da conta são retornadas, se não apenas as listas públicas serão retornadas.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |

#### Parâmetros da query string

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `sort_by` | valor | `sim` | Critério de ordenação |
| `sort_order` | valor | `sim` | Determina se a ordenação é crescente ou decrescente |
| `list_visibility_filter` | valor | `sim` | descrição |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `sim` | JWT token |

## Obter informações de uma lista de filmes

### Método HTTP

`GET`

### Caminho da URL

`movie_lists/{movie_list_id}`

### Descrição

Esse endpoint permite obter as informações de uma lista de filmes. Se a lista de filmes for privada um token de autorização é necessário para acessar as informações da lista.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `movie_list_id` | valor | `não` | Id da lista de filmes |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `sim` | JWT token |

## Adicionar entrada a uma lista de filmes

### Método HTTP

`POST`

### Caminho da URL

`/accounts/{account_id}/movie_lists/{movie_list_id}/entries`

### Descrição

Esse endpoint permite adicionar uma entrada a uma lista de filmes.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |
| `movie_list_id` | valor | `não` | Id da lista de filmes |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `sim` | JWT token |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter as informações da nova entrada.

#### Exemplo

```json
{
  "movie_id": "34223452",
  "description": "Descrição da entrada",
  "position": 10
}
```

#### Detalhes

| Membro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `movie_id` | `string` | `não` | Id do filme |
| `description` | `string` | `sim` | Descrição da entrada |
| `position` | `integer` | `sim` | Posição em que a entrada será inserida. A entrada será adicionada ao final se não especificado. |

## Remover entrada de uma lista de filmes

### Método HTTP

`DELETE`

### Caminho da URL

`/accounts/{account_id}/movie_lists/{movie_list_id}/entries/{movie_id}`

### Descrição

Esse endpoint permite que uma entrada de uma lista de filmes seja excluída.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |
| `movie_list_id` | valor | `não` | Id da lista de filmes |
| `movie_id` | valor | `não` | Id do filme associado à entrada |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `sim` | JWT token |

## Obter configurações de uma entrada de uma lista de filmes

### Método HTTP

`GET`

### Caminho da URL

`/accounts/{account_id}/movie_lists/{movie_list_id}/entries/{movie_id}/conf`

### Descrição

Esse endpoint permite obter as configurações de uma entrada de uma lista de filmes.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |
| `movie_list_id` | valor | `não` | Id da lista de filmes |
| `movie_id` | valor | `não` | Id do filme associado à entrada |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `não` | JWT token |

## Editar configurações de uma entrada de uma lista de filmes

### Método HTTP

`PUT`

### Caminho da URL

`/accounts/{account_id}/movie_lists/{movie_list_id}/entries/{movie_id}/conf`

### Descrição

Esse endpoint permite editar as configurações de uma entrada de uma lista de filmes.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |
| `movie_list_id` | valor | `não` | Id da lista de filmes |
| `movie_id` | valor | `não` | Id do filme associado à entrada |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `não` | JWT token |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter os novos valores para as configurações da entrada.

#### Exemplo

```json
{
  "description": "Descrição da entrada",
  "position": 10
}
```

#### Detalhes

| Membro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `description` | `string` | `sim` | Descrição da entrada |
| `position` | `integer` | `sim` | Posição em que a entrada será inserida |

## Obter entradas de uma lista de filmes

### Método HTTP

`GET`

### Caminho da URL

`movie_lists/{movie_list_id}/entries`

### Descrição

Esse endpoint permite obter a lista de entradas de uma lista de filmes. Se a lista for privada um token de autorização precisa ser passado.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `movie_list_id` | valor | `não` | Id da lista de filmes |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `sim` | JWT token |

# Filmes

Nesta seção...

## Obter informações de um filme

### Método HTTP

`GET`

### Caminho da URL

`movies/{movie_id}`

### Descrição

Esse endpoint permite obter as informações relacionadas com um determinado filme.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `movie_id` | valor | `não` | Id do filme |

## Curtir filme

### Método HTTP

`POST`

### Caminho da URL

`/accounts/{account_id}/likes/movies`

### Descrição

Esse endpoint permite que uma conta curta um filme.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `sim` | JWT token |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter o id do filme que será curtido.

#### Exemplo

```json
{
  "movie_id": "112341234"
}
```

#### Detalhes

| Membro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `movie_id` | `string` | `não` | Id do filme |

## Deixar de curtir filme

### Método HTTP

`DELETE`

### Caminho da URL

``/accounts/{account_id}/likes/movies/{movie_id}`

### Descrição

Esse endpoint permite que uma conta deixe de curtir um filme.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |
| `movie_id` | valor | `não` | Id do filme curtido |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `não` | JWT token |

## Marcar filme como assistido

### Método HTTP

`POST`

### Caminho da URL

`/accounts/{account_id}/watched_movies/`

### Descrição

Esse endpoint permite que uma conta marque um filme como assistido.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `não` | JWT token |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter o id do filme que será marcado como assistido.

#### Exemplo

```json
{
  "movie_id": "112341234"
}
```

#### Detalhes

| Membro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `movie_id` | `string` | `não` | Id do filme |

## Desmarcar filme como assistido

### Método HTTP

`DELETE`

### Caminho da URL

`/accounts/{account_id}/watched_movies/{movie_id}`

### Descrição

Esse endpoint permite que uma conta desmarque um filme como assistido.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |
| `movie_id` | valor | `não` | Id do filme |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `não` | JWT token |

## Obter avaliações de um filme

### Método HTTP

`GET`

### Caminho da URL

`/movies/{movie_id}/reviews`

### Descrição

Esse endpoint permite obter a lista de avaliações de um determinado filme.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `movie_id` | valor | `não` | Id do filme |

# Avaliações

Nesta seção...

## Avaliar filme

### Método HTTP

`POST`

### Caminho da URL

`accounts/{account_id}/reviews`

### Descrição

Esse endpoint permite que uma conta avalie um determinado filme.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `não` | JWT token |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter as informações necessárias para criar a avaliação.

#### Exemplo

```json
{
  "movie_id": "112341234",
  "content": "Review do filme",
  "rating": 5
}
```

#### Detalhes

| Membro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `movie_id` | `string` | `não` | Id do filme |
| `content` | `string` | `não` | Review do filme |
| `rating` | `string` | `não` | Avaliação do filme de 1 à 10. 1 significa metade de 1 estrela e 10 significa 5 estrelas. |

## Excluir avaliação de um filme

### Método HTTP

`DELETE`

### Caminho da URL

`accounts/{account_id}/reviews/{movie_id}`

### Descrição

Esse endpoint permite que uma avaliação de uma conta seja excluída.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |
| `movie_id` | valor | `não` | Id do filme associado a avaliação |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `não` | JWT token |

## Obter configurações de uma avaliação

### Método HTTP

`GET`

### Caminho da URL

`accounts/{account_id}/reviews/{movie_id}/conf`

### Descrição

Esse endpoint permite obter as configurações de uma avaliação.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |
| `movie_id` | valor | `não` | Id do filme associado a avaliação |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `não` | JWT token |

## Editar configurações de uma avaliação

### Método HTTP

`PUT`

### Caminho da URL

`accounts/{account_id}/reviews/{movie_id}/conf`

### Descrição

Esse endpoint permite editar as configurações de uma avaliação.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |
| `movie_id` | valor | `não` | Id do filme associado a avaliação |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `não` | JWT token |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter os novos valores para as configurações da avaliação.

#### Exemplo

```json
{
  "content": "Review do filme",
  "rating": 5
}
```

#### Detalhes

| Membro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `content` | `string` | `não` | Review do filme |
| `rating` | `string` | `não` | Avaliação do filme de 1 à 10. 1 significa metade de 1 estrela e 10 significa 5 estrelas. |

## Obter avaliação de uma conta para um filme

### Método HTTP

`GET`

### Caminho da URL

`reviews/{account_id}/{movie_id}`

### Descrição

Esse endpoint permite obter a avaliação de uma conta para um filme.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |
| `movie_id` | valor | `não` | Id do filme associado a avaliação |

## Obter avaliações de uma conta

### Método HTTP

`GET`

### Caminho da URL

`accounts/{account_id}/reviews/`

### Descrição

Esse endpoint permite obter todas as avaliações feitas por uma conta.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |

## Adicionar comentário a uma avaliação

### Método HTTP

`POST`

### Caminho da URL

`reviews/{account_id}/{movie_id}/comments`

### Descrição

Esse endpoint permite adicionar um comentário a uma avaliação.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |
| `movie_id` | valor | `não` | Id do filme associado a avaliação |

<!-- Ver a questão de quem tem autorização comentar e como vai funcionar isso -->

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter o conteúdo do comentário.

#### Exemplo

```json
{
  "content": "Review do filme"
}
```

#### Detalhes

| Membro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `content` | `string` | `não` | Corpo do comentário |

## Remover comentário de uma avaliação

### Método HTTP

`DELETE`

### Caminho da URL

`reviews/{account_id}/{movie_id}/comments/{comment_id}`

### Descrição

Esse endpoint permite .

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |
| `movie_id` | valor | `não` | Id do filme associado a avaliação |

<!-- Ver a questão de quem tem autorização comentar e como vai funcionar isso -->

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter o conteúdo do comentário.

#### Exemplo

```json
{
  "content": "Review do filme"
}
```

#### Detalhes

| Membro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `content` | `string` | `não` | Corpo do comentário |

## Editar comentário de uma avaliação

## Obter comentários de uma avaliação

## Curtir avaliação

## Deixar de curtir uma avaliação

## Obter curtidas de uma avaliação

# Histórico de ações

Nesta seção...

## Obter histórico das ações da conta

### Método HTTP

`GET`

### Caminho da URL

`accounts/{account_id}/activity/own`

### Descrição

Esse endpoint permite obter o histórico de ações da conta.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `não` | JWT token |

## Obter histórico das ações de amigos

### Método HTTP

`GET`

### Caminho da URL

`accounts/{account_id}/activity/friends`

### Descrição

Esse endpoint permite obter o histórico de ações de contas amigas. Para duas contas serem amigas as duas precisam se seguir.

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `não` | JWT token |

## Obter histórico das ações de outras contas direcionadas a conta

### Método HTTP

`GET`

### Caminho da URL

`accounts/{account_id}/activity/incoming`

### Descrição

Esse endpoint permite obter o histórico de ações derecionados a conta. Explicar melhor...

### Parâmetros

#### Caminho da URL

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `account_id` | valor | `não` | Id da conta |

#### HTTP Headers

| Parâmetro | Valor | Opcional | Descrição |
| :---: | :---: | :---: | :---: |
| `authorization` | valor | `não` | JWT token |

# Outros

Nesta seção...

## Verificar username

<!-- Ver como funcionaria esse endpoint e se seria necessário um outro endpoint para verificar endereços de email -->
