# 🎓 Student Enrollment Application - Microsoft Access

A beginner-friendly *Microsoft Access database application* that manages student information and their course enrollments using tables, relationships, forms, and reports. This project showcases relational database design, user-friendly form creation, input validation, and formatted reporting in MS Access.

---

## 📌 Features

- 📋 *Two main tables*:
  - Students: Stores student details
  - Enrollments: Stores course enrollment details linked to students
- 🔗 *One-to-many relationship* between Students.StudentID and Enrollments.StudentID
- 🧾 *Student Enrollment Form* for entering student and enrollment data in one place
- 📄 *Custom report* displaying enrollment data: EnrollID, StudentID, CourseName, EnrollDate, FullName
- 🛡 *Input validation*:
  - FullName is required
  - PhoneNumber has an input mask for proper formatting
- 🧹 Fixed common formatting issues (e.g., EnrollDate displaying as ###### in report)

---

## 🧱 Database Design

### 🟦 Students Table
| Field Name  | Data Type    | Description               |
|-------------|--------------|---------------------------|
| StudentID   | AutoNumber (PK) | Unique student identifier |
| FullName    | Short Text   | Required field             |
| DOB         | Date/Time    | Date of birth              |
| Email       | Short Text   | Student email              |
| PhoneNumber | Short Text   | With input mask            |

### 🟧 Enrollments Table
| Field Name   | Data Type    | Description                       |
|--------------|--------------|-----------------------------------|
| EnrollID     | AutoNumber (PK) | Unique enrollment identifier     |
| StudentID    | Number       | Foreign key referencing Students  |
| CourseName   | Short Text   | Course student enrolled in        |
| EnrollDate   | Date/Time    | Date of enrollment                |

---

## 📝 Form

- *StudentEnrollmentForm*  
  A combined form to enter and update student and enrollment details. It includes:
  - Linked subform for course enrollment
  - Auto-filled or manually entered StudentID
  - Validation for required fields and masked phone input

---

## 📊 Report

- *EnrolledStudentsReport*  
  A printable report showing:
  - EnrollID, StudentID, CourseName, EnrollDate, and FullName
  - Clean formatting and adjusted column widths
  - Resolved ###### date issue by increasing textbox width and using "Short Date" format

---

## 🛠 Tech Stack

| Tool            | Purpose                          |
|-----------------|----------------------------------|
| Microsoft Access| Database creation and management |
| Access Forms    | User input and interface         |
| Access Reports  | Printing and data presentation   |
| Input Masks     | Phone formatting and validation  |

---

## 📂 How to Use

1. Open the .accdb file in *Microsoft Access*.
2. Navigate to the *form* to enter new student and enrollment records.
3. Use the *report* to view and print student enrollment data.

---

## 🎯 Learning Objectives

- Understand and apply relational database design in MS Access
- Use primary and foreign keys to link tables effectively
- Build user-friendly forms for data entry
- Create reports for presenting and printing structured data
- Implement input validation and formatting (e.g., input masks)

---

## 📁 Project Files

- StudentEnrollment.accdb – Main Access database file
- Sample screenshots (optional)
- This README.md

---

## 👩‍💻 Author

*Varshitha Baira*  
🔗 [LinkedIn].https://www.linkedin.com/in/varshitha-baira-3ab777254/  
💻 [GitHub].https://github.com/varshithabaira
📧 varshithabaira02@gmail.com

---

## ⭐ Acknowledgements

Thanks to Innomatics Research Labs for providing the learning environment and project submission platform.

---

## 📌 Tags

#MSAccess #DatabaseDesign #StudentEnrollment #AccessForms #AccessReports #BeginnerProject #DataValidation #GitHubPortfolio
