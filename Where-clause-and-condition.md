CREATE TABLE employes ( id INT PRIMARY KEY, name VARCHAR(50), jobdesp VARCHAR(100), salary DECIMAL(10, 2) );
INSERT INTO employes (id, name, jobdesp, salary) VALUES (1,'jana', 'Software Engineer', 70000.00), (2, 'karthi', 'Data Analyst', 65000.00), (3, 'vicky', 'HR Manager', 60000.00), (4, 'Dharshan', 'Marketing Specialist', 55000.00), (5, 'Jaga', 'Product Manager', 80000.00); select * from employes;

![image](https://github.com/user-attachments/assets/a522f678-1ee9-42fc-bbd2-0cf69c911626)


SELECT * FROM employes WHERE salary > 60000;

![image](https://github.com/user-attachments/assets/62dff076-e0a4-40c9-8f39-1a20474201d9)


SELECT * FROM employes WHERE jobdesp = 'Software Engineer' AND salary > 65000;


![image](https://github.com/user-attachments/assets/215d73e5-17ae-46f1-9ba6-b24767f07efc)

SELECT * FROM employees WHERE jobdesp = 'Data Analyst' OR jobdesp = 'HR Manager';

![image](https://github.com/user-attachments/assets/cd6fee97-a469-4cb6-9e2e-44a2f72e047d)


SELECT * FROM employees WHERE name IN ('jama', 'karthi', 'Dharshan');

![image](https://github.com/user-attachments/assets/7815ca0f-980d-473c-b995-99663c8f1708)

SELECT * FROM employees WHERE jobdesp NOT IN ('Product Manager', 'HR Manager');
![image](https://github.com/user-attachments/assets/4a91b444-22ee-4116-a2c6-365453c41e4c)


SELECT * FROM employees WHERE name LIKE 'D%';

![image](https://github.com/user-attachments/assets/512e3380-10aa-4deb-98bb-70d025bf7465)

UPDATE employes SET salary = 75000.00 WHERE name = 'Dev';