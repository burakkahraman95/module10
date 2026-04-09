# ShopFake E-Commerce Application

A Flask-based e-commerce web application built as part of a cloud computing course project.

## Features

- Product listing with category filter
- Real-time product search
- Shopping cart (add, remove, clear)
- Order placement and history
- Admin order management panel

## Setup Instructions

### Requirements

- Python 3.x
- pip

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
python app.py
```

The app runs on `http://localhost:3000` (or port 5000 depending on your environment).

## Project Structure

```
ecommerce_app/
├── app.py              # Main Flask application
├── database.py         # Database layer (order management)
├── requirements.txt    # Python dependencies
├── Dockerfile          # Docker configuration
└── templates/
    ├── index.html          # Product listing page
    ├── cart.html           # Shopping cart page
    ├── orders.html         # My orders page
    ├── admin_orders.html   # Admin orders panel
    └── order_confirmation.html
```

## Usage

| URL | Description |
|-----|-------------|
| `/` | Home — product listing |
| `/cart` | Shopping cart |
| `/orders` | My order history |
| `/admin/orders` | Admin panel |

## Technologies Used

- Python / Flask
- HTML / CSS / JavaScript
- PostgreSQL (psycopg2)
- Docker
