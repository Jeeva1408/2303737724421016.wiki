CREATE TABLE em ( emp_id INT PRIMARY KEY , ename VARCHAR(30) NOT NULL, job_desc VARCHAR(20) DEFAULT 'unassigned', salary INT, pan VARCHAR(10) UNIQUE );

INSERT INTO em (emp_id,ename, job_desc, salary, pan) VALUES (1,'Aswin', 'Manager', 150000, '1234F'), (2,'Ajith', 'Developer', 190000, '5678K'), (3,'Sekar', 'unassigned', 110000, '9876P');

SELECT * FROM em;

![jeeva git 2 err](https://github.com/user-attachments/assets/45518834-6261-465f-9c2a-a2756aee16de)
