DROP TABLE IF EXISTS employees;

CREATE TABLE employees (
    " Name"   VARCHAR(50),
    "Gender"  VARCHAR(50),
    "Salary"       NUMERIC(10,2),
    "Date of Birth" VARCHAR(50),
    "Department"   VARCHAR(50)
);


INSERT INTO employees ("Name", "Gender", "Salary", "Date of Birth", "Department")
VALUES 
    ('Allen', 'Male', 400000, '2002-05-31', 'Database'),
    ('Caleb', 'Male', 20000, '1990-08-31', 'Backend'),
    ('Kevin', 'Male', 200000, '1934-07-31', 'Frontend');


SELECT "First Name", "Second Name", "Salary"
FROM employees;

select * from employees;


UPDATE employees
SET "Salary" = 500000,
    "Department" = 'AI Research'
WHERE "First Name" = 'Allen';

UPDATE employees
SET "First Name" = 'Joseph'
WHERE "First Name" = 'Allen';

UPDATE employees
SET 
    "First Name" = 'Joseph',
    "Department" = 'Cloud Engineering'
WHERE "First Name" = 'Allen';

UPDATE employees
SET 
    "First Name" = 'Kevin',
    "Salary" = 600000,
    "Department" = 'AI Research'
WHERE "Second Name" = 'Kamau';

ALTER TABLE employees
ADD COLUMN "Email" VARCHAR(100);

ALTER TABLE employees
ADD COLUMN "Hire Date" DATE;

INSERT INTO employees 
(" Name", "Gender", "Salary", "Date of Birth", "Department", "Email", "Hire Date")
VALUES

('Caleb', 'Male', 20000, '1990-08-31', 'Backend', 'caleb.kamau@gmail.com', '2020-03-10'),
('Mary', 'Female', 350000, '1995-11-12', 'UI/UX', 'mary.njeri@gmail.com', '2021-09-05'),
('Brian', 'Male', 500000, '1988-02-25', 'DevOps', 'brian.mutiso@gmail.com', '2019-04-01');

DELETE FROM employees
WHERE "Email" IS NULL;

UPDATE employees
SET "Salary" = 600000
WHERE "First Name" = 'Joseph' AND "Second Name" = 'Otieno';

drop table employees;

CREATE TABLE employees (
    employee_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    gender VARCHAR(10) CHECK (gender IN ('Male', 'Female')),
    salary NUMERIC(12,2),
    date_of_birth DATE,
    department VARCHAR(50),
    email VARCHAR(100) UNIQUE,
    hire_date DATE
);

INSERT INTO employees 
(name, gender, salary, date_of_birth, department, email, hire_date)
VALUES
('Caleb', 'Male', 20000, '1990-08-31', 'Backend', 'caleb.kamau@gmail.com', '2020-03-10'),
('Mary', 'Female', 350000, '1995-11-12', 'UI/UX', 'mary.njeri@gmail.com', '2021-09-05'),
('Brian', 'Male', 500000, '1988-02-25', 'DevOps', 'brian.mutiso@gmail.com', '2019-04-01');

SELECT * FROM employees;

INSERT INTO employees 
(name, gender, salary, date_of_birth, department, email, hire_date)
VALUES
('Alice Wanjiku', 'Female', 150000, '1992-04-18', 'Frontend', 'alice.wanjiku@gmail.com', '2022-01-15'),
('Daniel Otieno', 'Male', 120000, '1987-07-09', 'QA', 'daniel.otieno@gmail.com', '2018-06-20'),
('Faith Mwende', 'Female', 95000, '1998-01-25', 'Marketing', 'faith.mwende@gmail.com', '2023-02-11'),
('George Kariuki', 'Male', 220000, '1985-10-02', 'Database', 'george.kariuki@gmail.com', '2017-08-01'),
('Linda Achieng', 'Female', 175000, '1991-12-14', 'Security', 'linda.achieng@gmail.com', '2020-11-05'),
('Peter Kamau', 'Male', 300000, '1983-03-29', 'Project Management', 'peter.kamau@gmail.com', '2015-09-10'),
('Sarah Naliaka', 'Female', 130000, '1996-06-30', 'Data Science', 'sarah.naliaka@gmail.com', '2021-07-22');

SELECT salary FROM employees;
select gender from employees;

CREATE TABLE staff (
    staff_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    gender VARCHAR(10) CHECK (gender IN ('Male', 'Female')),
    salary NUMERIC(12,2) ,
    date_of_birth DATE,
    department_id INT,
    email VARCHAR(100) UNIQUE,
    hire_date DATE
);

INSERT INTO staff 
(name, gender, salary, date_of_birth, department_id, email, hire_date)
VALUES
('Caleb Kamau', 'Male', 20000, '1990-08-31', 1, 'caleb.kamau@gmail.com', '2020-03-10'),
('Mary Njeri', 'Female', 350000, '1995-11-12', 3, 'mary.njeri@gmail.com', '2021-09-05'),
('Brian Mutiso', 'Male', 500000, '1988-02-25', 4, 'brian.mutiso@gmail.com', '2019-04-01'),
('Alice Wanjiku', 'Female', 150000, '1992-04-18', 2, 'alice.wanjiku@gmail.com', '2022-01-15'),
('Daniel Otieno', 'Male', 120000, '1987-07-09', 5, 'daniel.otieno@gmail.com', '2018-06-20');


select * from staff;
