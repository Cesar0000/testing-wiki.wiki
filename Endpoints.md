Todos os endpoints implementados nesse projeto são descritos em detalhes neste documento. Os endpoints estão agrupados em categorias. Parâmetros em caminhos URL são sempre obrigatórios e parâmetros da query string são sempre opcionais.

# Lista de endpoints

- [Autentificação](#autentificação)
  - [Obter token de autentificação](#obter-token-de-autentificação)
- [Contas](#contas)
  - [Criar conta](#criar-conta)
  - [Acessar conta](#acessar-conta)
  - [Excluir conta](#excluir-conta)
  - [Acessar configurações de uma conta](#acessar-configurações-de-uma-conta)
  - [Editar configurações de uma conta](#editar-configurações-de-uma-conta)
  - [Buscar contas](#buscar-contas)
  - [Modificar senha de uma conta](#modificar-senha-de-uma-conta)
  - [Seguir conta](#seguir-conta)
  - [Deixar de seguir conta](#deixar-de-seguir-conta)
  - [Acessar contas seguidas por uma conta](#acessar-contas-seguidas-por-uma-conta)
  - [Acessar seguidores de uma conta](#acessar-seguidores-de-uma-conta)
  - [Marcar filme como assistido](#marcar-filme-como-assistido)
  - [Desmarcar filme como assistido](#desmarcar-filme-como-assistido)
  - [Acessar filmes assistidos por uma conta](#acessar-filmes-assistidos-por-uma-conta)
- [Watchlist](#watchlist)
  - [Adicionar filme à watchlist](#adicionar-filme-à-watchlist)
  - [Remover filme da watchlist](#remover-filme-da-watchlist)
  - [Acessar filmes da watchlist](#acessar-filmes-da-watchlist)
- [Lista de filmes](#listas-de-filmes)
  - [Criar lista de filmes](#criar-lista-de-filmes)
  - [Acessar informações de uma lista de filmes](#acessar-informações-de-uma-lista-de-filmes)
  - [Editar informações de uma lista de filmes](#editar-informações-de-uma-lista-de-filmes)
  - [Excluir lista de filmes](#excluir-lista-de-filmes)
  - [Buscar listas de filmes]()
  - [Adicionar entrada a uma lista de filmes]()
  - [Remover entrada de uma lista de filmes]()
  - [Editar entrada de uma lista de filmes]()
  - [Acessar entradas de uma lista de filmes]()
- [Filmes](#filmes)
  - [Buscar filmes]()
  - [Acessar filme]()
- [Avaliações](#avaliações)
  - [Avaliar filme]()
  - [Acessar avaliação]()
  - [Editar avaliação]()
  - [Excluir avaliação de um filme]()
  - [Buscar avaliações]()
  - [Acessar quem pode comentar em uma lista de filmes]()
  - [Editar quem pode comentar em uma lista de filmes]()
- [Curtidas]()
  - [Curtir avaliação]()
  - [Deixar de curtir avaliação]()
  - [Buscar curtidas em avaliações]()
  - [Curtir filme]()
  - [Deixar de curtir filme]()
  - [Buscar curtidas em filmes]()
  - [Curtir lista de filmes]()
  - [Deixar de curtir lista de filmes]()
  - [Buscar curtidas em listas de filmes]()
- [Comentários]()
  - [Adicionar comentário a uma avaliação]()
  - [Remover comentário de uma avaliação]()
  - [Editar comentário de uma avaliação]()
  - [Buscar comentários em avaliações]()
- [Histórico de ações](#histórico-de-ações)
  - [Obter histórico de ações de uma conta]()
  - [Obter histórico de ações de contas seguidas por uma conta]()
  - [Obter histórico de ações direcionadas a uma conta]()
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

O corpo da requisição **deve** conter um objeto JSON com as informações necessárias para a criação da nova conta. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `username` | `string` | `não` | Username da nova conta. O username não pode ser a string vazia. |
| `email` | `string` | `não` | Endereço de e-mail da nova conta. O endereço de e-mail deve ser válido. |
| `password` | `string` | `não` | Senha da nova conta. A senha deve atender aos critérios descritos abaixo. |
| `givenName` | `string` | `sim` | Nome próprio do usuário. |
| `familyName` | `string` | `sim` | Sobrenome do usuário. |
| `bio` | `string` | `sim` | Biografia do usuário. |
| `favoriteMovies` | `array` de elementos `` | `sim` | Lista de filmes favoritos do usuário. A lista de filmes favoritos deve atender aos critérios descritos abaixo. |

**Restrições**:

`password` não pode ser a string vazia e precisa satisfazer os seguintes critérios:
- Primeiro critério
- Segundo critério

`favoriteMovies` ...

#### Exemplos

```json
{
  "username": "cthulhu002",
  "email": "exemplo@gmail.com",
  "password": "4h8d2l0g",
  "givenName": "Júlio",
  "familyName": "",
  "bio": "Estudante de engenharia\n24 anos",
  "favoriteMovies": [1234213, 13412, 123412]
}
```

## Acessar conta

### Método HTTP

`GET`

### Caminho da URL

`/accounts/{accountId}`

### Descrição

Esse endpoint retorna as informações de uma determinada conta.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |

## Excluir conta

### Método HTTP

`DELETE`

### Caminho da URL

`/accounts/{accountId}`

### Descrição

Esse endpoint exclui uma conta existente na aplicação. Ao excluir uma conta todas as informações relacionadas a ela também serão excluídas.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |

### HTTP Headers

| Header | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

## Acessar configurações de uma conta

### Método HTTP

`GET`

### Caminho da URL

`/accounts/{accountId}/configurations`

### Descrição

Esse endpoint retorna os valores atuais das configurações de uma conta.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |

### HTTP Headers

| Header | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

## Editar configurações de uma conta

### Método HTTP

`PUT`

### Caminho da URL

`/accounts/{accountId}/configurations`

### Descrição

Esse endpoint modifica os valores atuais das configurações de uma conta.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |

### HTTP Headers

| Header | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição **deve** conter um objeto JSON com os novos valores para as configurações da conta. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `email` | `string` | `sim` | Novo endereço de e-mail. O endereço de e-mail deve ser válido. |
| `givenName` | `string` | `sim` | Novo nome próprio. |
| `familyName` | `string` | `sim` | Novo sobrenome. |
| `bio` | `string` | `sim` | Nova bio. |
| `favoriteMovies` | `array` de elementos `` | `sim` | Nova lista de filmes favoritos. A lista de filmes favoritos deve atender aos critérios descritos em [Criar conta](#criar-conta). |

#### Exemplos

```json
{
  "familyName": "Leal",
  "bio": "Estudante de engenharia\n24 anos\nCasado"
}
```

```json
{
  "email": "new.email@gmail.com",
  "favoriteMovies": [12345, 243455]
}
```

## Buscar contas

### Método HTTP

`GET`

### Caminho da URL

`/accounts`

### Descrição

Esse endpoint retorna a lista de contas que correspondem a string de busca passada. `username` e `personalName` são os campos considerados durante a busca.

### Query String

| Parâmetro | Descrição |
| :--- : | :--- |
| `searchString` | String de busca. |

## Modificar senha de uma conta

### Método HTTP

`PUT`

### Caminho da URL

`/accounts/{accountId}/password`

### Descrição

Esse endpoint modifica a senha de uma conta.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |

### HTTP Headers

| Header | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição **deve** conter um objeto JSON com a senha atual e a nova senha. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `currentPassword` | `string` | `não` | Senha atual da conta. |
| `newPassword` | `string` | `não` | Nova senha da conta. |

**Restrições**:

`newPassword` deve satisfazer os critérios para senhas descrito em [Criar conta](#criar-conta).

#### Exemplos

```json
{
  "currentPassword": "4h8d2l0g",
  "newPassword": "2k34s9dfsf"
}
```

## Seguir conta

### Método HTTP

`POST`

### Caminho da URL

`/accounts/{accountId}/following`

### Descrição

Esse endpoint faz com que uma conta começe a seguir uma outra conta.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |

### HTTP Headers

| Header | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição **deve** conter um objeto JSON com o id da conta que será seguida. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `accountId` | `...` | `não` | Id da conta que será seguida. |

#### Exemplos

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

Esse endpoint faz com que uma conta deixe de seguir uma outra conta.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |
| `followedAccountId` | Id da conta seguida. |

### HTTP Headers

| Header | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

## Acessar contas seguidas por uma conta

### Método HTTP

`GET`

### Caminho da URL

`/accounts/{accountId}/following`

### Descrição

Esse endpoint retorna a lista de contas seguidas por uma determinada conta.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |

## Acessar seguidores de uma conta

### Método HTTP

`GET`

### Caminho da URL

`/accounts/{accountId}/followers`

### Descrição

Esse endpoint retorna a lista de contas seguidas por uma determinada conta.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |

## Marcar filme como assistido

### Método HTTP

`POST`

### Caminho da URL

`/accounts/{accountId}/watched-movies/`

### Descrição

Esse endpoint marca um filmes como assistido.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |

### HTTP Headers

| Header | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição **deve** conter um objeto JSON com o id do filme que será marcado como assistido. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `movieId` | `...` | `não` | Id do filme que será marcado como assistido. |

#### Exemplos

```json
{
  "movieId": "112341234"
}
```
## Desmarcar filme como assistido

### Método HTTP

`DELETE`

### Caminho da URL

`/accounts/{accountId}/watched-movies/{movieId}`

### Descrição

Esse endpoint desmarca um filme como assistido.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |
| `movieId` | Id do filme assistido. |

### HTTP Headers

| Header | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

## Acessar filmes assistidos por uma conta

### Método HTTP

`GET`

### Caminho da URL

`/accounts/{accountId}/watched-movies`

### Descrição

Esse endpoint retorna a lista de filmes que foram marcados como assistidos por uma conta.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |

### Query String

| Parâmetro | Descrição |
| :--- : | :--- |
| `sortBy` | Critério de ordenação dos filmes. Possiveís valores: `year`. `...` é o valor padrão|
| `sortOrder` | Ordenação da lista. Possíveis valores: `cresc`, `desc`. `desc` é o valor padrão. |
| `filter` | ... |

# Watchlist

Nesta seção...

## Adicionar filme à watchlist

### Método HTTP

`POST`

### Caminho da URL

`/accounts/{accountId}/watchlist`

### Descrição

Esse endpoint adiciona um filme à watchlist da conta.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |

### HTTP Headers

| Header | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição **deve** conter um objeto JSON com o id do filme que será adicionado à watchlist. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `movieId` | `...` | `não` | Id do filme que será adicionado à watchlist. |

#### Exemplos

```json
{
  "movieId": "3412341234"
}
```

## Remover filme da watchlist

### Método HTTP

`DELETE`

### Caminho da URL

`/accounts/{accountId}/watchlist/{movieId}`

### Descrição

Esse endpoint remove um filme da watchlist da conta.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |
| `movieId` | Id do filme presente na watchlist. |

### HTTP Headers

| Header | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

## Acessar filmes da watchlist

### Método HTTP

`GET`

### Caminho da URL

`/accounts/{accountId}/watchlist`

### Descrição

Esse endpoint retorna a lista de filmes presentes na watchlist da conta.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |

# Listas de filmes

Nesta seção...

## Criar lista de filmes

### Método HTTP

`POST`

### Caminho da URL

`/movie-lists`

### Descrição

Esse endpoint cria uma nova lista de filmes.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |

### HTTP Headers

| Header | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição **deve** conter um objeto JSON com as informações necessárias para a criação da nova lista de filmes. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `name` | `string` | `não` | Nome da nova lista de filmes. O nome da nova lista não pode ser a string vazia. |
| `description` | `string` | `sim` | Descrição da nova lista de filmes. |
| `visibility` | `string` | `sim` | Visibilidade da nova lista de filmes. Valores permitidos: `"public"`, `"private"`. `"public"` é o valor padrão. |
| `isRanked` | `boolean` | `sim` | Define se a lista representa um ranking de filmes. `false` é o valor padrão. |

#### Exemplos

```json
{
  "name": "Filmes de terror favoritos",
  "description": "Lista com os meus filmes de terror favoritos",
  "visibility": "public",
  "isRanked": true
}
```

## Acessar informações de uma lista de filmes

### Método HTTP

`GET`

### Caminho da URL

`movie-lists/{movieListId}`

### Descrição

Esse endpoint retorna as informações de uma lista de filmes. Se a lista de filmes for privada um token de autorização é necessário para acessar as informações da lista. As entradas da lista podem ser acessadas através do endpoint [Acessar entradas de uma lista de filmes](#acessar-entradas-de-uma-lista-de-filmes).

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `movieListId` | Id da lista de filmes alvo. |

### HTTP Headers

| Header | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `sim` | ... |

## Editar informações de uma lista de filmes

### Método HTTP

`PUT`

### Caminho da URL

`movie-lists/{movieListId}`

### Descrição

Esse endpoint modifica as informações de uma lista de filmes.  Se a lista de filmes for privada um token de autorização é necessário para modificar as informações da lista. As entradas da lista podem ser modificadas através dos endpoints [Adicionar entrada a uma lista de filmes](#adicionar-entrada-a-uma-lista-de-filmes), [Remover entrada de uma lista de filmes](#remover-entrada-de-uma-lista-de-filmes) e [Editar entrada de uma lista de filmes](#editar-entrada-de-uma-lista-de-filmes).

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `movieListId` | Id da lista de filmes alvo. |

### HTTP Headers

| Header | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `sim` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição **deve** conter um objeto JSON com os novos valores para a lista de filmes. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `name` | `string` | `sim` | Novo nome da lista de filmes. O novo nome da lista não pode ser a string vazia. |
| `description` | `string` | `sim` | Nova descrição da lista de filmes. |
| `visibility` | `string` | `sim` | Nova visibilidade da lista de filmes. Valores permitidos: `"public"`, `"private"`. |
| `isRanked` | `boolean` | `sim` | Novo valor para o atributo `isRanked` da lista de filmes. |

#### Exemplos

```json
{
  "description": "Lista dos meus filmes de terror favoritos",
  "visibility": "private"
}
```

```json
{
  "name": "Meus filmes de terror favoritos",
  "isRanked": false
}
```

## Excluir lista de filmes

### Método HTTP

`DELETE`

### Caminho da URL

`accounts/{accountId}/movie-lists/{movieListId}`

### Descrição

Esse endpoint exclui uma lista de filmes.

### Parâmetros

#### Caminho da URL

| Parâmetro | Descrição | Valores Permitidos |
| :---: | :--- | :--- |
| `accountId` | Id da conta alvo. | Qualquer string em tal formato que identifique uma conta existente. |
| `movieListId` | Id da lista de filmes. | ... |

#### HTTP Headers

| Parâmetro | Opcional | Valores Permitidos |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

## Obter configurações de uma lista de filmes

### Método HTTP

`GET`

### Caminho da URL

`accounts/{accountId}/movie-lists/{movieListId}/configurations`

### Descrição

Esse endpoint retorna a lista de configurações de uma lista de filmes.

### Parâmetros

#### Caminho da URL

| Parâmetro | Descrição | Valores Permitidos |
| :---: | :--- | :--- |
| `accountId` | Id da conta alvo. | Qualquer string em tal formato que identifique uma conta existente. |
| `movieListId` | Id da lista de filmes. | ... |

#### HTTP Headers

| Parâmetro | Opcional | Valores Permitidos |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

## Obter listas de filmes de uma conta

### Método HTTP

`GET`

### Caminho da URL

`/accounts/{accountId}/movie-lists`

### Descrição

Esse endpoint retorna as listas de filmes de uma conta. Se o token de autorização for passado e for válido todas as listas de filmes da conta são retornadas, caso contrário apenas as listas públicas da conta serão retornadas.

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
| `listVisibilityFilter` | ... | ... |

#### HTTP Headers

| Parâmetro | Opcional | Valores Permitidos |
| :---: | :---: | :--- |
| `authorization` | `sim` | ... |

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

#### Exemplos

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

#### Exemplos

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

#### Exemplos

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

#### Exemplos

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

#### Exemplos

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

`accounts/{accountId}/comments/reviews/{reviewMovieId}`

### Descrição

Esse endpoint adiciona um comentário a uma avaliação.

### Parâmetros

#### Caminho da URL

| Parâmetro | Descrição | Valores Permitidos |
| :---: | :--- | :--- |
| `accountId` | Id da conta alvo. | Qualquer string em tal formato que identifique uma conta existente. |
| `reviewMovieId` | Id do filme avaliado. | ... |

#### HTTP Headers

| Parâmetro | Opcional | Valores Permitidos |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

<!-- Ver a questão de quem tem autorização comentar e como vai funcionar isso -->

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter o conteúdo do comentário.

#### Conteúdo

| Parâmetro | Descrição | Opcional | Valores Permitidos |
| :---: | :--- | :---: | :--- |
| `content` | Corpor do comentário. | `não` | ... |

#### Exemplos

```json
{
  "content": "Review do filme"
}
```

## Remover comentário de uma avaliação

### Método HTTP

`DELETE`

### Caminho da URL

`accounts/{accountId}/comments/reviews/{movieId}/{commentId}`

### Descrição

Esse endpoint exclui um comentário feito em uma avaliação.

### Parâmetros

#### Caminho da URL

| Parâmetro | Descrição | Valores Permitidos |
| :---: | :--- | :--- |
| `accountId` | Id da conta alvo. | Qualquer string em tal formato que identifique uma conta existente. |
| `movieId` | Id do filme avaliado. | ... |
| `commentId` | Id do comentário. | ... |

#### HTTP Headers

| Parâmetro | Opcional | Valores Permitidos |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

<!-- Ver a questão de quem tem autorização para comentar e como vai funcionar isso -->

## Editar comentário de uma avaliação

## Obter comentários de uma avaliação

## Curtir avaliação

### Método HTTP

`POST`

### Caminho da URL

`accounts/{accountId}/likes/reviews`

## Deixar de curtir uma avaliação

### Método HTTP

`DELETE`

### Caminho da URL

`accounts/{accountId}/likes/reviews/{reviewMovieId}`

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

<!-- Ver como funcionaria esse endpoint e se seria necessário um outro endpoint para verificar endereços de email e um outro para validar se uma senha atende aos critérios da api-->
