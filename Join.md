 CREATE TABLE Departments ( DeptID INT PRIMARY KEY, DeptName VARCHAR(50) );

CREATE TABLE Employees ( EmpID INT PRIMARY KEY, Name VARCHAR(50), DeptID INT, FOREIGN KEY (DeptID) REFERENCES Departments(DeptID) );

INSERT INTO Departments (DeptID, DeptName) VALUES (1, 'HR'), (2, 'Engineering'), (3, 'Marketing');

INSERT INTO Employees (EmpID, Name, DeptID) VALUES (1, 'jana', 1), (2, 'vicky', 2), (3, 'arun', NULL), (4, 'ram', 1);

SELECT * FROM Employees; SELECT * FROM Departments;

![image](https://github.com/user-attachments/assets/cc67bd59-a4ca-415f-8650-5483e369b84c)
![image](https://github.com/user-attachments/assets/7f544b92-2326-4190-bd36-a967a999e068)

#inner join
 SELECT Employees.Name AS Employee, Departments.DeptName AS Department FROM Employees INNER JOIN Departments ON Employees.DeptID = Departments.DeptID;

![image](https://github.com/user-attachments/assets/5ad06d13-e18b-4e80-8545-db632ac01ea9)

#left join
 SELECT Employees.Name AS Employee, Departments.DeptName AS Department FROM Employees LEFT JOIN Departments ON Employees.DeptID = Departments.DeptID;

![image](https://github.com/user-attachments/assets/1e164600-ac7a-4bbf-aaf0-a464681a3cb7)

#right join
SELECT Employees.Name AS Employee, Departments.DeptName AS Department FROM Employees RIGHT JOIN Departments ON Employees.DeptID = Departments.DeptID;

![image](https://github.com/user-attachments/assets/b384e590-5464-496e-8e1d-775c6ff674da)
