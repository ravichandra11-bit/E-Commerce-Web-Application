# E-Commerce Web Application

## Project Overview
A full-stack E-Commerce Web Application developed to provide a basic online shopping experience with product management, cart handling, checkout, user authentication, and order tracking.

## Features

### User Features
- User registration and login
- Browse product catalog
- View product details
- Add products to cart
- Update cart quantity
- Checkout and place orders
- View order history and order status

### Admin Features
- Admin authentication
- Add new products
- Update product details
- Delete products
- Manage orders
- Update order status

## Technology Stack

### Frontend
- React.js
- HTML
- CSS
- JavaScript
- Axios for API communication

### Backend
- Node.js
- Express.js
- REST API architecture
- JWT authentication

### Database
- MongoDB (can be replaced with MySQL/PostgreSQL)

## Project Structure

```
ECommerce_Web_Application
|
|-- frontend
|   |-- src
|   |-- public
|
|-- backend
|   |-- controllers
|   |-- models
|   |-- routes
|   |-- middleware
|   |-- server.js
|
|-- README.md
```

## API Modules

### Authentication APIs
- Register user
- Login user
- Role-based access control

### Product APIs
- Create product
- Get products
- Update product
- Delete product

### Order APIs
- Create order
- Get orders
- Update order status

## Database Collections

### Users
Stores user details:
- name
- email
- password
- role

### Products
Stores:
- product name
- description
- price
- category
- stock

### Orders
Stores:
- user details
- products
- total amount
- order status

## Installation

### Backend
```
cd backend
npm install
npm start
```

### Frontend
```
cd frontend
npm install
npm start
```

## Future Enhancements
- Online payment integration
- Product reviews and ratings
- Search and filtering
- Wishlist feature
- Real-time order tracking

## Project Objective
This project demonstrates full-stack development concepts including frontend development, backend API creation, authentication, authorization, and database integration.
