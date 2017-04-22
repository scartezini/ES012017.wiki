# Introdução

As descrições das requisições a seguir seguem a seguinte estrutura:

* **\<Ao que a requisição se refere\>**: \<Rota\>
    - => {\<O que vai ser enviado na requisição\>}
    - <= {\<O que vai ser recebido de resposta à requisição\>}

Além disso, os colchetes são usados para simbolizar uma lista.

# Requisições

## Table

### POST:
* **Nova mesa**: /api/table
    - =\> {name}
    - \<= {id, token}

### GET:
* **Por nome**: /api/table/<name>
    - <= {id, name, token}
* **Tudo** (Rota: /table)
    - <= [{id, name, token}]

### DELETE
* **Por id**: /api/table/<id>

## Menu

### GET
* **Tudo**: /api/menu
    - <= [{id, [section]}]

## Notification

### POST
* **Novo objeto**: /api/notification
    - => {table, type, message}
    - <= {id}

### GET
* **Tudo**: /api/notification
    - <= [{id, table, type, message}]
