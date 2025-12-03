# 9Bar Coffee POS System ☕

A complete Point of Sale (POS) system built with PHP and MySQL for coffee shop management.

## 🌟 Features

### 💰 Point of Sale
- Fast and intuitive POS interface
- Product search and filtering by category
- Shopping cart management
- Multiple payment methods (Cash, GCash)
- Add-ons system (extra shots, syrups, etc.)
- Automatic stock deduction
- Receipt printing support

### 📦 Product Management
- Product catalog with images
- Category organization
- Dynamic ingredient assignment
- Dynamic packaging supply assignment
- Stock level tracking per product
- Cost and pricing management

### 📊 Inventory Management
- **Ingredients tracking** - Raw materials management
- **Packaging supplies** - Cups, straws, lids, etc.
- **Product connections** - Link products to ingredients and packaging with custom quantities
- Automatic stock deduction on sales
- Low stock alerts
- Stock adjustment system
- Reorder level management

### 📈 Sales & Reports
- Daily sales summary
- Transaction history
- Sales by payment method (Cash vs GCash)
- Product performance tracking
- Revenue reports

### 👥 User Management
- Role-based access control (Admin & Staff)
- Secure authentication
- Password recovery system
- User activity tracking

### 📋 Additional Features
- Recipe/BOM reference system (cost calculation)
- Add-ons management
- Category management
- System settings

## 🛠️ Technology Stack

- **Backend:** PHP 7.4+
- **Database:** MySQL 8.0 / MariaDB 10.3+
- **Frontend:** HTML5, CSS3, JavaScript (ES6)
- **Libraries:** 
  - PHPMailer (Email functionality)
  - Chart.js (Reports visualization)
  - Font Awesome (Icons)

## 📋 Requirements

- PHP 7.4 or higher
- MySQL 5.7+ / MariaDB 10.3+
- Apache/Nginx web server
- PHP Extensions:
  - mysqli
  - pdo_mysql
  - mbstring
  - json
  - session
  - gd (for image processing)

## 🚀 Installation

### 1. Clone the Repository
```bash
git clone https://github.com/kimyamamoto4/9Bars-Coffee-pos-system.git
cd 9Bars-Coffee-pos-system
```

### 2. Database Setup
- Import the database using `9bar_pos_complete.sql` (if provided)
- Or create database manually:
```sql
CREATE DATABASE 9bar_pos;
```
- Import SQL schema from `database/` folder

### 3. Configure Database Connection
Edit `includes/database.php`:
```php
private $host = "localhost";
private $dbname = "9bar_pos";
private $username = "root";
private $password = "your_password";
```

### 4. Set Permissions
```bash
chmod -R 755 assets/img/products
```

### 5. Access the System
- Open browser: `http://localhost/9Bars-Coffee-pos-system`
- Default login credentials (update after first login):
  - Username: admin
  - Password: (check with administrator)

## 📁 Project Structure

```
9bar-coffee_pos-system/
├── admin/                  # Admin dashboard & management
│   ├── api/               # Admin API endpoints
│   ├── components/        # Reusable components
│   └── pages/             # Admin pages
├── staff/                 # Staff dashboard & POS
│   ├── api/              # Staff API endpoints
│   ├── components/       # Reusable components
│   └── pages/            # Staff pages (POS, inventory, etc.)
├── includes/             # Core PHP classes
│   ├── auth.php         # Authentication
│   ├── database.php     # Database connection
│   ├── functions.php    # Utility functions
│   ├── ProductManager.php
│   ├── SalesManager.php
│   └── ThermalPrinter.php
├── assets/              # Static assets
│   ├── css/
│   ├── img/
│   └── js/
├── database/            # SQL scripts & migrations
├── index.php           # Main entry point
├── login.php           # Login page
└── .gitignore         # Git ignore rules
```

## 🔒 Security Features

- Password hashing (bcrypt)
- SQL injection prevention (prepared statements)
- XSS protection (input sanitization)
- Session management
- CSRF protection
- Role-based access control

## 🎯 Key Functionality

### Stock Deduction System
When a product is sold, the system automatically:
1. Deducts ingredients based on `product_ingredients` table
2. Deducts packaging supplies based on `product_packaging` table
3. Validates stock availability before processing
4. Rolls back transaction if insufficient stock

### Product Connections
- Link products to multiple ingredients with custom quantities
- Link products to multiple packaging items with custom quantities
- Flexible system for any product configuration

## 📖 Usage

### For Staff (POS):
1. Login with staff credentials
2. Go to POS page
3. Select products and add to cart
4. Add any add-ons
5. Process payment (Cash/GCash)
6. Print receipt

### For Admin:
1. Login with admin credentials
2. Manage products, categories, inventory
3. Assign ingredients and packaging to products
4. View sales reports
5. Manage users and system settings

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👨‍💻 Authors

- **Development Team** - Initial work
- **Contributors** - See commit history

## 🐛 Bug Reports

If you discover any bugs, please create an issue on GitHub with:
- Description of the bug
- Steps to reproduce
- Expected behavior
- Screenshots (if applicable)

## 📧 Support

For support and questions:
- Create an issue on GitHub
- Contact the development team

## 🎉 Acknowledgments

- Thanks to all contributors
- Coffee shop owners for feature suggestions
- Open source community

---

**Made with ☕ for coffee lovers**

*Last Updated: December 3, 2025*
