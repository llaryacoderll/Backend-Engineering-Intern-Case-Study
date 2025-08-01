# Backend-Engineering-Intern-Case-Study

Inventory Management System for B2B SaaS
--------------------------------------------------------------------------------------
##Part 1 :
__________
__________


1.Identify Issues : List all problems you see with this code 
-->  No vaildation or error handling
--> Doesnot handle decimal prices properly if prices is float stored as string
--> No rollback on partial failure
--> No response code for 201 for created or 400 for bad request.
___________________________________________________________________________________
2. Explain Impact :for each issues, explain what could go wrong in production
--> price precision errors if not cast to decimal.
--> app may crash  or return errors for malformed requests.
--> No rollback means partially saved data.
___________________________________________________________________________________
3. provide fixes : write the correctes version with explanations.
--> 
from flask import request, jsonify
from sqlalchemy.exc import IntegrityError
from decimal import Decimal
from app import app, db
from models import Product, Inventory

@app.route('/api/products', methods=['POST'])
def create_product():
    data = request.get_json()

    # Required fields
    required_fields = ['name', 'sku', 'price']
    missing_fields = [field for field in required_fields if field not in data]
    if missing_fields:
        return jsonify({"error": f"Missing fields: {', '.join(missing_fields)}"}), 400

    # Check if SKU already exists
    existing_product = Product.query.filter_by(sku=data['sku']).first()
    if existing_product:
        return jsonify({"error": "SKU already exists"}), 409

    try:
        # Safely convert price
        price = Decimal(str(data['price']))

        # Create product
        product = Product(
            name=data['name'],
            sku=data['sku'],
            price=price,
            description=data.get('description'),  # optional
            category=data.get('category')         # optional
        )
        db.session.add(product)
        db.session.flush()  # Get product.id before committing

        # If initial inventory is provided
        if 'warehouse_id' in data and 'initial_quantity' in data:
            inventory = Inventory(
                product_id=product.id,
                warehouse_id=data['warehouse_id'],
                quantity=data['initial_quantity']
            )
            db.session.add(inventory)

        db.session.commit()
        return jsonify({
            "message": "Product created",
            "product_id": product.id
        }), 201

    except IntegrityError:
        db.session.rollback()
        return jsonify({"error": "Database integrity error"}), 500

    except Exception as e:
        db.session.rollback()
        return jsonify({"error": str(e)}), 500

--------------------------------------------------------------------------------------
##Part 2 :
____________
____________


1. Design Schema: Create tables with columns, data types, and relationships
--> 
-- Companies
CREATE TABLE Company (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL UNIQUE
);

-- Warehouses
CREATE TABLE Warehouse (
    id SERIAL PRIMARY KEY,
    company_id INTEGER NOT NULL REFERENCES Company(id),
    name VARCHAR(255) NOT NULL,
    location VARCHAR(255),
    UNIQUE (company_id, name) -- warehouse names unique per company
);

-- Products
CREATE TABLE Product (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    sku VARCHAR(100) NOT NULL UNIQUE,
    description TEXT,
    price DECIMAL(10, 2),
    is_bundle BOOLEAN DEFAULT FALSE
);

-- Bundle Items (if product is a bundle, what it includes)
CREATE TABLE ProductBundle (
    bundle_id INTEGER NOT NULL REFERENCES Product(id),
    item_id INTEGER NOT NULL REFERENCES Product(id),
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    PRIMARY KEY (bundle_id, item_id),
    CHECK (bundle_id <> item_id) -- avoid recursive bundles
);

-- Suppliers
CREATE TABLE Supplier (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL UNIQUE,
    contact_email VARCHAR(255),
    contact_phone VARCHAR(20)
);

-- Products supplied by Suppliers
CREATE TABLE SupplierProduct (
    supplier_id INTEGER REFERENCES Supplier(id),
    product_id INTEGER REFERENCES Product(id),
    PRIMARY KEY (supplier_id, product_id)
);

-- Inventory per warehouse
CREATE TABLE Inventory (
    id SERIAL PRIMARY KEY,
    product_id INTEGER NOT NULL REFERENCES Product(id),
    warehouse_id INTEGER NOT NULL REFERENCES Warehouse(id),
    quantity INTEGER NOT NULL DEFAULT 0,
    UNIQUE (product_id, warehouse_id)
);

