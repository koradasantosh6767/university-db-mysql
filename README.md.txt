# 🎓 University / College Management System – MySQL

![MySQL](https://img.shields.io/badge/Database-MySQL-blue?style=flat&logo=mysql)
![Status](https://img.shields.io/badge/Status-Complete-green)
![Normalization](https://img.shields.io/badge/Normalization-1NF%20%7C%202NF%20%7C%203NF-orange)

A fully normalized relational database project built using **MySQL**, covering schema design, CRUD operations, complex JOIN queries, and complete data retrieval for a University/College Management System.

---

## 📁 Project Structure

```
university-db-mysql/
│
├── README.md
└── university_complete.sql      ← Full project (schema + data + queries)
```

---

## 🗄️ Database Tables (7 Normalized Tables)

| Table          | Description                                  |
|----------------|----------------------------------------------|
| `departments`  | Department info and Head of Department (HOD) |
| `professors`   | Professor details linked to department       |
| `students`     | Student records linked to department         |
| `courses`      | Course details with professor & department   |
| `enrollments`  | Many-to-Many: students ↔ courses (grades)    |
| `exams`        | Exam records per course                      |
| `exam_results` | Many-to-Many: students ↔ exams (marks)       |

---

## 🧠 Normalization Applied

### ❌ Before Normalization (0NF – Unnormalized)
| student_name | courses       | professor  | dept    | dept_hod  |
|--------------|---------------|------------|---------|-----------|
| Ravi Kumar   | Math, Physics | Dr. Sharma | Science | Dr. Mehta |

Problems: multi-valued columns, repeated data, update anomalies.

### ✅ 1NF – First Normal Form
- Every column holds **one atomic value**
- No repeating groups
- Example: "Math, Physics" split into separate enrollment rows

### ✅ 2NF – Second Normal Form
- No **partial dependencies** on composite keys
- `student_name` depends only on `student_id` → moved to `students` table
- `grade` depends on both `student_id` AND `course_id` → stays in `enrollments`

### ✅ 3NF – Third Normal Form
- No **transitive dependencies**
- `dept_hod` depends on `dept_name`, not `professor_id` → moved to `departments`
- `salary` belongs to `professors`, not `courses`

---

## ⚙️ How to Run This Project

### Prerequisites
- Install [MySQL](https://dev.mysql.com/downloads/) (v8.0+)
- Install [MySQL Workbench](https://dev.mysql.com/downloads/workbench/)

### Steps
```bash
# 1. Open MySQL Workbench
# 2. Connect to your local MySQL server
# 3. Open the file: university_complete.sql
# 4. Click the ⚡ Execute button (or press Ctrl+Shift+Enter)
# 5. All tables, data, and queries will run automatically
```

---

## 📋 What's Included in the SQL File

### ✅ Schema Design (CREATE TABLE)
- 7 normalized tables with proper data types
- Primary Keys, Foreign Keys, UNIQUE, CHECK, DEFAULT, ENUM constraints
- ON DELETE CASCADE and ON DELETE RESTRICT rules

### ✅ Sample Data (INSERT)
- 5 Departments
- 5 Professors
- 8 Students
- 8 Courses
- 14 Enrollments
- 7 Exams
- 10 Exam Results

### ✅ CRUD Operations
| Operation | Examples |
|-----------|----------|
| INSERT    | Add student, course, enrollment, exam result |
| SELECT    | Report card, failed students, top 3 by GPA, low attendance |
| UPDATE    | Grade update, promotion, salary hike, graduated status |
| DELETE    | Remove student (CASCADE), drop course, cancel exam |

### ✅ Advanced Queries
- 🏆 Top 3 students by average grade
- 📉 Students with attendance below 75%
- 👨‍🏫 Professor workload report
- 🏛️ Department-wise student count
- 📊 CGPA calculator (weighted credit system)
- 📋 University Master Report (all tables joined)
- 📈 Full Student Academic Records with CGPA

### ✅ Full Database Retrieval (11 Sections)
- All 7 tables retrieved individually
- JOIN versions of every table
- Master report combining all tables
- Summary statistics (UNION ALL)
- Department-wise summary
- Student academic records with CGPA

---

## 🔗 Concepts Used

- `PRIMARY KEY`, `FOREIGN KEY`
- `UNIQUE`, `CHECK`, `DEFAULT`, `ENUM` Constraints
- `INNER JOIN`, `LEFT JOIN` across multiple tables
- `GROUP BY`, `ORDER BY`, `HAVING`
- `COUNT`, `AVG`, `SUM`, `MAX`, `MIN`
- `CASE WHEN` (grade performance labels)
- `UNION ALL` (summary statistics)
- `NULLIF` (safe division for CGPA)
- `CONCAT`, `ROUND`, `CURDATE`, `DATE_ADD`
- Subqueries, Cascade Deletes

---

## 🛠️ Tools Used

- **MySQL 8.0**
- **MySQL Workbench**

---

## 👨‍💻 Author

> Add your name, LinkedIn, and GitHub profile link here

---

## 📄 License

This project is open source and available for educational use.