1)CREATE TABLE student(
	r_no INT PRIMARY KEY,
    name VARCHAR(30),
    cgpa DECIMAL(3,2)
);
![Screenshot (112)](https://github.com/user-attachments/assets/dbe063dd-18c2-4728-8066-85da59880261)

2)ALTER TABLE student ADD department VARCHAR(5);
![Screenshot (182)](https://github.com/user-attachments/assets/f3b6d436-6914-4521-9884-a6d9821a4cfb)

3)ALTER TABLE student ADD age INT;
![Screenshot (183)](https://github.com/user-attachments/assets/7420bec4-c106-4809-888f-905ee641a00c)

4)INSERT INTO student VALUES
(1,"Akshaya",8.4,"csbs",18),
(2,"Aanadh",8.7,"it",17),
(3,"Dharshini",7.1,"cse",18),
(4,"Oviya",8.6,"csbs",19),
(5,"Priya",9.8,"aids",17),
(6,"Shanthi",7.1,"cse",18);
![Screenshot (184)](https://github.com/user-attachments/assets/c6a7706e-49da-4637-a11c-4c384b830013)

5)SELECT * FROM student;
SELECT name,cgpa FROM student;
![Screenshot (185)](https://github.com/user-attachments/assets/7e893191-99b4-456f-9421-7d4a4450e051)

6)SELECT cgpa
FROM student
WHERE cgpa>8.0;
![Screenshot (186)](https://github.com/user-attachments/assets/f9f091bf-7d8c-4054-967d-8257dc8a5ca8)

7)SELECT r_no,name,cgpa FROM  student
WHERE cgpa>8.0 AND department = 'csbs';
![Screenshot (187)](https://github.com/user-attachments/assets/6480f64d-55dc-4358-95de-9f2c42690e0a)

8)SELECT * FROM student 
WHERE department='csbs' OR department='cse'
![Screenshot (188)](https://github.com/user-attachments/assets/34ac54a3-04f2-414e-96ee-c356b65f17bb)

9)SELECT * FROM student
WHERE department NOT IN ('aids','it');
![Screenshot (190)](https://github.com/user-attachments/assets/1421fef4-3095-43d9-862d-5b86f6d5a9c3)

10)SELECT * FROM student
WHERE department IN ('aids','it');
![Screenshot (191)](https://github.com/user-attachments/assets/0d6d5ca0-87dc-4e89-a4c2-fe597b543ec5)

11)SELECT * FROM student
WHERE age BETWEEN 18 AND 23;
![Screenshot (192)](https://github.com/user-attachments/assets/d4f28c0d-12cd-411c-a473-e702384ed4f6)

12)SELECT * FROM student
WHERE age BETWEEN 18 AND 23;
LIMIT 3;

13)SELECT * FROM student
WHERE age>18 or age<19;
![Screenshot (193)](https://github.com/user-attachments/assets/f8eecd75-75ed-41b4-ae9d-e803d08788c5)

14)SELECT * FROM student
WHERE name LIKE 'S%';
![Screenshot (194)](https://github.com/user-attachments/assets/866bcc11-3ca2-4084-a049-ac1adb3e6d3c)

15)SELECT * FROM student
WHERE name LIKE 'A%';
![Screenshot (195)](https://github.com/user-attachments/assets/18a877f6-9da8-4c95-803c-fc4d1182bbde)

16)UPDATE student
SET department= "ece"
WHERE department = "it";
![Screenshot (196)](https://github.com/user-attachments/assets/cc7a73e9-040d-4d83-8d90-18c1c1afccb6)

17)DELETE from student
WHERE r_no = 5;
![Screenshot (197)](https://github.com/user-attachments/assets/a88e95f5-6d45-4323-993e-5af0ed025f8e)

18)SELECT DISTINCT department
FROM student;
![Screenshot (198)](https://github.com/user-attachments/assets/38f25158-3d28-4cb7-be8d-c344f4149e77)

20)SELECT * FROM student
ORDER BY age;
![Screenshot (199)](https://github.com/user-attachments/assets/2b7c1b71-1434-4c86-83c7-3e46cb29dfb7)

21)SELECT * FROM student
ORDER BY age DESC;
![Screenshot (200)](https://github.com/user-attachments/assets/8ef40c0f-16d1-497e-952c-595cad9b6bc5)

22)SELECT * FROM student
WHERE department="csbs"
ORDER BY age DESC;
![Screenshot (201)](https://github.com/user-attachments/assets/063473d5-a2f5-4616-a227-ba99dbfa4931)

23)SELECT * FROM student
ORDER BY (CASE department
WHEN 'csbs' THEN 1
WHEN 'cse' THEN 2
WHEN 'aids' THEN 3
WHEN 'ece' THEN 4
ELSE 100 END);
![Screenshot (202)](https://github.com/user-attachments/assets/e7e1395c-a447-4f0f-928c-a23e139ae27e)

24)SELECT COUNT(*) FROM student;
![Screenshot (203)](https://github.com/user-attachments/assets/679dd12e-f9de-4937-8216-8089e12d4a33)

25)SELECT AVG(cgpa) 
FROM student;
![Screenshot (204)](https://github.com/user-attachments/assets/00d48259-077d-48a1-b575-e41d7261e8e8)

26)SELECT SUM(cgpa)
FROM student;
![Screenshot (205)](https://github.com/user-attachments/assets/e6c863c3-bbe0-4ac1-b364-a15bfe9220e6)

27)SELECT MIN(cgpa) FROM student;
![Screenshot (206)](https://github.com/user-attachments/assets/8bb475ae-3257-48a6-82a7-59a08e8e3dae)

28)SELECT MAX(cgpa) FROM student;
![Screenshot (207)](https://github.com/user-attachments/assets/a5f17248-7a82-4430-841f-65c61ea01ee8)

29)SELECT name,CONCAT(cgpa,"%")
FROM student;
![Screenshot (208)](https://github.com/user-attachments/assets/4cc5d528-aa62-42f3-a631-5727775d7882)

30)ALTER TABLE student ADD COLUMN native;
![Screenshot (209)](https://github.com/user-attachments/assets/8a5bc668-c774-4b17-89fb-59a7ea2f26be)

31)UPDATE  student 
SET native="salem"
WHERE r_no= 1;
UPDATE  student 
SET native="trichy"
WHERE r_no= 2;
UPDATE  student 
SET native="namakkal"
WHERE r_no= 3;
UPDATE  student 
SET native="t_gode"
WHERE r_no= 4;
UPDATE  student 
SET native="salem"
WHERE r_no= 6;
![Screenshot (210)](https://github.com/user-attachments/assets/b23c1bfe-fc43-4e1f-8244-d58bb487fb95)

32)SELECT department,FORMAT(AVG(cgpa),0) CGPA
FROM student 
GROUP BY department;
![Screenshot (211)](https://github.com/user-attachments/assets/bd95ad1d-551d-4abe-a80e-1793a391b697)

33)SELECT department,COUNT(r_no) count
FROM student 
GROUP BY department
![Screenshot (212)](https://github.com/user-attachments/assets/474223ff-acf6-4607-81d5-562ea3bc3102)

34)SELECT * FROM student
WHERE name LIKE '__A%';
![Screenshot (213)](https://github.com/user-attachments/assets/6c354f91-a6c9-4c0b-98f5-1be9e161e4de)

35)SELECT * FROM student
WHERE name LIKE 'O % a';


