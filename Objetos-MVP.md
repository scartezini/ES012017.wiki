# Descrição

## Restaurant
* id: String
* name: String
* email: String 
* address: String
* number: String
* cnpj: String
* website: String
* password: String
* notifications: [Notification]
* menu: Menu

## Table
* id: String
* name: String
* token: String

## Menu 
* id: String
* sections: [Section]

## Section
* id: String
* products: [Product]
* name: String

## Product
* id: String
* name: String 
* description: String
* price: Number

## Notification 
* id: String
* table: Table
* type: String
* message: String
* checked: Boolean

# UML
![UML](http://i.imgur.com/EkOXPH2.png)
