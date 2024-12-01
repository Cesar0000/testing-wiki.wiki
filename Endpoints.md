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
  - [Registrar filme como assistido](#registrar-filme-como-assistido)
  - [Excluir registro de filme assistido](#excluir-registro-de-filme-assistido)
  - [Editar registro de filme assistido](#editar-registro-de-filme-assistido)
  - [Acessar registros de filmes assistidos de uma conta](#acessar-registros-de-filmes-assistidos-de-uma-conta)
- [Watchlists](#watchlists)
  - [Adicionar entrada à watchlist de uma conta](#adicionar-entrada-à-watchlist-de-uma-conta)
  - [Remover entrada da watchlist de uma conta](#remover-entrada-da-watchlist-de-uma-conta)
  - [Buscar entradas de watchlists](#buscar-entradas-de-watchlists)
- [Listas de filmes](#listas-de-filmes)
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

Esse endpoint cria uma nova conta e retorna o id da conta criada.

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter um objeto JSON com as informações necessárias para a criação da nova conta. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `username` | `string` | `não` | Username da nova conta. |
| `email` | `string` | `não` | Endereço de e-mail da nova conta. |
| `password` | `string` | `não` | Senha da nova conta. |
| `name` | `string` | `sim` | Nome exibido nos lugares onde a conta é mencionada. Se não for definido o username será usado. |
| `bio` | `string` | `sim` | Biografia da conta. |

`password` precisa satisfazer os seguintes critérios:
- Primeiro critério
- Segundo critério

#### Exemplos

```json
{
  "username": "cthulhu002",
  "email": "exemplo@gmail.com",
  "password": "4h8d2l0g",
  "name": "Júlio",
  "bio": "Estudante de engenharia\n24 anos"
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
| `email` | `string` | `sim` | Novo endereço de e-mail. |
| `name` | `string` | `sim` | Novo nome. |
| `bio` | `string` | `sim` | Nova bio. |

#### Exemplos

```json
{
  "bio": "Estudante de engenharia\n24 anos\nCasado"
}
```

```json
{
  "email": "new.email@gmail.com",
  "name": "Júlio César"
}
```

## Buscar contas

### Método HTTP

`GET`

### Caminho da URL

`/accounts`

### Descrição

Esse endpoint retorna as contas que correspondem a string de busca passada na query string. `username` e `name` são os campos das contas considerados durante a busca.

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
| `newPassword` | `string` | `não` | Nova senha da conta. |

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

`/accounts/{accountId}/followed-accounts`

### Descrição

Esse endpoint permite com que uma conta começe a seguir uma outra conta.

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

`/accounts/{accountId}/followed-accounts/{followedAccountId}`

#### Descrição

Esse endpoint permite com que uma conta deixe de seguir uma outra conta.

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

`/accounts/{accountId}/followed-accounts`

### Descrição

Esse endpoint retorna as contas seguidas por uma determinada conta.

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

Esse endpoint retorna as contas seguidas por uma determinada conta.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |

## Registrar filme como assistido

### Método HTTP

`POST`

### Caminho da URL

`/accounts/{accountId}/movie-watched-records/`

### Descrição

Esse endpoint registra que um filme foi assistido por uma determinada conta.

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

O corpo da requisição deve conter um objeto JSON com as informações necessárias para criar o registro. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `movieId` | `...` | `não` | Id do filme que será marcado como assistido. |
| `watchedAtDate` | `...` | `não` | Data em que o filme foi assistido. |

#### Exemplos

```json
{
  "movieId": "112341234",
  "watchedAtDate": "..."
}
```

## Excluir registro de filme assistido

### Método HTTP

`DELETE`

### Caminho da URL

`/accounts/{accountId}/movie-watched-records/{movieId}`

### Descrição

Esse endpoint exclui um registro de filme assistido.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |
| `movieId` | Id do filme assistido. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

## Editar registro de filme assistido

### Método HTTP

`PATCH`

### Caminho da URL

`/accounts/{accountId}/movie-watched-records/{movieId}`

### Descrição

Esse endpoint edita um registro de filme assistido.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `accountId` | Id da conta alvo. |
| `movieId` | Id do filme assistido. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter um objeto JSON com as novas informações para o registro. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `watchedAtDate` | `...` | `não` | Nova data. |

#### Exemplos

```json
{
  "watchedAtDate": "..."
}
```

## Acessar registros de filmes assistidos de uma conta

### Método HTTP

`GET`

### Caminho da URL

`/accounts/{accountId}/movie-watched-records`

### Descrição

Esse endpoint retorna os registros de filmes assistidos de uma conta.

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

# Watchlists

Nesta seção...

## Adicionar entrada à watchlist de uma conta

### Método HTTP

`POST`

### Caminho da URL

`/watchlist-entries`

### Descrição

Esse endpoint adiciona uma entrada a watchlist de uma conta e retorna o id da nova entrada.

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter um objeto JSON com as informações necessárias para a criação da nova entrada. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `accountId` | `String` | `não` | Id da conta. |
| `movieId` | `...` | `não` | Id do filme. |

#### Exemplos

```json
{
  "accountId": "2l2jfof-alsdf-alasf-sadf",
  "movieId": "3412341234"
}
```

## Remover entrada da watchlist de uma conta

### Método HTTP

`DELETE`

### Caminho da URL

`/watchlist-entries/{watchlistEntryId}`

### Descrição

Esse endpoint remove uma entrada da watchlist de uma conta.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `watchlistEntryId` | Id da entrada alvo. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

## Buscar entradas de watchlists

### Método HTTP

`GET`

### Caminho da URL

`/watchlist-entries`

### Descrição

Esse endpoint retorna as entradas de watchlists correspondentes aos parâmetros passados na query string.

### Query String

| Parâmetro | Descrição |
| :--- : | :--- |
| `accountId` | Id da conta a qual as entradas devem pertencer. |
| `movieId` | Id do filme que deve estar associado as entradas. |

# Listas de filmes

Nesta seção...

## Criar lista de filmes

### Método HTTP

`POST`

### Caminho da URL

`/movie-lists`

### Descrição

Esse endpoint cria uma nova lista de filmes e retorna o id da lista de filmes criada.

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
| `name` | `string` | `não` | Nome da lista de filmes. |
| `description` | `string` | `sim` | Descrição da lista de filmes. |
| `visibility` | `string` | `sim` | Visibilidade da lista de filmes. Valores permitidos: `"public"`, `"private"`. `"public"` é o valor padrão. |
| `rankabiltiy` | `boolean` | `sim` | Define se a lista representa um ranking de filmes ou não. `false` é o valor padrão. |

#### Exemplos

```json
{
  "accountId": "...",
  "name": "Filmes de terror favoritos",
  "description": "Lista com os meus filmes de terror favoritos",
  "visibility": "public",
  "rankability": true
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
| `rankability` | `boolean` | `sim` | Novo valor para o atributo. |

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
  "rankability": false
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

Esse endpoint retorna as listas de filmes públicas correspondentes aos parâmetros passados na query string. Se um token de autorização for passado as listas privadas da conta associada ao token passado também podem ser retornadas.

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

Esse endpoint adiciona uma entrada a uma lista de filmes e retorna o id da nova entrada criada.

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

`/movie-lists/{movieListId}/entries/{movieListEntryId}`

### Descrição

Esse endpoint exclui uma entrada de uma lista de filmes.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `movieListId` | Id da lista de filmes alvo. |
| `movieListEntryId` | Id da entrada da lista de filmes. |

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

## Editar entrada de uma lista de filmes

### Método HTTP

`PATCH`

### Caminho da URL

`/movie-lists/{movieListId}/entries/{movieListEntryId}`

### Descrição

Esse endpoint modifica uma entrada de uma lista de filmes.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `movieListId` | Id da lista de filmes alvo. |
| `movieListEntryId` | Id da entrada da lista de filmes. |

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
| `position` | `number` | `sim` | Nova posição da entrada da lista de filmes. |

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

Esse endpoint cria uma avaliação para um filme e retorna o id da avaliação criada.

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
| `commentability` | `string` | `sim` | Define quais contas têm permissão para comentar na avaliação. Possíveis valores: `"anyone"`, `"friends"`, `"owner"`. `"anyone"` é o valor padrão. `"friends"` permite apenas que contas seguidas comentem na avaliação. `"owner"` permite apenas que a conta que criou a review comente. |

#### Exemplos

```json
{
  "accountId": "...",
  "movieId": "...",
  "content": "Review do filme",
  "rating": 5,
  "commentability": "friends"
}
```

## Acessar avaliação

### Método HTTP

`GET`

### Caminho da URL

`/reviews/{reviewId}`

### Descrição

Esse endpoint retorna a avaliação selecionada.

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

Esse endpoint modifica a avaliação selecionada.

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
| `rating` | `number` | `sim` | Nova nota para o filme. |
| `commentability` | `string` | `sim` | Novo valor para o atributo. |

#### Exemplos

```json
{
  "content": "Nova review do filme",
  "rating": 6
}
```

```json
{
  "commentability": "owner"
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

Esse endpoint permite com que uma conta curta uma avaliação de um filme.

### Request Header

| Campo | Opcional | Descrição |
| :---: | :---: | :--- |
| `authorization` | `não` | ... |

### Request Body

#### Content-Type

`application/json`

#### Descrição

O corpo da requisição deve conter um objeto JSON com as informações necessárias para a avaliação ser curtida. Os membros do objeto JSON são descritos na tabela abaixo:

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

`/likes/review-likes/{reviewLikeId}`

### Descrição

Esse endpoint permite com que uma conta deixe de curtir uma avaliação de um filme.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `reviewLikeId` | Id da curtida. |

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

Esse endpoint retorna as curtidas em avaliações de filmes correspondentes aos parâmetros passados na query string.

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

O corpo da requisição deve conter um objeto JSON com as informações necessárias para o filme ser curtido. Os membros do objeto JSON são descritos na tabela abaixo:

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

`/likes/movie-likes/{movieLikeId}`

### Descrição

Esse endpoint permite com que uma conta deixe de curtir um filme.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `movieLikeId` | Id da curtida. |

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

O corpo da requisição deve conter um objeto JSON com as informações necessárias para a lista de filmes ser curtida. Os membros do objeto JSON são descritos na tabela abaixo:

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

`/likes/movie-list-likes/{movieListLikeId}`

### Descrição

Esse endpoint permite com que uma conta deixe de curtir uma lista de filmes.

### Parâmetros do caminho da URL

| Parâmetro | Descrição |
| :---: | :--- |
| `movieListLikeId` | Id da curtida. |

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

O corpo da requisição deve conter um objeto JSON com as informações necessárias para criar o comentário. Os membros do objeto JSON são descritos na tabela abaixo:

| Membro | Tipo | Opcional | Descrição |
| :---: | :---: | :---: | :--- |
| `accountId` | `...` | `não` | Id da conta a qual o comentário pertencerá. |
| `reviewId` | `...` | `não` | Id da avaliação a qual o comentário será adicionado. |
| `content` | `...` | `não` | Conteúdo do comentário. |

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

`PATCH`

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

`accounts/{accountId}/activities/own`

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

`accounts/{accountId}/activities/friends`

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

`accounts/{accountId}/activities/incoming`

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
