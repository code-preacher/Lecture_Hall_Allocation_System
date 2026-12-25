# Lecture Hall Allocation System

Allocates lecture halls to courses by day, level and semester.

## Features

- Admins manage departments, courses, halls, lecturers, students and allocations
- Lecturers view courses, departments, halls and allocations
- Students view their schedule

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/Lecture_Hall_Allocation_System.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `extract_here.zip`, `admin/extract_here.zip`, `lecturer/extract_here.zip`, `student/extract_here.zip`.
4. Create a MySQL database named `lecture` and import `sql/lecture.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `config.php`.
6. Start Apache and MySQL, then open `http://localhost/Lecture_Hall_Allocation_System/`.

## Database tables

`admin`, `course`, `data`, `department`, `lecturer`, `lecture_hall`, `user`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `lecturer/` | Lecturer pages |
| `sql/` | Database file |
| `student/` | Student pages |
