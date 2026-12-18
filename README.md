# Student Report Card Management System

A web-based Student Report Card Management System built using **C++, Drogon Framework, MySQL, HTML, and CSS**.

The application provides REST APIs to manage student records, subject marks, and automatically calculate student averages and grades.

## Features

- View all registered students.
- Search student details using roll number.
- Add new student records.
- Add and update subject marks.
- Automatically calculate average marks.
- Automatically assign grades.
- Delete student records.
- MySQL database integration.
- JSON-based REST API.
- CORS support for frontend integration.

## Technology Stack

| Technology | Purpose |
|---|---|
| C++17 or higher | Backend programming |
| Drogon | HTTP server and REST API |
| MySQL 8.0 | Database |
| HTML5 | Frontend structure |
| CSS3 | Frontend styling |
| CMake | Build system |
| JSON | API communication |

## Project Structure

```text
StudentReportCardSystem/
│
├── main.cc
├── CMakeLists.txt
├── config.example.json
├── config.yaml
│
├── models/
│   └── model.json
│
├── public/
│   ├── admin.html
│   ├── admin.css
│   ├── index.html
│   └── style.css
│
└── test/
    ├── CMakeLists.txt
    └── test_main.cc
```

## REST API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Check server status |
| GET | `/api/db-test` | Test MySQL connection |
| GET | `/api/students` | Retrieve all students |
| GET | `/api/students/{roll_no}` | Retrieve student details and marks |
| POST | `/api/students` | Add a student |
| POST | `/api/students/{roll_no}/marks` | Add subject marks |
| PUT | `/api/students/{roll_no}/marks/{subject_name}` | Update subject marks |
| DELETE | `/api/students/{roll_no}` | Delete a student |

## Grade Calculation

The system calculates grades automatically based on average marks.

| Average Marks | Grade |
|---|---|
| 90–100 | O |
| 80–89.99 | E |
| 70–79.99 | A |
| 60–69.99 | B |
| 50–59.99 | C |
| 40–49.99 | D |
| Below 40 | F |

## API Examples

### Add a Student

`POST /api/students`

```json
{
  "roll_no": 4068,
  "name": "Rahul"
}
```

### Add Subject Marks

`POST /api/students/4068/marks`

```json
{
  "subject_name": "Mathematics",
  "marks": 90
}
```

### Update Subject Marks

`PUT /api/students/4068/marks/Mathematics`

```json
{
  "marks": 95
}
```

## Installation and Setup

### Prerequisites

- Windows
- C++ compiler with C++17 or higher support
- CMake
- vcpkg
- Drogon framework with MySQL support
- MySQL Server 8.0 or compatible version
- Git

### 1. Clone the repository

```bash
git clone https://github.com/amitkumarboitai13-sys/StudentReportCardSystem.git
cd StudentReportCardSystem
```

### 2. Configure the database

Create the MySQL database:

```sql
CREATE DATABASE student_report_card;
```

Create the required tables using the project's database schema.

The backend expects these tables and columns:

**student**
- roll_no
- name
- grade
- average

**student_marks**
- id
- roll_no
- subject_name
- marks

### 3. Configure database credentials

Create your local `config.json` using `config.example.json` as a template.

Configure your MySQL connection and Drogon listener.

**Important:** Never commit your real `config.json` or database passwords to GitHub.

### 4. Build the project

Configure CMake using your installed vcpkg toolchain:

```powershell
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE="$env:VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake" -DVCPKG_TARGET_TRIPLET=x64-windows
```

Build:

```powershell
cmake --build build --config Release
```

### 5. Run the application

Run the executable from its configuration directory:

```powershell
cd build/Release
.\StudentReportCardSystem.exe
```

## Server URL

```text
http://localhost:5555
```

## Future Improvements

- Admin authentication and authorization.
- Input validation and improved error handling.
- Student search and filtering.
- Downloadable PDF report cards.
- Improved responsive frontend.
- Automated backend and API tests.
- Deployment to a cloud server.

## Author

**Amit Kumar Boitai**

B.Tech – Computer Science and Engineering

GitHub: [amitkumarboitai13-sys](https://github.com/amitkumarboitai13-sys)

---

*This project is being developed as a practical C++ backend and full-stack engineering project.*