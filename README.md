# 🍔 Food Ordering System

A modern, full-stack food ordering platform built with Spring Boot and React, featuring restaurant management, order processing, and user authentication.

[![Java](https://img.shields.io/badge/Java-8+-orange.svg)](https://openjdk.java.net/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.x-green.svg)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-18.x-blue.svg)](https://reactjs.org/)
[![Maven](https://img.shields.io/badge/Maven-3.x-red.svg)](https://maven.apache.org/)
[![Node.js](https://img.shields.io/badge/Node.js-14+-green.svg)](https://nodejs.org/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Running the Application](#-running-the-application)
- [API Documentation](#-api-documentation)
- [Database Schema](#-database-schema)
- [Contributing](#-contributing)
- [License](#-license)

## ✨ Features

### 🍽️ Restaurant Management
- Restaurant registration and approval system
- Menu management with categories and ingredients
- Event management for special promotions
- Restaurant dashboard with analytics

### 👥 User Management
- User registration and authentication
- JWT-based security
- Profile management with address handling
- Role-based access control (Customer, Restaurant Admin, Super Admin)

### 🛒 Ordering System
- Shopping cart functionality
- Real-time order tracking
- Payment integration
- Order history and management

### 📱 Customer Experience
- Restaurant discovery and search
- Menu browsing with filtering
- Review and rating system
- Favorite restaurants and dishes
- Notification system

### 🔐 Security Features
- JWT token authentication
- Password reset functionality
- Role-based authorization
- Secure API endpoints

## 🛠️ Tech Stack

### Backend
- **Java 8+** - Core programming language
- **Spring Boot 2.x** - Application framework
- **Spring Security** - Authentication and authorization
- **Spring Data JPA** - Data persistence
- **MySQL/PostgreSQL** - Database
- **Maven** - Dependency management
- **JWT** - Token-based authentication

### Frontend
- **React 18.x** - User interface library
- **Redux** - State management
- **Tailwind CSS** - Styling framework
- **Axios** - HTTP client
- **React Router** - Navigation

## 📁 Project Structure

```
FoodOrderingSystem/
├── Source/
│   ├── backend-spring-boot/          # Spring Boot backend
│   │   ├── src/main/java/com/foodordering/
│   │   │   ├── config/              # Configuration classes
│   │   │   ├── controller/          # REST API controllers
│   │   │   ├── domain/              # Enums and constants
│   │   │   ├── dto/                 # Data Transfer Objects
│   │   │   ├── Exception/           # Custom exceptions
│   │   │   ├── model/               # Entity models
│   │   │   ├── repository/          # Data access layer
│   │   │   ├── request/             # Request models
│   │   │   ├── response/            # Response models
│   │   │   └── service/             # Business logic
│   │   └── src/main/resources/
│   │       └── application.properties
│   │
│   └── frontend-react/               # React frontend
│       ├── src/
│       │   ├── Admin/               # Admin panel components
│       │   ├── customers/           # Customer-facing components
│       │   ├── SuperAdmin/          # Super admin components
│       │   ├── State/               # Redux state management
│       │   └── Routers/             # Routing configuration
│       └── public/
```

## ⚙️ Prerequisites

Before running this application, ensure you have the following installed:

- **Java 8 or higher** - [Download Java](https://openjdk.java.net/)
- **Maven 3.6+** - [Download Maven](https://maven.apache.org/download.cgi)
- **Node.js 14+** - [Download Node.js](https://nodejs.org/)
- **npm or yarn** - Package managers
- **MySQL 8.0+ or PostgreSQL 12+** - Database server
- **Git** - Version control

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/FoodOrderingSystem.git
cd FoodOrderingSystem/EcommApp
```

### 2. Backend Setup

```bash
# Navigate to backend directory
cd Source/backend-spring-boot

# Install dependencies
mvn clean install

# Configure database in application.properties
# Update database URL, username, and password
```

### 3. Frontend Setup

```bash
# Navigate to frontend directory
cd Source/frontend-react

# Install dependencies
npm install
# or
yarn install
```

## 🏃‍♂️ Running the Application

### Backend

```bash
cd Source/backend-spring-boot

# Run the application
mvn spring-boot:run

# The API will be available at: http://localhost:8080
```

### Frontend

```bash
cd Source/frontend-react

# Start the development server
npm start
# or
yarn start

# The application will be available at: http://localhost:3000
```

## 📚 API Documentation

### Authentication Endpoints
- `POST /api/auth/signup` - User registration
- `POST /api/auth/signin` - User login
- `POST /api/auth/forgot-password` - Password reset request

### Restaurant Endpoints
- `GET /api/restaurants` - List all restaurants
- `POST /api/admin/restaurants` - Create restaurant (Admin only)
- `GET /api/restaurants/{id}` - Get restaurant details

### Menu Endpoints
- `GET /api/restaurants/{id}/menu` - Get restaurant menu
- `POST /api/admin/food` - Add menu item (Admin only)
- `PUT /api/admin/food/{id}` - Update menu item (Admin only)

### Order Endpoints
- `POST /api/orders` - Create new order
- `GET /api/orders` - Get user orders
- `PUT /api/admin/orders/{id}` - Update order status (Admin only)

## 🗄️ Database Schema

The application uses the following main entities:

- **User** - Customer accounts and authentication
- **Restaurant** - Restaurant information and details
- **Food** - Menu items with categories
- **Order** - Customer orders and status
- **Cart** - Shopping cart functionality
- **Review** - Restaurant and food reviews
- **Category** - Food and ingredient categories

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your changes (`git commit -m 'Add some AmazingFeature'`)
4. **Push** to the branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

### Development Guidelines

- Follow Java and JavaScript coding conventions
- Write meaningful commit messages
- Add tests for new features
- Update documentation as needed
- Ensure all tests pass before submitting

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Support

If you have any questions or need help:

- Create an [issue](https://github.com/yourusername/FoodOrderingSystem/issues)
- Contact the development team
- Check the [documentation](docs/)

## 🙏 Acknowledgments

- Spring Boot team for the excellent framework
- React team for the amazing frontend library
- All contributors who helped build this system

---

**Made with ❤️ by the Food Ordering System Team**
