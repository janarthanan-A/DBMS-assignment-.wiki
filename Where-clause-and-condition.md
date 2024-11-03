CREATE TABLE employes ( id INT PRIMARY KEY, name VARCHAR(50), jobdesp VARCHAR(100), salary DECIMAL(10, 2) );
INSERT INTO employes (id, name, jobdesp, salary) VALUES (1,'jana', 'Software Engineer', 70000.00), (2, 'karthi', 'Data Analyst', 65000.00), (3, 'vicky', 'HR Manager', 60000.00), (4, 'Dharshan', 'Marketing Specialist', 55000.00), (5, 'Jaga', 'Product Manager', 80000.00); select * from employes;


SELECT * FROM employes WHERE salary > 60000;


SELECT * FROM employes WHERE jobdesp = 'Software Engineer' AND salary > 65000;


SELECT * FROM employees WHERE jobdesp = 'Data Analyst' OR jobdesp = 'HR Manager';


SELECT * FROM employees WHERE name IN ('jama', 'karthi', 'Dharshan');


SELECT * FROM employees WHERE jobdesp NOT IN ('Product Manager', 'HR Manager');


SELECT * FROM employees WHERE name LIKE 'D%';


UPDATE employes SET salary = 75000.00 WHERE name = 'Dev';