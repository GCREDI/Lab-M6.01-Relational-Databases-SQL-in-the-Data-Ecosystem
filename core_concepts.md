# Core Relational Database Concepts

## Example: Customers and Orders

### Tables

#### Customers Table
Represents people who buy products.

Columns:
- customer_id
- name
- email

#### Orders Table
Represents purchases made by customers.

Columns:
- order_id
- customer_id
- order_date
- total_amount

## Primary Keys

A primary key uniquely identifies each row in a table.

- Customers.customer_id is the primary key because each customer has a unique ID.
- Orders.order_id is the primary key because each order has a unique ID.

## Foreign Keys

A foreign key links one table to another.

- Orders.customer_id is a foreign key.
- It references Customers.customer_id.

This connection shows which customer made each order.

## Relationships

The relationship between Customers and Orders is **one-to-many**.

- One customer can have many orders.
- Each order belongs to only one customer.

This relationship allows us to combine customer and order data when needed.
