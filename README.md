# Enterprise Inventory & Transaction Management System

A comprehensive Django-based inventory and transaction management system demonstrating DBMS principles including normalization, ACID transactions, and database security.

## Features

- **Normalized Database Schema**: 3NF compliant design with proper entity relationships
- **ACID Transactions**: Atomic order placement with automatic rollback on failure
- **Inventory Management**: Real-time stock tracking with reservation system
- **Order Processing**: Complete order lifecycle from placement to delivery
- **Payment Integration**: Support for multiple payment methods
- **Security**: Role-based access control with password hashing (Argon2)
- **Audit Trail**: Complete logging of all database changes
- **REST API**: Full-featured API with filtering, pagination, and search

## Tech Stack

- **Backend**: Django 4.2, Django REST Framework
- **Database**: PostgreSQL (MySQL compatible)
- **Authentication**: Session-based with Argon2 password hashing
- **Security**: Role-based permissions, audit logging

## Quick Start

### 1. Setup Virtual Environment
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Configure Environment
```bash
cp .env.example .env
# Edit .env with your database settings
```

### 4. Create Database
```sql
-- PostgreSQL
CREATE DATABASE inventory_db;
CREATE USER inventory_user WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE inventory_db TO inventory_user;
```

### 5. Run Migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

### 6. Load Sample Data
```bash
python manage.py load_sample_data
```

### 7. Create Superuser
```bash
python manage.py createsuperuser
```

### 8. Run Development Server
```bash
python manage.py runserver
```

## API Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /api/v1/customers/` | List all customers |
| `POST /api/v1/orders/` | Create new order (with transaction) |
| `POST /api/v1/orders/{id}/confirm_payment/` | Confirm payment |
| `POST /api/v1/orders/{id}/cancel/` | Cancel order |
| `GET /api/v1/inventory/low_stock/` | Low stock alerts |
| `GET /api/v1/orders/monthly_sales/` | Sales reports |
| `GET /api/v1/dashboard/` | Dashboard statistics |

## Transaction Demo

The system implements ACID-compliant order processing:

```python
# Place order with automatic inventory reservation
order = TransactionService.place_order(
    customer=customer,
    items=[{'product_id': 1, 'quantity': 2}],
    shipping_address='123 Main St',
    payment_method='credit_card'
)

# Confirm payment - deducts reserved inventory
TransactionService.confirm_payment(order, transaction_ref='TXN-123')
```

## Database Schema

```
users ─────┬───── customers ──────── orders ────── order_items
           │                          │                │
           │                          └────── payments │
           │                                        │
           ├───── stock_movements ← products ────────┘
           │
           └───── audit_logs
```

## Documentation

- [ER Diagram](docs/er_diagram.md)
- [Normalization Document](docs/normalization.md)
- [Backup & Recovery Plan](docs/backup_recovery.md)
- [SQL Scripts](sql/schema.sql)

## Security Features

- Argon2 password hashing
- Role-based access control (admin, manager, staff, customer)
- Audit logging for all data changes
- Transaction rollback on errors

## License

MIT License
