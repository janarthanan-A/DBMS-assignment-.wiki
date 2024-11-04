 CREATE TABLE home ( id INT, column1 VARCHAR(50), column2 VARCHAR(50), status VARCHAR(10) );
INSERT INTO home (id, column1, column2, status) VALUES (1, 'jana', 'New York', 'active'), (2, 'karthi', 'Los Angeles', 'inactive'), (3, 'Vishnu', 'Chicago', 'active');
SELECT * FROM home;

![image](https://github.com/user-attachments/assets/888fe4fa-4b0a-496d-b164-306cb9e60403)



CREATE VIEW active_home_view AS SELECT id, column1, column2 FROM home WHERE status = 'active'; SELECT * FROM active_home_view;

![image](https://github.com/user-attachments/assets/912b8fb3-5a5f-4208-a89d-f86666ecb222)
