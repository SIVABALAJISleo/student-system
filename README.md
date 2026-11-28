# Student Management System – REST API

A backend-based Student Management System developed using **Node.js, Express.js, and MySQL** to manage student records through RESTful API endpoints. The application supports complete CRUD (Create, Read, Update, Delete) operations, enabling efficient student data management.

## 📌 Project Overview

The **Student Management System** is a RESTful API designed to simplify the management of student information.

It provides endpoints to create new student records, retrieve existing information, update student details, and delete records from a MySQL database.

The project demonstrates backend development concepts, REST API architecture, database connectivity, and server-side application development using Node.js and Express.js.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime environment |
| Express.js | Backend framework for building REST APIs |
| MySQL | Relational database management |
| dotenv | Environment variable management |
| body-parser | Request body parsing |
| Postman | API testing |
| Thunder Client | API testing |
| Nodemon | Automatic server restarting during development |

### Key Dependencies

- `mysql`
- `express`
- `dotenv`
- `body-parser`
- `nodemon`

## 🗄️ Database Configuration

The project uses MySQL to store and manage student information.

### Step 1: Create the Database

Start your MySQL server using XAMPP, MySQL Server, or another compatible environment.

Execute the following SQL command:

```sql
CREATE DATABASE student_system;

USE student_system;
```

### Step 2: Create the Students Table

```sql
CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE,
    gender VARCHAR(10),
    date_of_birth DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        ON UPDATE CURRENT_TIMESTAMP
);
```

### Database Fields

| Field | Description |
|---|---|
| id | Unique student identification number |
| first_name | Student's first name |
| last_name | Student's last name |
| email | Student's unique email address |
| gender | Student's gender |
| date_of_birth | Student's date of birth |
| created_at | Record creation timestamp |
| updated_at | Last modification timestamp |

## 🔗 API Endpoints

The application provides the following REST API endpoints:

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/students` | Retrieve all student records |
| GET | `/students/:id` | Retrieve a student by ID |
| POST | `/students` | Create a new student record |
| PUT | `/students/:id` | Update an existing student record |
| DELETE | `/students/:id` | Delete a student record |

### CRUD Operations

- **Create:** Add new student information to the database.
- **Read:** Retrieve all student records or an individual record.
- **Update:** Modify existing student information.
- **Delete:** Remove student records from the database.

## 🚀 How to Run the Project Locally

Follow these instructions to download, configure, and run the application on your local machine.

### Prerequisites

Make sure you have installed:

- [Node.js](https://nodejs.org/)
- [MySQL](https://www.mysql.com/) or XAMPP
- [Git](https://git-scm.com/)
- Postman or Thunder Client (for API testing)

### Step 1: Clone the Repository

Open your terminal and execute:

```bash
git clone https://github.com/SIVABALAJISleo/student-system
```

### Step 2: Navigate to the Project Directory

```bash
cd student_system
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Configure the Database

1. Start your MySQL server.
2. Create the `student_system` database.
3. Create the `students` table using the SQL query provided above.
4. Configure the database connection settings in your project.

If the application uses environment variables, configure a `.env` file with the appropriate database credentials:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=student_system
PORT=3000
```

Replace the example credentials with your actual MySQL configuration.

### Step 5: Start the Application

Run the following command:

```bash
node index.js
```

Alternatively, if Nodemon is installed:

```bash
nodemon index.js
```

### Step 6: Access the API

Once the server is running, access the API using your browser, Postman, or Thunder Client:

**Base URL:**

```text
http://localhost:3000
```

**Retrieve all students:**

```text
http://localhost:3000/students
```

## 🧪 API Testing

The API endpoints can be tested using:

- Postman
- Thunder Client (Visual Studio Code extension)

Test the different HTTP methods to verify that student records can be created, retrieved, updated, and deleted successfully.

## 🎯 Project Objectives

- Develop a RESTful API using Node.js and Express.js.
- Implement complete CRUD functionality.
- Establish connectivity between the backend and MySQL database.
- Understand HTTP methods and REST API architecture.
- Practice database operations and backend application development.
- Gain practical experience in collaborative software development.

## 🔮 Future Enhancements

Potential improvements include:

- Student authentication and authorization.
- Input validation and improved error handling.
- Pagination and search functionality.
- Role-based access control for administrators.
- API documentation using Swagger.
- Deployment to a cloud hosting platform.

## 👨‍💻 Project Information

**Project Name:** Student Management System  
**Project Type:** Backend Development / REST API  
**Backend:** Node.js and Express.js  
**Database:** MySQL  
**Architecture:** RESTful API  
**Version Control:** Git and GitHub

---

*Developed as a collaborative backend development project to demonstrate practical skills in REST API development, database management, and server-side programming.*