-- Track inventory changes (log)
CREATE TABLE InventoryLog (
    id SERIAL PRIMARY KEY,
    product_id INTEGER NOT NULL REFERENCES Product(id),
    warehouse_id INTEGER NOT NULL REFERENCES Warehouse(id),
    change_amount INTEGER NOT NULL, -- +ve for add, -ve for remove
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    reason VARCHAR(255),
    performed_by VARCHAR(100)
);
____________________________________________________________________________________
2. Identify Gaps: List questions you'd ask the product team about missing
requirements.
--> how do you want to definne bundle pricing..?
--> do suppliers proivde to companies or directly to warehouses..?
--> Do products have categories or tags..?
____________________________________________________________________________________
3. Explain Decisions: Justify your design choices (indexes, constraints, etc.)
--> Constaints & Integrity
    ==> Foreign keys & on DELETE behaviors ensure data consistency
    ==> UNIQUE (PRODUCT_ID, WAREHOUSE_ID) in inventory prevents duplicates tracking.
--> Indexes
    ==> Implicit on all PRIMARY KEY and UNIQUE fields
    ==> consider indexing InventoryLog(product_id,warehouse_id) for fast access to audit trails.
-------------------------------------------------------------------------------------------------
##Part 3 :
____________
____________


1. Write Implementation: Use any language/framework.
-->
from flask import Flask, jsonify
from sqlalchemy import func, and_
from datetime import datetime, timedelta

from app import app, db
from models import Company, Product, Inventory, Warehouse, Supplier, SupplierProduct, Sales, ProductTypeThreshold

@app.route('/api/companies/<int:company_id>/alerts/low-stock', methods=['GET'])
def get_low_stock_alerts(company_id):
    try:
        # Step 1: Get all warehouses for this company
        warehouses = Warehouse.query.filter_by(company_id=company_id).all()
        warehouse_ids = [w.id for w in warehouses]

        if not warehouse_ids:
            return jsonify({"alerts": [], "total_alerts": 0}), 200

        # Step 2: Get product IDs with recent sales (last 30 days)
        recent_date = datetime.utcnow() - timedelta(days=30)
        active_product_ids = db.session.query(Sales.product_id)\
            .filter(Sales.date >= recent_date)\
            .distinct().all()
        active_product_ids = [pid[0] for pid in active_product_ids]

        if not active_product_ids:
            return jsonify({"alerts": [], "total_alerts": 0}), 200

        # Step 3: Join Inventory, Product, Warehouse, and Supplier info
        results = db.session.query(
            Inventory.product_id,
            Product.name.label("product_name"),
            Product.sku,
            Inventory.warehouse_id,
            Warehouse.name.label("warehouse_name"),
            Inventory.quantity.label("current_stock"),
            ProductTypeThreshold.threshold,
            Supplier.id.label("supplier_id"),
            Supplier.name.label("supplier_name"),
            Supplier.contact_email
        ).join(Product, Inventory.product_id == Product.id)\
         .join(Warehouse, Inventory.warehouse_id == Warehouse.id)\
         .outerjoin(SupplierProduct, SupplierProduct.product_id == Product.id)\
         .outerjoin(Supplier, Supplier.id == SupplierProduct.supplier_id)\
         .join(ProductTypeThreshold, ProductTypeThreshold.product_type == Product.category)\
         .filter(
            Inventory.warehouse_id.in_(warehouse_ids),
            Inventory.product_id.in_(active_product_ids),
            Inventory.quantity < ProductTypeThreshold.threshold
         ).all()

        # Step 4: Prepare the response with estimated days until stockout (dummy logic for now)
        alerts = []
        for row in results:
            # Sample logic: assume avg daily sales = 1 (could be calculated from Sales data)
            days_until_stockout = row.current_stock // 1 if row.current_stock else 0

            alerts.append({
                "product_id": row.product_id,
                "product_name": row.product_name,
                "sku": row.sku,
                "warehouse_id": row.warehouse_id,
                "warehouse_name": row.warehouse_name,
                "current_stock": row.current_stock,
                "threshold": row.threshold,
                "days_until_stockout": days_until_stockout,
                "supplier": {
                    "id": row.supplier_id,
                    "name": row.supplier_name,
                    "contact_email": row.contact_email
                } if row.supplier_id else None
            })

        return jsonify({
            "alerts": alerts,
            "total_alerts": len(alerts)
        }), 200

    except Exception as e:
        return jsonify({"error": str(e)}), 500
_______________________________________________________________________________________
2. Handle Edge Cases: Consider what could go wrong
--> No warehouses for company
--> No recent product sales
--> No low stock product.
_______________________________________________________________________________________
3. Explain Approach: Add comments explaining your logic
--> product.category - used to match product type with threshold
--> sales table - containes fields product_id , warehouses_id, date, quanitity.
------------------------------------------------------------------------------------
