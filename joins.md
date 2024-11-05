CREATE TABLE Departments ( DeptID INT PRIMARY KEY, DeptName VARCHAR(50) );

CREATE TABLE Employees ( EmpID INT PRIMARY KEY, Name VARCHAR(50), DeptID INT, FOREIGN KEY (DeptID) REFERENCES Departments(DeptID) );

INSERT INTO Departments (DeptID, DeptName) VALUES (1, 'HR'), (2, 'Engineering'), (3, 'Marketing');

INSERT INTO Employees (EmpID, Name, DeptID) VALUES (1, 'Sagar', 1), (2, 'Mani', 2), (3, 'Nithish', NULL), (4, 'David', 1);

SELECT * FROM Employees; SELECT * FROM Departments;



![image](https://github.com/user-attachments/assets/8e2bd595-9f0e-4d41-a35f-995a94bdbec5)


SELECT Employees.Name AS Employee, Departments.DeptName AS Department FROM Employees INNER JOIN Departments ON Employees.DeptID = Departments.DeptID;

![image](https://github.com/user-attachments/assets/89ee90fb-d4e2-4134-9198-ca2ce8725d58)

SELECT Employees.Name AS Employee, Departments.DeptName AS Department FROM Employees LEFT JOIN Departments ON Employees.DeptID = Departments.DeptID;



![image](https://github.com/user-attachments/assets/984b854a-d0ea-49cf-8b0c-25114ea22f40)


