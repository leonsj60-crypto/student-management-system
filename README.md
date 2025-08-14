
# 📚 Student Management System (MySQL Project)

## 📌 Overview
This project is a **portfolio-ready MySQL database** for managing students, courses, enrollments, and grades in a school/college environment.  
It demonstrates **database design**, **data manipulation**, and **advanced SQL concepts** such as stored procedures, views, and triggers.

---

## 🎯 Features
- **50+ Students** with realistic names and birth dates
- **10 Courses** with credits
- **200+ Enrollments** linking students and courses
- **Grades Table** with letter grades (A–D, Pending)
- **Stored Procedure**: Generate student-specific reports
- **View**: Calculate average grade points for each course
- **Trigger**: Automatically assigns `"Pending"` grade on new enrollment

---

## 📂 Database Structure

### Tables
1. **students**
   - `student_id` (PK)
   - `first_name`, `last_name`
   - `email`
   - `date_of_birth`
   - `created_at`

2. **courses**
   - `course_id` (PK)
   - `course_name`
   - `course_code`
   - `credits`

3. **enrollments**
   - `enrollment_id` (PK)
   - `student_id` (FK → students)
   - `course_id` (FK → courses)
   - `enrollment_date`

4. **grades**
   - `grade_id` (PK)
   - `enrollment_id` (FK → enrollments)
   - `grade`

---

## 📊 Example Queries

### 1️⃣ List all students with their courses
```sql
SELECT s.first_name, s.last_name, c.course_name
FROM students s
JOIN enrollments e ON s.student_id = e.student_id
JOIN courses c ON e.course_id = c.course_id;
```

### 2️⃣ Students with grade 'A'
```sql
SELECT s.first_name, s.last_name, c.course_name, g.grade
FROM students s
JOIN enrollments e ON s.student_id = e.student_id
JOIN courses c ON e.course_id = c.course_id
JOIN grades g ON e.enrollment_id = g.enrollment_id
WHERE g.grade = 'A';
```

### 3️⃣ Average grade points per course
```sql
SELECT * FROM course_average_grades;
```

---

## ⚡ Advanced Features

### 📌 Stored Procedure
```sql
CALL GetStudentReport(1);
```
Generates a full report of courses and grades for a specific student.

### 📌 Trigger
Automatically assigns a default grade of `"Pending"` whenever a student enrolls in a course.

---

## 🚀 How to Use
1. Download the SQL file: `student_management_project.sql`
2. Import into MySQL:
   ```bash
   mysql -u root -p < student_management_project.sql
   ```
   or via MySQL Workbench / phpMyAdmin.
3. Run example queries or create your own reports.

---

## 📌 Author
**Your Name**  
_This project was created for learning, interviews, and portfolio demonstration._
