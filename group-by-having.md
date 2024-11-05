CREATE TABLE SalesData ( sale_id INT PRIMARY KEY, product_name VARCHAR(100), sale_amount DECIMAL(10, 2), sale_date DATE ); INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) VALUES (1, 'Laptop', 1500.00, '2024-10-10'), (2, 'Laptop', 1400.00, '2024-10-12'), (3, 'Phone', 800.00, '2024-10-13'), (4, 'Phone', 750.00, '2024-10-15'), (5, 'Tablet', 300.00, '2024-10-15'); SELECT * FROM SalesData;

![image](https://github.com/user-attachments/assets/2b0b67c2-b2cb-4943-9dc1-7252c2050956)



CREATE TABLE SalesData ( sale_id INT PRIMARY KEY, product_name VARCHAR(100), sale_amount DECIMAL(10, 2), sale_date DATE ); INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) VALUES (1, 'Laptop', 1500.00, '2024-10-10'), (2, 'Laptop', 1400.00, '2024-10-12'), (3, 'Phone', 800.00, '2024-10-13'), (4, 'Phone', 750.00, '2024-10-15'), (5, 'Tablet', 300.00, '2024-10-15'); SELECT product_name, COUNT(*) AS total_sales FROM SalesData GROUP BY product_name;


![image](https://github.com/user-attachments/assets/817a9ba6-90a8-4c6d-97ca-c7665eb2c41e)




CREATE TABLE SalesData ( sale_id INT PRIMARY KEY, product_name VARCHAR(100), sale_amount DECIMAL(10, 2), sale_date DATE ); INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) VALUES (1, 'Laptop', 1500.00, '2024-10-10'), (2, 'Laptop', 1400.00, '2024-10-12'), (3, 'Phone', 800.00, '2024-10-13'), (4, 'Phone', 750.00, '2024-10-15'), (5, 'Tablet', 300.00, '2024-10-15'); SELECT product_name, SUM(sale_amount) AS total_amount FROM SalesData GROUP BY product_name HAVING SUM(sale_amount) > 1000;


![image](https://github.com/user-attachments/assets/04466e5e-ac5e-4b88-a4f7-e9ab9f7fc4ce)

