CREATE TABLE college ( student_id INT PRIMARY KEY, student_name VARCHAR(50), department VARCHAR(50), age INT, marks INT ); INSERT INTO college (student_id, student_name, department, age, marks) VALUES (1, 'Suresh', 'CS', 20, 85), (2, 'Viswa', 'CS', 21, 92), (3, 'Sai', 'ECE', 19, 76), (4, 'Karnan', 'ME', 22, 89), (5, 'Jack', 'CS', 20, 95);

select * from college;



![image](https://github.com/user-attachments/assets/2b180a01-2891-441c-9f5f-5e73d99a6437)









SELECT COUNT(*) AS student_count FROM college;

![image](https://github.com/user-attachments/assets/ae1fba2f-35b3-4dd4-b5e6-e3c4fc5d2214)





SELECT SUM(marks) AS total_marks FROM college;

![image](https://github.com/user-attachments/assets/d52f61be-8e0f-46d0-a2d0-ffa133300017)




SELECT AVG(marks) AS average_marks FROM college;


![image](https://github.com/user-attachments/assets/ee40a0cc-1800-49fa-b0d7-4f2c5dac12ec)




SELECT MAX(marks) AS highest_marks, MIN(marks) AS lowest_marks FROM college;
![image](https://github.com/user-attachments/assets/468fa780-2436-4992-80f0-2e5d7343a2f2)




SELECT UPPER(student_name) AS name_upper FROM college;
![image](https://github.com/user-attachments/assets/ca2a8913-1291-40c4-9648-dee32565d974)



SELECT student_name || ' - ' || department AS name_department FROM college;
![image](https://github.com/user-attachments/assets/f9b1dcca-5773-406a-8ea5-208a3f825776)

