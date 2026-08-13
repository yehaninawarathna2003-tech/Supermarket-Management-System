# Supermarket Management System

A Java-based Supermarket Management System designed to manage supermarket inventory in a simple and structured way.

The system provides functionality for storing item information, maintaining stock quantities, updating inventory levels, and displaying item details.

## Features

* Store inventory item details
* Manage Item ID and Item Name
* Track available quantity
* Store item prices
* Add stock to existing items
* Remove stock from inventory
* Prevent removal when sufficient stock is not available
* Display inventory item information
* Object-Oriented Programming based implementation

## Technologies Used

* Java
* Java SE 21
* Object-Oriented Programming (OOP)
* Command-Line / Console Output

## Inventory Management

Each inventory item contains the following information:

* Item ID
* Item Name
* Quantity
* Price

The system provides methods to manage and update the inventory.

### Add Stock

Stock quantities can be increased when new items are added to the inventory.

### Remove Stock

Stock quantities can be reduced when items are removed or sold.

The system checks the available quantity before removing stock and displays a warning when there is not enough stock available.

### Display Item Details

Inventory details can be displayed with information such as:

* Item ID
* Item Name
* Available Quantity
* Item Price

## Main Class

The inventory functionality is handled using the `InventoryItem` class.

The class contains:

```text
InventoryItem
│
├── itemId
├── itemName
├── quantity
├── price
│
├── addStock()
├── removeStock()
├── display()
└── getItemId()
```

## Project Purpose

The purpose of this project is to develop a basic supermarket inventory management application while applying Java programming concepts such as:

* Classes and Objects
* Constructors
* Encapsulation
* Methods
* Conditional Statements
* Object-Oriented Programming
* Inventory Management Logic

## Requirements

* Java Development Kit (JDK) 21 or compatible version
* Java IDE such as IntelliJ IDEA, Eclipse, NetBeans, or Visual Studio Code

## How to Run

1. Download or clone the repository.
2. Open the project using a Java-supported IDE.
3. Make sure Java is installed on your computer.
4. Compile the Java source files.
5. Run the main Supermarket Management System class.

## Developer

**Yehani Prabodhya**

## Academic Project

This project was developed as an academic Java programming project.
