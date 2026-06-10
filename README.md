# 🍔 Food Ordering System

A full-stack web application that streamlines the food ordering process for customers and restaurant administrators. The platform allows users to browse menus, place orders, manage carts, and track purchases through an intuitive interface while providing administrators with tools to manage products, orders, and customer data.

## 📌 Project Overview

The Food Ordering System was developed to simulate a real-world online food ordering platform similar to Foodpanda or GrabFood. The project focuses on delivering a seamless ordering experience while demonstrating full-stack web development concepts including user authentication, database management, order processing, and responsive UI design.

This project showcases my ability to design and develop a complete web application from frontend to backend while applying software engineering principles such as modular architecture, database normalization, and RESTful communication.

---

## ✨ Key Features

### Customer Features

- User registration and authentication
- Secure login and session management
- Browse food categories and menu items
- Search and filter products
- Shopping cart management
- Order placement and checkout workflow
- Order history tracking
- User profile management

### Administrator Features

- Dashboard for system management
- Food menu management (Create, Read, Update, Delete)
- Category management
- Customer management
- Order monitoring and processing
- Sales and order reporting

---

## 🏗 System Architecture

```text
Frontend (HTML/CSS/JavaScript)
            │
            ▼
Backend Application
(Business Logic Layer)
            │
            ▼
Database
(MySQL)
```

The system follows a layered architecture that separates presentation, business logic, and data persistence concerns to improve maintainability and scalability.

---

## 🛠 Technology Stack

### Frontend

- HTML5
- CSS3
- JavaScript
- Bootstrap

### Backend

- PHP

### Database

- MySQL

### Development Tools

- Git
- GitHub
- XAMPP

---

## 📂 Project Structure

```text
food-ordering-system-2022/
│
├── admin/                 # Administrator modules
├── Superadmin/            # Superadmin modules
├── customer/              # Customer-facing pages
├── css/                   # Stylesheets
├── js/                    # JavaScript files
├── image/                 # Images and media
├── database/              # Database connection and helper scripts
├── SQL/                   # SQL dumps and scripts
├── dist/                  # Distribution / vendor files
├── Delivery/              # Delivery-related scripts
├── paypage/               # Payment pages
├── navandfooter/          # Shared header/footer includes
├── paymenthistory.php     # Example root-level PHP files
├── index.php              # Application entry point
├── README.md              # Project documentation
└── ...                    # Other pages (aboutus.php, chat.php, etc.)
```


---

## 🔄 Order Processing Workflow

1. Customer registers or logs in.
2. Customer browses available food items.
3. Items are added to the shopping cart.
4. Customer proceeds to checkout.
5. Order details are stored in the database.
6. Administrator receives and processes the order.
7. Order status is updated accordingly.

---

## 🚀 Installation

### Prerequisites

- PHP 7+
- MySQL
- XAMPP / WAMP

### Setup

1. Clone the repository

```bash
git clone https://github.com/junyuan-project/food-ordering-system-2022.git
```

2. Move the project into your web server directory.

3. Import the database file into MySQL.

4. Configure database credentials.

```php
$db_host = "localhost";
$db_user = "root";
$db_password = "";
$db_name = "food_ordering";
```

5. Start Apache and MySQL.

6. Open the application in your browser.

```bash
http://localhost/food-ordering-system-2022
```

---

## 🎯 Learning Outcomes

Through this project, I gained hands-on experience in:

- Full-stack web application development
- Relational database design
- Authentication and authorization implementation
- CRUD operations
- Session management
- MVC-inspired application structure
- Software debugging and testing
- Version control using Git

---

## 🔮 Future Improvements

- Payment gateway integration
- Real-time order tracking
- Email notifications
- Mobile-responsive enhancements
- REST API implementation
- Containerized deployment using Docker
- Cloud deployment on AWS

---

## 👨‍💻 Author

JY Wong

Software Engineer specializing in backend development, API integration, and healthcare interoperability solutions.

LinkedIn: https://www.linkedin.com/in/jun-yuan-wong-66b094233/

GitHub: https://github.com/junyuan-project

---

## 📄 License

This project is developed for educational and portfolio purposes.
