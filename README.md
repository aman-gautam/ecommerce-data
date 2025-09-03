# E-commerce Dataset

A comprehensive synthetic e-commerce dataset with 10 million orders, 2.5 million customers, and realistic data quality issues for testing and development purposes.

## 📊 Dataset Overview

### Dataset Statistics
- **Orders**: 10,000,000 records
- **Deliveries**: 10,000,000 records (1:1 mapping with orders)
- **Customers**: 2,500,000 records
- **Products**: 20 records
- **Date Range**: January 2020 - September 2025
- **File Format**: Parquet (compressed)

## 🗂️ Dataset Structure

### Files Included

#### Dataset
- `products.parquet` - Product catalog information
- `customers.parquet` - Customer demographics and profiles
- `orders.parquet` - Transaction records
- `deliveries.parquet` - Delivery tracking information


## 📋 Schema Documentation

### Products Table (`products.parquet`)

| Column | Data Type | Description | Example |
|--------|-----------|-------------|---------|
| `product_id` | string | Unique product identifier | PROD001 |
| `product_name` | string | Product name/description | "Wireless Headphones" |
| `category` | string | Product category | Electronics, Sports, Appliances, etc. |
| `brand` | string | Brand/manufacturer name | AudioTech, FitGear, etc. |
| `cost_price` | float | Wholesale/cost price in USD | 15.00 |
| `selling_price` | float | Retail selling price in USD | 25.99 |
| `stock_quantity` | integer | Current inventory level | 150 |
| `supplier_id` | string | Supplier identifier | SUP001 |
| `launch_date` | string (YYYY-MM-DD) | Product launch date | 2020-01-01 |
| `product_rating` | float | Average customer rating (1-5) | 4.2 |
| `is_active` | boolean | Whether product is currently active | TRUE/FALSE |

### Customers Table (`customers.parquet`)

| Column | Data Type | Description | Example |
|--------|-----------|-------------|---------|
| `customer_id` | string | Unique customer identifier | CUST000001 |
| `first_name` | string | Customer's first name | John |
| `last_name` | string | Customer's last name | Smith |
| `email` | string | Email address | john.smith@email.com |
| `phone` | string | Phone number | 555-0101 |
| `registration_date` | string (YYYY-MM-DD) | Account registration date | 2023-06-15 |
| `city` | string | Customer's city | New York |
| `state` | string | Customer's state (US) | NY |
| `country` | string | Customer's country | USA |
| `customer_segment` | string | Customer tier | Premium, Standard, Bronze |
| `lifetime_value` | float | Total customer value in USD | 1250.75 |

### Orders Table (`orders.parquet`)

| Column | Data Type | Description | Example |
|--------|-----------|-------------|---------|
| `order_id` | string | Unique order identifier | ORD000001 |
| `customer_id` | string | Customer identifier (FK) | CUST000001 |
| `product_id` | string | Product identifier (FK) | PROD001 |
| `order_date` | string (YYYY-MM-DD) | Date order was placed | 2024-01-15 |
| `delivery_date` | string (YYYY-MM-DD) | Expected/actual delivery date | 2024-01-18 |
| `quantity` | integer | Number of items ordered | 2 |
| `unit_price` | float | Price per unit in USD | 25.99 |
| `total_amount` | float | Total order value in USD | 51.98 |
| `order_status` | string | Current order status | Delivered, Shipped, Processing, etc. |
| `delivery_region` | string | Delivery region | North, South, East, West, Central |
| `payment_method` | string | Payment method used | Credit Card, PayPal, etc. |

### Deliveries Table (`deliveries.parquet`)

| Column | Data Type | Description | Example |
|--------|-----------|-------------|---------|
| `delivery_id` | string | Unique delivery identifier | DEL000001 |
| `order_id` | string | Order identifier (FK) | ORD000001 |
| `scheduled_delivery` | string (YYYY-MM-DD) | Scheduled delivery date | 2024-01-18 |
| `actual_delivery` | string (YYYY-MM-DD) | Actual delivery date | 2024-01-18 |
| `delivery_status` | string | Delivery performance | On Time, Late, Early |
| `delivery_partner` | string | Delivery company | FastShip, QuickEx, etc. |
| `delivery_cost` | float | Delivery fee in USD | 5.99 |
| `customer_rating` | integer | Delivery rating (1-5) | 5 |
| `delivery_region` | string | Delivery region | North, South, East, West, Central |

## 🔗 Relationships

```
customers (1) ----< orders (1) ---- deliveries (1)
                      |
                   products (1)
```

- **customers.customer_id** → **orders.customer_id** (One-to-Many)
- **products.product_id** → **orders.product_id** (One-to-Many)  
- **orders.order_id** → **deliveries.order_id** (One-to-One)
