# 📦 Inventory Management System

A streamlined, enterprise-grade Spring Boot application for multi-warehouse inventory management, tracking, and analytics.

## ✨ Key Features

* **Multi-Warehouse Management:** Track stock levels across multiple warehouse locations.

* **Product & Supplier Catalogs:** Manage SKUs, barcodes, pricing, vendor ratings, and payment terms.

* **Order Lifecycle:** Full support for Purchase Orders, Sales Orders, and Inter-Warehouse Transfers with approval workflows.

* **Advanced Tracking:** Batch/lot tracking, expiry date monitoring, and automated low-stock alerts.

* **Inventory Valuation:** Supports FIFO, LIFO, and Average costing methods.

## 🛠️ Tech Stack

* **Backend:** Java 21, Spring Boot 4.0.1,  Spring Data JPA, Hibernate

* **Database:** MySQL 8.0+

* **Build Tool:** Maven

## 🚀 Getting Started

### Prerequisites

* JDK 21+

* Maven 3.6+

* MySQL 8.0+

### Installation & Setup

1. **Clone the repository:**

   ```
   git clone https://github.com/Dronanaik/Java_Backend.git
   cd Java_Backend/InventoryManagement
   
   ```

2. **Create the MySQL database:**

   ```
   CREATE DATABASE inventory_management;
   
   ```

3. **Configure database credentials:**
   Update `src/main/resources/application.properties`:

   ```
   spring.datasource.username=your_mysql_username
   spring.datasource.password=your_mysql_password
   
   ```

4. **Build and run the application:**

   ```
   mvn clean install
   mvn spring-boot:run
   
   ```

   The API will be available at `http://localhost:8080`.

## 🗄️ Core Entities & Architecture

The application follows a standard layered architecture (**Controller → Service → Repository → MySQL**) built around 7 core entities:

* **`Product` & `Warehouse`:** Core catalog items and physical storage locations.

* **`Stock`:** Links products to warehouses, tracking quantities, batches, and valuation methods.

* **`Supplier`:** Vendor profiles and credit terms.

* **`Purchase` & `Sale`:** Inbound and outbound order processing with status and payment tracking.

* **`Transfer`:** Acid-compliant stock movements between warehouses.

## 📡 API Overview

**Base URL:** `http://localhost:8080/api`

All core resources support standard RESTful CRUD operations (`GET`, `POST`, `PUT`, `DELETE`) alongside specialized filtering endpoints:

| Resource | Base Endpoint | Notable Filters / Actions | 
| ----- | ----- | ----- | 
| **Products** | `/products` | `/sku/{sku}`, `/barcode/{barcode}`, `/category/{category}`, `/search?name=` | 
| **Warehouses** | `/warehouses` | `/code/{code}`, `/active`, `/city/{city}` | 
| **Stocks** | `/stocks` | `/product/{id}`, `/warehouse/{id}`, `/low-stock`, `/expiring?beforeDate=` | 
| **Suppliers** | `/suppliers` | `/code/{code}`, `/active`, `/rating/{rating}` | 
| **Purchases** | `/purchases` | `/order/{number}`, `/supplier/{id}`, `/status/{status}`, `/date-range` | 
| **Sales** | `/sales` | `/order/{number}`, `/status/{status}`, `/payment-status/{status}`, `/customer` | 
| **Transfers** | `/transfers` | `/number/{number}`, `/from-warehouse/{id}`, `/to-warehouse/{id}`, `/status/{status}` | 

## 