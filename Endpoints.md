Todos os endpoints implementados nesse projeto são descritos em detalhes neste documento. Os endpoints estão agrupados em categorias. Parâmetros em caminhos URL são sempre obrigatórios e parâmetros da query string são sempre opcionais.

# Lista de endpoints

- [Autentificação](#autentificação)
  - [Obter token de autentificação]()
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
  - [Buscar listas de filmes](#buscar-listas-de-filmes)
  - [Adicionar entrada a uma lista de filmes](#adicionar-entrada-a-uma-lista-de-filmes)
  - [Remover entrada de uma lista de filmes](#remover-entrada-de-uma-lista-de-filmes)
  - [Editar entrada de uma lista de filmes](#editar-entrada-de-uma-lista-de-filmes)
  - [Acessar entradas de uma lista de filmes](#acessar-entradas-de-uma-lista-de-filmes)
- [Filmes](#filmes)
  - [Buscar filmes](#buscar-filmes)
  - [Acessar informações de um filme](#acessar-informações-de-um-filme)
  - [Acessar cartaz de um filme](#acessar-cartaz-de-um-filme)
- [Avaliações](#avaliações)
  - [Avaliar filme](#avaliar-filme)
  - [Acessar avaliação](#acessar-avaliação)
  - [Editar avaliação](#editar-avaliação)
  - [Excluir avaliação de um filme](#excluir-avaliação-de-um-filme)
  - [Buscar avaliações](#buscar-avaliações)
  - [Acessar quem pode comentar em uma lista de filmes](#acessar-quem-pode-comentar-em-uma-lista-de-filmes)
  - [Editar quem pode comentar em uma lista de filmes](#editar-quem-pode-comentar-em-uma-lista-de-filmes)
- [Curtidas](#curtidas)
  - [Curtir avaliação](#curtir-avaliação)
  - [Deixar de curtir avaliação](#deixar-de-curtir-avaliação)
  - [Buscar curtidas em avaliações](#buscar-curtidas-em-avaliações)
  - [Curtir filme](#curtir-filme)
  - [Deixar de curtir filme](#deixar-de-curtir-filme)
  - [Buscar curtidas em filmes](#buscar-curtidas-em-filmes)
  - [Curtir lista de filmes](#curtir-lista-de-filmes)
  - [Deixar de curtir lista de filmes](#deixar-de-curtir-lista-de-filmes)
  - [Buscar curtidas em listas de filmes](#buscar-curtidas-em-listas-de-filmes)
- [Comentários](#comentários)
  - [Adicionar comentário a uma avaliação](#adicionar-comentário-a-uma-avaliação)
  - [Remover comentário de uma avaliação](#remover-comentário-de-uma-avaliação)
  - [Editar comentário de uma avaliação](#editar-comentário-de-uma-avaliação)
  - [Buscar comentários em avaliações](#buscar-comentários-em-avaliações)
- [Histórico de ações](#histórico-de-ações)
  - [Obter histórico de ações de uma conta](#obter-histórico-de-ações-de-uma-conta)
  - [Obter histórico de ações das contas seguidas por uma conta](#obter-histórico-das-ações-de-contas-seguidas-por-uma-conta)
  - [Obter histórico de ações direcionadas a uma conta](#obter-histórico-de-ações-direcionadas-a-uma-conta)
- [Outros](#outros)
  - [Verificar username]()
  - [Verificar email]()
  - [Verificar password]()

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

O corpo da requisição deve conter um objeto JSON com as informações necessárias para a criação da nova conta. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `username` | `string` | `não` | Username da nova conta. O username não pode ser a string vazia. |
| `email` | `string` | `não` | Endereço de e-mail da nova conta. O endereço de e-mail deve ser válido. |
| `password` | `string` | `não` | Senha da nova conta. A senha deve atender aos critérios descritos abaixo. |
| `givenName` | `string` | `sim` | Nome próprio do usuário. |
| `familyName` | `string` | `sim` | Sobrenome do usuário. |
| `bio` | `string` | `sim` | Biografia do usuário. |
| `favoriteMovies` | `array` de elementos `` | `sim` | Lista de filmes favoritos do usuário. A lista de filmes favoritos deve atender aos critérios descritos abaixo. |

Restrições:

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

### Request Header

| Campo | Opcional | Descrição |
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

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

## Editar configurações de uma conta

### Método HTTP

`PATCH`

### Caminho da URL

`/accounts/{accountId}/configurations`

### Descrição

Esse endpoint modifica os valores atuais das configurações de uma conta.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter um objeto JSON com os novos valores para as configurações da conta. Os membros do objeto JSON são descritos na tabela abaixo:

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

`POST`

### Caminho da URL

`/accounts/{accountId}/password`

### Descrição

Esse endpoint modifica a senha de uma conta.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter um objeto JSON com a senha atual e a nova senha. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `currentPassword` | `string` | `não` | Senha atual da conta. |
| `newPassword` | `string` | `não` | Nova senha da conta. Deve satisfazer os critérios para senhas descrito em [Criar conta](#criar-conta). |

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

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter um objeto JSON com o id da conta que será seguida. Os membros do objeto JSON são descritos na tabela abaixo:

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

### Request Header

| Campo | Opcional | Descrição |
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

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter um objeto JSON com o id do filme que será marcado como assistido. Os membros do objeto JSON são descritos na tabela abaixo:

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

### Request Header

| Campo | Opcional | Descrição |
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
| `sortBy` | Critério de ordenação dos filmes. Possiveís valores: `year`. `...` é o valor padrão. |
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

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter um objeto JSON com o id do filme que será adicionado à watchlist. Os membros do objeto JSON são descritos na tabela abaixo:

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

### Request Header

| Campo | Opcional | Descrição |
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

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter um objeto JSON com as informações necessárias para a criação da nova lista de filmes. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `accountId` | `...` | `não` | Id da conta a qual a lista de filmes pertencerá. |
| `name` | `string` | `não` | Nome da nova lista de filmes. O nome da nova lista não pode ser a string vazia. |
| `description` | `string` | `sim` | Descrição da nova lista de filmes. |
| `visibility` | `string` | `sim` | Visibilidade da nova lista de filmes. Valores permitidos: `"public"`, `"private"`. `"public"` é o valor padrão. |
| `isRanked` | `boolean` | `sim` | Define se a lista representa um ranking de filmes. `false` é o valor padrão. |

#### Exemplos

```json
{
  "accountId": "...",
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

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `sim` | ... |

## Editar informações de uma lista de filmes

### Método HTTP

`PATCH`

### Caminho da URL

`movie-lists/{movieListId}`

### Descrição

Esse endpoint modifica as informações de uma lista de filmes. As entradas da lista podem ser modificadas através dos endpoints [Adicionar entrada a uma lista de filmes](#adicionar-entrada-a-uma-lista-de-filmes), [Remover entrada de uma lista de filmes](#remover-entrada-de-uma-lista-de-filmes) e [Editar entrada de uma lista de filmes](#editar-entrada-de-uma-lista-de-filmes).

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `movieListId` | Id da lista de filmes alvo. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `sim` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter um objeto JSON com os novos valores para a lista de filmes. Os membros do objeto JSON são descritos na tabela abaixo:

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

`movie-lists/{movieListId}`

### Descrição

Esse endpoint exclui uma lista de filmes.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `movieListId` | Id da lista de filmes alvo. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

## Buscar listas de filmes

### Método HTTP

`GET`

### Caminho da URL

`/movie_lists`

### Descrição

Esse endpoint retorna as listas de filmes públicas correspondentes aos parâmetros passados na query string. Se um token de autorização for passada as listas privadas da conta associada ao token passado também serão retornadas.

### Query String

| Parâmetro | Descrição |
| :--- : | :--- |
| `accountId` | Id da conta a qual as listas de filmes devem pertencer. |
| `movieId` | Id do filme que deve fazer parte das listas de filmes. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `sim` | ... |

## Adicionar entrada a uma lista de filmes

### Método HTTP

`POST`

### Caminho da URL

`/movie-lists/{movieListId}/entries`

### Descrição

Esse endpoint adiciona uma entrada a uma lista de filmes.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `movieListId` | Id da lista de filmes alvo. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter um objeto JSON com as informações da nova entrada. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `movieId` | `...` | `não` | Id do filme. |
| `description` | `string` | `sim` | Descrição da entrada. |
| `position` | `number` | `sim` | Posição na lista onde a entrada será inserida. Deve ser um número inteiro maior que 0. Se não for especificado a entrada será inserida no final da lista. |

#### Exemplos

```json
{
  "movieId": "34223452",
  "description": "Descrição da entrada",
  "position": 10
}
```

## Remover entrada de uma lista de filmes

### Método HTTP

`DELETE`

### Caminho da URL

`/movie-lists/{movieListId}/entries/{movieId}`

### Descrição

Esse endpoint exclui uma entrada de uma lista de filmes.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `movieListId` | Id da lista de filmes alvo. |
| `movieId` | Id do filme associado á entrada. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

## Editar entrada de uma lista de filmes

### Método HTTP

`PATCH`

### Caminho da URL

`/movie-lists/{movieListId}/entries/{movieId}`

### Descrição

Esse endpoint modifica uma entrada de uma lista de filmes.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `movieListId` | Id da lista de filmes alvo. |
| `movieId` | Id do filme associado á entrada. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter um objeto JSON com os novos valores para a entrada da lista de filmes. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `description` | `string` | `sim` | Nova descrição da entrada da lista de filmes. |
| `position` | `number` | `sim` | Nova posição da entrada da lista de filmes. Deve obedecer os mesmos critérios usados em [Adicionar entrada a uma lista de filmes](#adicionar-entrada-a-uma-lista-de-filmes). |

#### Exemplos

```json
{
  "description": "Nova descrição da entrada",
  "position": 10
}
```

## Acessar entradas de uma lista de filmes

### Método HTTP

`GET`

### Caminho da URL

`movie-lists/{movieListId}/entries`

### Descrição

Esse endpoint retorna as entradas de uma lista de filmes. Se a lista for privada um token de autorização precisa ser passado.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `movieListId` | Id da lista de filmes alvo. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `sim` | ... |

# Filmes

Nesta seção...

## Buscar filmes

### Método HTTP

`GET`

### Caminho da URL

`/movies`

### Descrição

Esse endpoint retorna os filmes correspondentes aos parâmetros passados na query string.

### Query String

| Parâmetro | Descrição |
| :--- : | :--- |
| `sortBy` | Critério de ordenação dos filmes. Possiveís valores: `year`. `...` é o valor padrão. |
| `sortOrder` | Ordenação da lista. Possíveis valores: `cresc`, `desc`. `desc` é o valor padrão. |
| `filter` | ... |

## Acessar informações de um filme

### Método HTTP

`GET`

### Caminho da URL

`/movies/{movieId}`

### Descrição

Esse endpoint retorna as informações de um determinado filme.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `movieId` | Id do filme. |

## Acessar cartaz de um filme

### Método HTTP

`GET`

### Caminho da URL

`/movies/{movieId}/poster`

### Descrição

Esse endpoint retorna o cartaz de um determinado filme.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `movieId` | Id do filme. |

# Avaliações

Nesta seção...

## Avaliar filme

### Método HTTP

`POST`

### Caminho da URL

`/reviews`

### Descrição

Esse endpoint permite com que uma conta avalie um determinado filme.

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter um objeto JSON com as informações necessárias para a criação da avaliação. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `accountId` | `...` | `não` | Id da conta a qual a avaliação pertencerá. |
| `movieId` | `...` | `não` | Id do filme que será avaliado. |
| `content` | `string` | `não` | Conteúdo da avaliação. |
| `rating` | `number` | `não` | Nota para o filme. Deve ser um inteiro no intervalo [1, 10]. 1 significa metade de uma estrela, enquanto 10 significa 5 estrelas. |
| `allowCommentsFrom` | `string` | `sim` | Define quais contas têm permissão para comentar na avaliação. Possíveis valores: `"anyone"`, `"friends"`, `"you"`. `"anyone"` é o valor padrão e `"friends"` permite apenas que contas seguidas comentem na avaliação. |

#### Exemplos

```json
{
  "accountId": "...",
  "movieId": "...",
  "content": "Review do filme",
  "rating": 5,
  "allowCommentsFrom": "friends"
}
```

## Acessar avaliação

### Método HTTP

`GET`

### Caminho da URL

`/reviews/{reviewId}`

### Descrição

Esse endpoint retorna uma determinada avaliação.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `reviewId` | Id da avaliação alvo. |

## Editar avaliação

### Método HTTP

`PATCH`

### Caminho da URL

`/reviews/{reviewId}`

### Descrição

Esse endpoint modifica uma avaliação.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `reviewId` | Id da avaliação alvo. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter um objeto JSON com os novos valores para a avaliação. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `content` | `string` | `sim` | Novo conteúdo da avaliação. |
| `rating` | `number` | `sim` | Nova nota para o filme. Deve obedecer os mesmos critérios que em [Avaliar filme](#avaliar-filme). |

#### Exemplos

```json
{
  "content": "Nova review do filme",
  "rating": 6
}
```

## Excluir avaliação de um filme

### Método HTTP

`DELETE`

### Caminho da URL

`/reviews/{reviewId}`

### Descrição

Esse endpoint exclui uma avalição de um filme.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `reviewId` | Id da avaliação alvo. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

## Buscar avaliações

### Método HTTP

`GET`

### Caminho da URL

`/reviews`

### Descrição

Esse endpoint retorna as avaliações correspondentes aos parâmetros passados na query string.

### Query String

| Parâmetro | Descrição |
| :--- : | :--- |
| `accountId` | Id da conta a qual as avalições devem pertencer. |
| `movieId` | Id do filme avaliado. |

## Acessar quem pode comentar em uma lista de filmes

### Método HTTP

`GET`

### Caminho da URL

`/reviews/{reviewId}/accounts-allowed-to-comment`

### Descrição

Esse endpoint retorna quais contas possuem permissão para comentar em uma avalição.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `reviewId` | Id da avalição alvo. |

## Editar quem pode comentar em uma lista de filmes

### Método HTTP

`PUT`

### Caminho da URL

`/reviews/{reviewId}/accounts-allowed-to-comment`

### Descrição

Esse endpoint modifica quais contas possuem permissão para comentar em uma avaliação.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `reviewId` | Id da avalição alvo. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve  conter um objeto JSON com o novo valor para a avaliação. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `allowCommentsFrom` | `string` | `não` | Define quais contas têm permissão para comentar na avaliação. Possíveis valores: `"anyone"`, `"friends"`, `"you"`. `"friends"` permite apenas que contas seguidas comentem na avaliação. |

#### Exemplos

```json
{
  "allowCommentsFrom": "anyone"
}
```

# Curtidas

Nesta seção...

## Curtir avaliação

### Método HTTP

`POST`

### Caminho da URL

`/likes/review-likes`

### Descrição

Esse endpoint permite com que uma conta curta uma avaliação.

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter um objeto JSON com as informações necessárias para registrar a curtida. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `accountId` | `...` | `não` | Id da conta que curtirá a avaliação. |
| `reviewId` | `...` | `não` | Id da avaliação que será curtida. |

#### Exemplos

```json
{
  "accountId": "...",
  "reviewId": "...",
}
```

## Deixar de curtir avaliação

### Método HTTP

`DELETE`

### Caminho da URL

`/likes/review-likes/{accountId}/{reviewId}`

### Descrição

Esse endpoint permite com que uma conta deixe de curtir uma avaliação.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta que curtiu a avaliação. |
| `reviewId` | Id da avaliação que foi curtida. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

## Buscar curtidas em avaliações

### Método HTTP

`GET`

### Caminho da URL

`/likes/review-likes`

### Descrição

Esse endpoint retorna as curtidas em avaliações correspondentes aos parâmetros passados na query string.

### Query String

| Parâmetro | Descrição |
| :--- : | :--- |
| `accountId` | Id da conta a qual as curtidas pertencem. |
| `reviewId` | Id da avaliação curtida. |

## Curtir filme

### Método HTTP

`POST`

### Caminho da URL

`/likes/movie-likes`

### Descrição

Esse endpoint permite com que uma conta curta um filme.

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter um objeto JSON com as informações necessárias para registrar a curtida. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `accountId` | `...` | `não` | Id da conta que curtirá a avaliação. |
| `movieId` | `...` | `não` | Id do filme que será curtido. |

#### Exemplos

```json
{
  "accountId": "...",
  "movieId": "...",
}
```

## Deixar de curtir filme

### Método HTTP

`DELETE`

### Caminho da URL

`/likes/movie-likes/{accountId}/{movieId}`

### Descrição

Esse endpoint permite com que uma conta deixe de curtir um filme.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta que curtiu o filme. |
| `movieId` | Id do filme que foi curtido. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

## Buscar curtidas em filmes

### Método HTTP

`GET`

### Caminho da URL

`/likes/movie-likes`

### Descrição

Esse endpoint retorna as curtidas em filmes correspondentes aos parâmetros passados na query string.

### Query String

| Parâmetro | Descrição |
| :--- : | :--- |
| `accountId` | Id da conta a qual as curtidas pertencem. |
| `movieId` | Id do filme curtido. |

## Curtir lista de filmes

### Método HTTP

`POST`

### Caminho da URL

`/likes/movie-list-likes`

### Descrição

Esse endpoint permite com que uma conta curta uma lista de filmes.

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter um objeto JSON com as informações necessárias para registrar a curtida. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `accountId` | `...` | `não` | Id da conta que curtirá a avaliação. |
| `movieListId` | `...` | `não` | Id da lista de filmes que será curtida. |

#### Exemplos

```json
{
  "accountId": "...",
  "movieListId": "...",
}
```

## Deixar de curtir lista de filmes

### Método HTTP

`DELETE`

### Caminho da URL

`/likes/movie-list-likes/{accountId}/{movieListId}`

### Descrição

Esse endpoint permite com que uma conta deixe de curtir uma lista de filmes.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta que curtiu a lista de filmes. |
| `movieListId` | Id da lista de filmes que foi curtida. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

## Buscar curtidas em listas de filmes

### Método HTTP

`GET`

### Caminho da URL

`/likes/movie-list-likes`

### Descrição

Esse endpoint retorna as curtidas em listas de filmes correspondentes aos parâmetros passados na query string.

### Query String

| Parâmetro | Descrição |
| :--- : | :--- |
| `accountId` | Id da conta a qual as curtidas pertencem. |
| `movieListId` | Id da lista de filmes curtida. |

# Comentários

Nesta seção...

## Adicionar comentário a uma avaliação

### Método HTTP

`POST`

### Caminho da URL

`/comments/review-comments`

### Descrição

Esse endpoint adiciona um comentário a uma avaliação.

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter um objeto JSON com as informações necessárias para registrar o comentário. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `accountId` | `...` | `não` | Id da conta a qual o comentário pertencerá. |
| `reviewId` | `...` | `não` | Id da avaliação a qual o comentário será adicionado. |
| `content` | `...` | `não` | Conteúdo do comentário. A string vazia não é permitida. |

#### Exemplos

```json
{
  "accountId": "...",
  "reviewId": "...",
  "content": "Corpo do comentário"
}
```

## Remover comentário de uma avaliação

### Método HTTP

`DELETE`

### Caminho da URL

`/comments/review-comments/{commentId}`

### Descrição

Esse endpoint remove um comentário de uma avaliação.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `commentId` | Id do comentário da avaliação. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

## Editar comentário de uma avaliação

### Método HTTP

`PUT`

### Caminho da URL

`/comments/review-comments/{commentId}`

### Descrição

Esse endpoint modifica um comentário de uma avaliação.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `commentId` | Id do comentário da avaliação. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter um objeto JSON com o novo contéudo do comentário. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `content` | `...` | `não` | Novo conteúdo do comentário. A string vazia não é permitida. |

#### Exemplos

```json
{
  "content": "Novo corpo do comentário"
}
```

## Buscar comentários em avaliações

### Método HTTP

`GET`

### Caminho da URL

`/comments/review-comments`

### Descrição

Esse endpoint retorna os comentários em avaliações correspondentes aos parâmetros passados na query string.

### Query String

| Parâmetro | Descrição |
| :--- : | :--- |
| `accountId` | Id da conta a qual os comentários em avaliações pertencem. |
| `reviewId` | Id da avaliação comentada. |

# Histórico de ações

Nesta seção...

## Obter histórico de ações de uma conta

### Método HTTP

`GET`

### Caminho da URL

`accounts/{accountId}/activity/own`

### Descrição

Esse endpoint permite obter o histórico de ações de uma conta.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

<!-- Ver se vão exister parâmetros para filtragem nesse endpoint e nos outros dessa categoria -->

## Obter histórico de ações das contas seguidas por uma conta

### Método HTTP

`GET`

### Caminho da URL

`accounts/{accountId}/activity/friends`

### Descrição

Esse endpoint permite obter o histórico de ações das contas seguidas por uma conta.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

## Obter histórico de ações direcionadas a uma conta

### Método HTTP

`GET`

### Caminho da URL

`accounts/{accountId}/activity/incoming`

### Descrição

Esse endpoint permite obter o histórico de ações derecionados a uma conta. Explicar melhor...

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

# Outros

Nesta seção...

## Verificar username

<!-- Ver como funcionaria esse endpoint e se seria necessário um outro endpoint para verificar endereços de email e um outro para validar se uma senha atende aos critérios da api-->
