CREATE TABLE projectss ( project_id INT PRIMARY KEY , project_name VARCHAR(50) NOT NULL, start_date DATE, end_date DATE );

CREATE TABLE EMPl( emp_id INT PRIMARY KEY , emp_name VARCHAR(30) NOT NULL, job_title VARCHAR(20) DEFAULT 'unassigned', project_id INT, FOREIGN KEY (project_id) REFERENCES project(project_id) );

INSERT INTO projectss (project_id,project_name, start_date, end_date) VALUES (1,'Web devop', '2024-01-01', '2024-06-30'), (2,'Financial management', '2024-02-15', '2024-08-15');

INSERT INTO ENPl (emp_id,emp_name, job_title, project_id) VALUES (1,'Ram', 'Developer', 1), (2,'kumar', 'Manager', 2);

SELECT * FROM projectss;

SELECT * FROM EMPl;


![image](https://github.com/user-attachments/assets/a4e4c3bb-799f-4d92-bf48-a6029b5968c0)
