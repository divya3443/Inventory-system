# TechNova Inventory & Order Management System

A web-based Inventory and Order Management System built using HTML, CSS, JavaScript, and JSON Server. The application helps manage products, customer orders, inventory tracking, and sales operations through a simple admin dashboard.

## Features

* Product CRUD Operations (Add, Edit, Delete, View)
* Customer Order Management
* Real-time Product Search
* Product Filtering (Category, Brand, Stock Status)
* Product Sorting (Price, Name, Stock)
* Pagination Support
* Dashboard Analytics
* JSON Server as Mock Backend API
* Responsive User Interface

## Tech Stack

* HTML5
* CSS3
* JavaScript (ES6)
* JSON Server

## Setup

1. Clone the repository
2. Install JSON Server

```bash
npm install -g json-server
```

3. Start the backend server

```bash
json-server --watch db.json --port 3000
```

4. Run the project using Live Server

## Database Structure

```json
{
  "products": [],
  "orders": [],
  "categories": []
}
```

## Author

Divya Dubey
