CREATE TABLE em ( emp_id INT PRIMARY KEY , ename VARCHAR(30) NOT NULL, job_desc VARCHAR(20) DEFAULT 'unassigned', salary INT, pan VARCHAR(10) UNIQUE );

INSERT INTO em (emp_id,ename, job_desc, salary, pan) VALUES (1,'vicky', 'Manager', 120000, 'ABCDE1234F'), (2,'karthi', 'Developer', 150000, 'FGHIJ5678K'), (3,'jana', 'unassigned', 110000, 'KLMNO9876P');

SELECT * FROM em;