1)CREATE TABLE student(
	r_no INT PRIMARY KEY,
    name VARCHAR(30),
    cgpa DECIMAL(3,2)
);
![Screenshot (216)](https://github.com/user-attachments/assets/340a8410-9d9a-4559-961c-25669f0acafd)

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
![Screenshot (217)](https://github.com/user-attachments/assets/de31c902-9dfa-433d-a628-3f0918b393e4)

36)SELECT department,COUNT(r_no) AS count 
FROM student
GROUP BY department 
HAVING COUNT(r_no)>1;
![Screenshot (218)](https://github.com/user-attachments/assets/f04ae719-15c6-43ea-8c3f-03a36394557a)

37)SELECT department,COUNT(r_no) AS count 
FROM student
GROUP BY department 
HAVING COUNT(r_no)>1
ORDER BY department;
![Screenshot (219)](https://github.com/user-attachments/assets/8db0cdeb-c25c-4f4d-8d7c-2e2231d133f5)

38)SELECT department,COUNT(r_no) AS count
FROM student 
GROUP BY department 
HAVING COUNT(r_no)>1
ORDER BY COUNT(r_no) DESC
![Screenshot (220)](https://github.com/user-attachments/assets/d9c2436c-aefc-4e57-8c81-18250fe26932)

39)SELECT department,COUNT(r_no) AS count
FROM student 
WHERE age>19
GROUP BY department 
HAVING COUNT(r_no)>1
ORDER BY COUNT(r_no) DESC;
![Screenshot (221)](https://github.com/user-attachments/assets/a99a2dc6-90c8-410f-b43c-ff8be2dcc717)

40)CHECK age=18
WHERE name='Akshaya';
![Screenshot (222)](https://github.com/user-attachments/assets/767815d5-25b8-4fec-b836-bbf19510e829)


41)CREATE TABLE branch (
branch_id INT PRIMARY KEY,
br_name VARCHAR(30) NOT NULL,
adrs VARCHAR(200) );
![Screenshot (223)](https://github.com/user-attachments/assets/62fe186e-7a67-4b3c-b6a0-c5476fc40543)

42)CREATE TABLE students (
r_no INT PRIMARY KEY,
name VARCHAR(30),
department VARCHAR(5),
age INT,
branch_id INT,
CONSTRAINT FK_branchId FOREIGN KEY(branch_id) REFERENCES branch(branch_id));
![Screenshot (224)](https://github.com/user-attachments/assets/53ed8586-71c2-4493-a21c-9f05f79d8e00)

43)ALTER TABLE employee
DROP FOREIGN KEY FK_branchId;

44)SHOW INDEX FROM student;
![Screenshot (225)](https://github.com/user-attachments/assets/4c48c041-8178-44d4-8bf8-3e11fc25992d)

45)CREATE INDEX name_index ON student (name);
![Screenshot (226)](https://github.com/user-attachments/assets/5771c977-ef78-4e15-b92a-be81f54717d5)

46)ALTER TABLE student 
DROP INDEX name_index;
![Screenshot (227)](https://github.com/user-attachments/assets/1b4c628b-45c5-42b1-a46e-61945dd97e5b)

47)ALTER TABLE student 
ADD INDEX(name);
![Screenshot (228)](https://github.com/user-attachments/assets/01ffd2d4-7899-4867-9ee3-d2caf568ee39)

48)drop table student;
![Screenshot (229)](https://github.com/user-attachments/assets/dd3abe9d-cfcb-4dd7-9fcd-4c2fd51869e7)

49)CREATE TABLE student (
r_no INT PRIMARY KEY,
name VARCHAR(30),
department VARCHAR(5),
age INT,
branch_id INT,
CONSTRAINT FK_branchId FOREIGN KEY(branch_id) REFERENCES branch(branch_id));

50)INSERT INTO branch VALUES(1,"Chennai","16 ABC Road");
INSERT INTO branch VALUES(2,"Coimbatore","120 15th Block");
INSERT INTO branch VALUES(3,"Mumbai","25 XYZ Road");
INSERT INTO branch VALUES(4,"Hydrabad","32 10th Street");

