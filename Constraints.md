CREATE TABLE em ( emp_id INT PRIMARY KEY , ename VARCHAR(30) NOT NULL, job_desc VARCHAR(20) DEFAULT 'unassigned', salary INT, pan VARCHAR(10) UNIQUE );

INSERT INTO em (emp_id,ename, job_desc, salary, pan) VALUES (1,'hari', 'Manager', 120000, 'ABCDE1234F'), (2,'vijay', 'Developer', 150000, 'FGHIJ5678K'), (3,'jana', 'unassigned', 110000, 'KLMNO9876P');

SELECT * FROM em;

![image](https://github.com/user-attachments/assets/dc362eaf-3090-4df1-93b6-f1ad940ea56b)
