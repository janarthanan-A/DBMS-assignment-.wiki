 CREATE TABLE Departments ( DeptID INT PRIMARY KEY, DeptName VARCHAR(50) );

CREATE TABLE Employees ( EmpID INT PRIMARY KEY, Name VARCHAR(50), DeptID INT, FOREIGN KEY (DeptID) REFERENCES Departments(DeptID) );

INSERT INTO Departments (DeptID, DeptName) VALUES (1, 'HR'), (2, 'Engineering'), (3, 'Marketing');

INSERT INTO Employees (EmpID, Name, DeptID) VALUES (1, 'jana', 1), (2, 'vicky', 2), (3, 'arun', NULL), (4, 'ram', 1);

SELECT * FROM Employees; SELECT * FROM Departments;

#inner join
 SELECT Employees.Name AS Employee, Departments.DeptName AS Department FROM Employees INNER JOIN Departments ON Employees.DeptID = Departments.DeptID;

#left join
 SELECT Employees.Name AS Employee, Departments.DeptName AS Department FROM Employees LEFT JOIN Departments ON Employees.DeptID = Departments.DeptID;

#right join
SELECT Employees.Name AS Employee, Departments.DeptName AS Department FROM Employees RIGHT JOIN Departments ON Employees.DeptID = Departments.DeptID;