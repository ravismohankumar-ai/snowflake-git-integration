-------------------------------------------------------------------------------
-- STEP 1: PRIMARY KEY (metadata only)
-------------------------------------------------------------------------------
CREATE OR REPLACE TABLE customers_pk (
    customer_id INT,
    email STRING,
    signup_date DATE,
    CONSTRAINT pk_customers PRIMARY KEY (customer_id)
);

-- Insert duplicate primary key values (allowed in Snowflake!)
INSERT INTO customers_pk VALUES (1, 'alice@mail.com', '2025-01-01');
INSERT INTO customers_pk VALUES (1, 'dup@mail.com',   '2025-02-01');

-- Display data (shows duplicates)
SELECT * FROM customers_pk;


-------------------------------------------------------------------------------
-- STEP 2: UNIQUE (metadata only)
-------------------------------------------------------------------------------
CREATE OR REPLACE TABLE customers_unique (
    customer_id INT,
    email STRING,
    signup_date DATE,
    CONSTRAINT uq_customers_email UNIQUE (email)
);

-- Insert duplicate email (allowed!)
INSERT INTO customers_unique VALUES (1, 'alice@mail.com', '2025-01-01');
INSERT INTO customers_unique VALUES (2, 'alice@mail.com', '2025-02-01');

-- Display data (shows duplicates)
SELECT * FROM customers_unique;


-------------------------------------------------------------------------------
-- STEP 3: FOREIGN KEY (metadata only)
-------------------------------------------------------------------------------
-- Parent table
CREATE OR REPLACE TABLE customers_fk (
    customer_id INT,
    email STRING,
    signup_date DATE,
    CONSTRAINT pk_customers_fk PRIMARY KEY (customer_id)
);

INSERT INTO customers_fk VALUES (1, 'alice@mail.com', '2025-01-01');

-- Child table with FOREIGN KEY
CREATE OR REPLACE TABLE orders_fk (
    order_id INT,
    customer_id INT,
    amount NUMBER,
    CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers_fk(customer_id)
);

-- Insert order with non-existent customer_id (allowed!)
INSERT INTO orders_fk VALUES (100, 999, 250);  -- 999 does not exist in customers_fk

-- Display data (shows invalid FK row)
SELECT * FROM orders_fk;


-------------------------------------------------------------------------------
-- STEP 4: NOT NULL (the only enforced constraint)
-------------------------------------------------------------------------------
CREATE OR REPLACE TABLE products_nn (
    product_id INT NOT NULL,
    name STRING NOT NULL,
    price NUMBER
);

-- Insert NULL values 
INSERT INTO products_nn VALUES (NULL, 'Widget', 20);   
-- INSERT INTO products_nn VALUES (1, NULL, 20);         

-- Insert valid rows (works)
INSERT INTO products_nn VALUES (1, 'Gadget', 20);
INSERT INTO products_nn VALUES (2, 'Widget', 35);

-- Display data (only valid rows)
SELECT * FROM products_nn;



-------------------------------------


-------------------------------------------------------------------------------
-- STEP 5: PRIMARY KEY with ENABLE VALIDATE
-------------------------------------------------------------------------------
CREATE OR REPLACE TABLE customers_pk2 (
    customer_id INT,
    email STRING,
    signup_date DATE
);

-- Add constraint explicitly with flags
ALTER TABLE customers_pk2
ADD CONSTRAINT pk_customers
PRIMARY KEY (customer_id)
ENABLE VALIDATE;

-- Insert duplicate PK (still allowed)
INSERT INTO customers_pk2 VALUES (1, 'alice@mail.com', '2025-01-01');
INSERT INTO customers_pk2 VALUES (1, 'dup@mail.com',   '2025-02-01');

-- Show data
SELECT * FROM customers_pk2;

-------------------------------------------------------------------------------
-- STEP 5: PRIMARY KEY with RELY
-------------------------------------------------------------------------------
-- Create schema
CREATE OR REPLACE SCHEMA demo_constraints;

-- Dimension table with PRIMARY KEY RELY
CREATE OR REPLACE TABLE demo_constraints.dim_products (
    product_id INT PRIMARY KEY NORELY,
    product_name STRING,
    category STRING
);

-- Fact table
CREATE OR REPLACE TABLE demo_constraints.fact_sales (
    sale_id INT,
    product_id INT,
    quantity INT,
    sale_amount NUMBER(10,2)
);

-- Insert sample data
INSERT INTO demo_constraints.dim_products VALUES
(1, 'Laptop', 'Electronics'),
(2, 'Phone', 'Electronics'),
(3, 'Desk', 'Furniture');

INSERT INTO demo_constraints.fact_sales VALUES
(101, 1, 2, 2000.00),
(102, 2, 1,  500.00),
(103, 3, 4, 1200.00);

-- Query with unnecessary join
SELECT f.*
FROM demo_constraints.fact_sales f
LEFT OUTER JOIN demo_constraints.dim_products p
    ON f.product_id = p.product_id;


SELECT *
FROM INFORMATION_SCHEMA.TABLE_CONSTRAINTS;



