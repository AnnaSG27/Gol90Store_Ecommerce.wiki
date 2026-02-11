
classDiagram

class Store {
  id
  name
  description
  subdomain
}

class User {
  id
  email
  password
  role
}

class Product {
  id
  name
  price
  stock
  status
}

class Order {
  id
  totalAmount
  status
  createdAt
}

class OrderItem {
  quantity
  priceAtPurchase
}

class Payment {
  id
  status
  reference
  timestamp
}

Store "1" --> "1..*" Product
Store "1" --> "1..*" User
Product "1" --> "0..*" OrderItem
Order "1" --> "1..*" OrderItem
Order "1" --> "1" Payment
