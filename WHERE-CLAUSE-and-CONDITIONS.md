CREATE TABLE employes ( id INT PRIMARY KEY, name VARCHAR(50), jobdesp VARCHAR(100), salary DECIMAL(10, 2) );

INSERT INTO employes (id, name, jobdesp, salary) VALUES (1,'David', 'Software Engineer', 70000.00), (2, 'Mani', 'Data Analyst', 65000.00), (3, 'Karna', 'HR Manager', 60000.00), (4, 'Deva', 'Marketing Specialist', 55000.00), (5, 'Jeeva', 'Product Manager', 80000.00); select * from employes;

![image](https://github.com/user-attachments/assets/c9511106-b975-498e-94ae-301341c50bd5)

SELECT * FROM employes WHERE salary > 60000;




![image](https://github.com/user-attachments/assets/24a6f1c7-1e98-4413-a6df-3eefa01965fd)


SELECT * FROM employes WHERE jobdesp = 'Software Engineer' AND salary > 65000;

![image](https://github.com/user-attachments/assets/5b32a7fc-929c-4cac-b5d1-2313add1f5f5)


