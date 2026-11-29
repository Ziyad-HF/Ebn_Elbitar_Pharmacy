# Ebn-Elbitar Pharmacy Website

A Django web application for an online pharmacy, made of a customer-facing shop and an administrative management dashboard.

## Overview

The project provides two applications that share one database. The shop lets customers browse and search pharmaceutical products and manage a shopping cart. The management system lets administrators maintain the product inventory, customers and orders. The data model is documented in an entity-relationship diagram (`ER Model.html`).

## Key features

### Shop application

1. **Product catalog**: products with descriptions, images and prices, browsable by category (prescription medications, non-prescription medications, beauty & cosmetics, medical supplies, baby and childcare products).
2. **Search**: keyword search over product names.
3. **User registration and authentication**: customers create accounts and log in; passwords are stored hashed.
4. **Shopping cart**: customers add products to a cart and review its contents.

Planned, not yet implemented: order placement and tracking, payment gateway integration, promotions and discounts, and customer support channels.

### Management system

1. **Product inventory management**: add, edit and view products, including stock quantity, supplier, manufacture and expiry dates.
2. **Order management**: a central view of customer orders and their status (pending, processing, shipped, delivered).
3. **Customer management**: view and manage customer accounts and contact details.
4. **Supplier information**: each product records its supplier and supply date.

Planned, not yet implemented: analytics and reporting, staff management with roles and permissions, system settings, and automated data backup.

## Tech stack

- Python and Django (the migrations were generated with Django 4.2.2)
- SQLite (default database in `settings.py`)
- Pillow (product image uploads)
- django-bootstrap-v5 and Bootstrap (front end), HTML, CSS and JavaScript

## Repository structure

```
manage.py              Django entry point
zoma_project/          Project settings, root URLs, static assets (css, js, images, Bootstrap)
store/                 Customer-facing shop views and URLs
managment/             Data models (Product, User, Cart, Customers, Order) and migrations
dashboard/             Administrator dashboard views and URLs
login/                 Login/registration views
templates/             HTML templates for the shop, dashboard and login pages
media/                 Uploaded product images
ER Model.html          Entity-relationship diagram
requirements.txt       Python dependencies
```

## Installation

1. Clone this repository.
2. Create and activate a virtual environment, for example:
   ```
   python -m venv pharmacy
   pharmacy\Scripts\activate        # Windows
   source pharmacy/bin/activate     # Linux / macOS
   ```
3. Install the dependencies:
   ```
   pip install -r requirements.txt
   ```
   This is equivalent to `pip install django pillow django-bootstrap-v5`.
4. (Optional) Set environment variables. Without them the app runs with local development defaults:
   ```
   DJANGO_SECRET_KEY=<any long random string>
   DJANGO_DEBUG=True            # set to False outside local development
   ```
5. Apply the database migrations and collect static files:
   ```
   python manage.py makemigrations
   python manage.py migrate
   python manage.py collectstatic
   ```
6. Create an account for the management system and Django admin:
   ```
   python manage.py createsuperuser
   ```

## Usage

Start the development server:

```
python manage.py runserver
```

Open the printed address in a browser. URL routes (from `zoma_project/urls.py`):

| Path | Purpose |
| --- | --- |
| `/` | Shop home page |
| `/admin/` | Management system (dashboard login) |
| `/login/` | Customer login and registration |
| `/dj-admin/` | Standard Django admin site |

## Data

The SQLite database (`db.sqlite3`) is created locally by `python manage.py migrate` and is not committed. The repository includes uploaded product images under `media/`, and static images under `zoma_project/static/image/`. No external dataset is used.

## Team / credits

- Zoz-HF (author of the commit history).

## Contact

LinkedIn: https://www.linkedin.com/in/ziyad-el-fayoumy
