CREATE TABLE home ( id INT, column1 VARCHAR(50), column2 VARCHAR(50), status VARCHAR(10) );

INSERT INTO home (id, column1, column2, status) VALUES (1, 'Kishore', 'New York', 'active'), (2, 'Dharanees', 'Los Angeles', 'inactive'), (3, 'Vishal', 'Chicago', 'active');

SELECT * FROM home;

![image](https://github.com/user-attachments/assets/13d1156c-a0e5-4490-b7d5-ed4feadf7c22)

CREATE VIEW active_home_view AS SELECT id, column1, column2 FROM home WHERE status = 'active'; SELECT * FROM active_home_view;
![image](https://github.com/user-attachments/assets/6d99f13c-0d86-4ec0-92b6-904a8994d78a)

