 CREATE TABLE home ( id INT, name VARCHAR(50), city VARCHAR(50) );

CREATE TABLE orders ( order_id INT, home_id INT, amount DECIMAL(10, 2) ); INSERT INTO home (id, name, city) VALUES (1, 'jana', 'Canada'), (2, 'Ram', 'Chennai'), (3, 'kumar', 'USA');
INSERT INTO orders (order_id, home_id, amount) VALUES (1, 1, 500), (2, 1, 1500), (3, 2, 200), (4, 3, 800);



SELECT name FROM home WHERE id = ALL (SELECT home_id FROM orders WHERE amount > 100);

![image](https://github.com/user-attachments/assets/a0332490-e96a-459b-b83e-83471a6bb826)



SELECT name FROM home WHERE id = ANY (SELECT home_id FROM orders WHERE amount > 1000);
SELECT name FROM home WHERE EXISTS (SELECT 1 FROM orders WHERE home.id = orders.home_id);

![image](https://github.com/user-attachments/assets/c251a01c-9350-4189-af6e-50e0d0b5e20e)
