# Introdução

As descrições das requisições a seguir seguem a seguinte estrutura:

* **\<Ao que a requisição se refere\>**: \<Rota\>
    - => {\<O que precisa ser enviado na requisição\>}
    - Resposta
        - <código>: <explicação> (<= \<O que vai ser recebido de resposta à requisição\>)

# Requisições
## Access

### POST
* **Login**: /api/access
    - =\> {token}
    - Resposta
    - 200: Caso o token exista (<= cookie)
    - 301: Caso contrário
## Restaurant

### POST
* **Novo restaurante**: /api/restaurant
    - =\> {name, email, address, number, cnpj, website, password}
    - Resposta
        - 200: Caso todos os componentes sejam passados (<= cookie)
        - 400: Caso contrário

## Table

### POST
* **Nova mesa**: /api/table
    - =\> {name}
    - Resposta
        - 200: Caso o nome seja passado (<= Todo o objeto)
        - 400: Caso contrário
        
### GET
* **Por id**: /api/table/<id>
    - Resposta
        - 200: Para todos os casos (<= Todo o objeto)
* **Tudo** (Rota: /table)
    - Resposta
        - 200: Para todos os casos (<= [Todos os objetos])

### DELETE
* **Por id**: /api/table/<id>
    - Resposta
        - 200: Para todos os casos
## Menu

### GET
* **Tudo**: /api/menu
    - Resposta
        - 200: Para todos os casos (<= [Todos os objetos])
### PUT
* **Por id**: /api/menu/<id>
    - Resposta
        - 200: Para todos os casos

### DELETE
* **Por id**: /api/menu/<id>
    - Resposta
        - 200: Para todos os casos

## Notification

### POST
* **Novo objeto**: /api/notification
    - => {table, type}
    - Resposta
        - 200: Caso mesa e tipo sejam passados (<= Todo o objeto)
        - 400: Caso contrário

### GET
* **Tudo**: /api/notification
    - Resposta
        - 200: Para todos os casos (<= [Todos os objetos])

### DELETE
* **Por id**: /api/notification/<id>
    - Resposta
        - 200: Para todos os casos