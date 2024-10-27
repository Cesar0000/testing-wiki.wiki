# Database Schema Documentation

This document provides a detailed description of the relational database schema used by the project. Each table is outlined with its columns, data types, constraints, indices, and relationships to other tables. this documentation can be used as a reference for developer and stakeholders working with the database.

## Table of Contents

- [ER Diagram](er-diagram)
- [Tables](#tables)
  - [users](#table-users)
  - [movie_lists](#table-movie_lists)

## ER Diagram

## Tables

### Table: users

**Description**: Short description of the table's purpose

**Colunas**:
| Coluna | Descrição |
| --- | --- |
| id | Id do usuário |
| email | Armazena o endereço de email do usuário |
| password | Senha da conta do usuário |

**PostgreSQL Definition**:
```sql
CREATE TABLE users (
  id INTEGER,
  name TEXT,
  PRIMARY KEY (id)
)
```

---

### Table: movie_lists
