# Objects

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
![UML DIAGRAM](http://i.imgur.com/YHpYJa4.png)
