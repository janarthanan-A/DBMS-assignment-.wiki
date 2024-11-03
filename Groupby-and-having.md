CREATE TABLE SalesData ( sale_id INT PRIMARY KEY, product_name VARCHAR(100), sale_amount DECIMAL(10, 2), sale_date DATE ); INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) VALUES (1, 'Laptop', 1500.00, '2024-10-10'), (2, 'Laptop', 1400.00, '2024-10-12'), (3, 'Phone', 800.00, '2024-10-13'), (4, 'Phone', 750.00, '2024-10-15'), (5, 'Tablet', 300.00, '2024-10-15'); SELECT * FROM SalesData;


CREATE TABLE SalesData ( sale_id INT PRIMARY KEY, product_name VARCHAR(100), sale_amount DECIMAL(10, 2), sale_date DATE ); INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) VALUES (1, 'Laptop', 1500.00, '2024-10-10'), (2, 'Laptop', 1400.00, '2024-10-12'), (3, 'Phone', 800.00, '2024-10-13'), (4, 'Phone', 750.00, '2024-10-15'), (5, 'Tablet', 300.00, '2024-10-15'); SELECT product_name, COUNT(*) AS total_sales FROM SalesData GROUP BY product_name;



CREATE TABLE SalesData ( sale_id INT PRIMARY KEY, product_name VARCHAR(100), sale_amount DECIMAL(10, 2), sale_date DATE ); INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) VALUES (1, 'Laptop', 1500.00, '2024-10-10'), (2, 'Laptop', 1400.00, '2024-10-12'), (3, 'Phone', 800.00, '2024-10-13'), (4, 'Phone', 750.00, '2024-10-15'), (5, 'Tablet', 300.00, '2024-10-15'); SELECT product_name, SUM(sale_amount) AS total_amount FROM SalesData GROUP BY product_name HAVING SUM(sale_amount) > 1000;