51)INSERT INTO Students VALUES(1,'Aarthi','ECE',1000000,2);
INSERT INTO Students VALUES(2,'dhivya','CSE',2500000,2);
INSERT INTO Students VALUES(3,'prema','AIDS',2000000,1);
INSERT INTO Students VALUES(4,'dharsha','AIDS',1300000,2);
INSERT INTO Students VALUES(5,'kavya','CSBS',2000000,3);
INSERT INTO Students VALUES(6,'vidhu','CSE',3000000,1);
INSERT INTO Students VALUES(7,'Abdul','CSBS',2000000,1);
INSERT INTO Students VALUES(8,'Ramya','IT',1000000,2);
INSERT INTO Students VALUES(9,'naveena','CSBS',8000000,3);
INSERT INTO Students VALUES(10,'Arvind','CSE',2800000,3);
INSERT INTO Students VALUES(11,'Akil','IT',1000000,1);
INSERT INTO Students VALUES(12,'abi','ECE',2200000,1);
INSERT INTO Students VALUES(13,'shalini','IT',2100000,2);
INSERT INTO Students VALUES(14,'Vidya','ECE',2200000,NULL);
INSERT INTO Students VALUES(15,'nisha','IT',2100000,NULL);
![Screenshot (230)](https://github.com/user-attachments/assets/822aa3f8-2d95-4666-bc94-f06e894773bb)

52)SELECT * FROM students
Limit 5;
![Screenshot (232)](https://github.com/user-attachments/assets/a5d524f4-c3be-4410-b9e5-e2f90b8087ae)

53)SELECT * FROM Branch;
![Screenshot (233)](https://github.com/user-attachments/assets/8dd945af-2943-4138-8929-1ffe90938d70)

54)SELECT students.r_no, students.name, students.department,branch.br_name
FROM students
INNER JOIN branch
ON students.branch_id=branch.branch_id
ORDER BY r_no;
![Screenshot (234)](https://github.com/user-attachments/assets/17334f8a-61b2-4668-b1ae-6e7aa07d5a3c)

55)SELECT students.r_no,students.name,students.department,branch.br_name
FROM students,branch
WHERE students.branch_id=branch.branch_id
ORDER BY r_no;
![Screenshot (235)](https://github.com/user-attachments/assets/1c5c4122-44d9-41f3-997c-adf3143d0a4b)

56)SELECT s.r_no,s.name,s.department,b.br_name
FROM students AS s
INNER JOIN branch AS b
ON s.branch_id=b.branch_id
ORDER BY s.r_no;
![Screenshot (236)](https://github.com/user-attachments/assets/d2bb641d-b84d-492d-a019-8bfb98e4640e)

57)SELECT students.r_no, students.name, students.departmenr,branch.br_name
FROM students 
RIGHT JOIN branch
ON students.branch_id=branch.branch_id
ORDER BY r_no;
![Screenshot (237)](https://github.com/user-attachments/assets/48563082-6df3-4883-ad9d-b4ed87ad09af)

58)SELECT students.r_no, students.name, students.department,branch.br_name
FROM students 
LEFT JOIN branch
ON students.branch_id=branch.branch_id
ORDER BY r_no;
![Screenshot (238)](https://github.com/user-attachments/assets/a5ca25a0-79d7-4d32-a4bd-aee78e3f3190)
![Screenshot (239)](https://github.com/user-attachments/assets/082c4b29-df86-4adf-afb3-2e3f69996871)

59)SELECT students.r_no, students.name, students.department,branch.br_name
FROM students 
CROSS JOIN branch;
![Screenshot (240)](https://github.com/user-attachments/assets/c5b622ad-bf43-44b5-aef6-205958ba8f63)
![Screenshot (241)](https://github.com/user-attachments/assets/6eca169d-78dc-4969-8b56-bc316f17ed45)
![Screenshot (242)](https://github.com/user-attachments/assets/c2d3b4a0-8e84-46c0-af07-fb31226b6680)
![Screenshot (243)](https://github.com/user-attachments/assets/cb1c6f89-87cf-4672-860d-aa886e9edd5c)
![Screenshot (244)](https://github.com/user-attachments/assets/f351a906-ffc0-4d96-ae89-46ebd8cf8abb)
![Screenshot (245)](https://github.com/user-attachments/assets/192b4dd7-6ec7-45d9-a3af-d5885739d6b0)
![Screenshot (246)](https://github.com/user-attachments/assets/0dfc65e9-5123-4bee-b0f5-7cb513c2ca98)
![Screenshot (247)](https://github.com/user-attachments/assets/701dc4af-0c8b-47ff-b702-3268fe39ad52)
![Screenshot (248)](https://github.com/user-attachments/assets/b5c75041-3aad-4b3f-b7d4-235b380bf921)

60)SELECT * FROM branch
UNION 
SELECT * FROM students;
![Screenshot (249)](https://github.com/user-attachments/assets/49340b10-b068-42b8-ac3b-fecb60f70fa8)

61)SELECT * FROM branch
UNION ALL
SELECT * FROM students;

62) SELECT branch_id,br_name
FROM branch
WHERE EXISTS 
( SELECT * FROM students
WHERE department="ECE" AND branch.branch_id = students.branch_id)
![Screenshot (251)](https://github.com/user-attachments/assets/e5d98c2a-e398-424f-beb7-752bbc2e97af)

63)SELECT * FROM students 
WHERE branch_id <> ALL ( SELECT branch_id FROM branch
WHERE br_name IN ("Chennai","Mumbai"));
![Screenshot (252)](https://github.com/user-attachments/assets/4727be2f-fb56-4d92-9fce-927e9ecbe798)

64)CREATE VIEW stud
AS
SELECT students.r_no,students.name,students.department,branch.br_name
FROM students
INNER JOIN branch
ON students.branch_id=branch.branch_id
ORDER BY r_no;
![Screenshot (253)](https://github.com/user-attachments/assets/b56dba28-b66f-4290-9166-c7f5eca74084)

65)SELECT * FROM stud;
![Screenshot (254)](https://github.com/user-attachments/assets/35bb9d8d-8f46-45e9-b93a-5238332a7450)

66)DROP VIEW stud;
![Screenshot (255)](https://github.com/user-attachments/assets/31712d69-e4d6-4212-8d0f-85528ea31554)

67)CREATE OR REPLACE VIEW stud
AS 
SELECT students.r_no,students.name,students.department,branch.br_name
FROM students
INNER JOIN branch
ON students.branch_id=branch.branch_id;
![Screenshot (256)](https://github.com/user-attachments/assets/e420f1f2-b84b-47e1-9f9d-6fe6bf329fcd)

