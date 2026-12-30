# Employee_management_system
# 👥 Employee Management System

A lightweight desktop application for managing employee records. Built with **Python**, **Tkinter**, and **MySQL**, it gives you a simple form and table to add, review, edit, and remove employee details.

## ✨ Features

- Add employee records with name, salary, department, age, and gender
- Select a record from the table to load it into the form
- Update or delete the selected employee
- Refresh the employee list or clear the form
- Validate required fields, salary, and age before saving
- Create the MySQL database and employee table automatically when connecting

## 🧰 Built with

- Python 3
- Tkinter and `ttk` (included with most standard Python installations)
- MySQL Server
- MySQL Connector/Python

## 📁 Project files

| File | Purpose |
| --- | --- |
| `app.py` | Starts the desktop interface and handles form and table actions. |
| `database.py` | Connects to MySQL and performs employee database operations. |

## 🚀 Getting started

### 1. Install prerequisites

Install Python 3 and make sure a MySQL server is running on your computer. Then install the MySQL connector:

```bash
py -m pip install mysql-connector-python
```

On systems where the Python launcher is `python`, use:

```bash
python -m pip install mysql-connector-python
```

### 2. Configure the MySQL connection

Open `database.py` and set the values in `DB_CONFIG` to match your local MySQL setup:

```python
DB_CONFIG = {
    "host": "127.0.0.1",
    "port": 3306,
    "user": "your_mysql_user",
    "password": "your_mysql_password",
    "use_pure": True
}
```

Use your own MySQL credentials. The app creates the `employee_management` database and its `employees` table on first connection, so you do not need to create them manually.

### 3. Run the app

From the project folder, run:

```bash
py app.py
```

Or, if needed:

```bash
python app.py
```

## 🖥️ Using the application

1. Enter the employee details. All fields are required.
2. Click **Add Employee** to save a new record.
3. Select a row in the employee table to load its details into the form.
4. Click **Update Employee** to save changes to that record.
5. Click **Delete Employee** and confirm to remove the selected record.
6. Use **Refresh** to reload the table or **Clear** to reset the form.

Salary must be a non-negative number, and age must be a positive whole number. Choose a gender from the available list.

## 🗄️ Database structure

The application uses the `employee_management` database and an `employees` table with these columns:

| Column | Type | Description |
| --- | --- | --- |
| `employee_id` | Integer, auto-increment | Primary key for each employee |
| `employee_name` | Text (up to 100 characters) | Employee name |
| `salary` | Decimal (10, 2) | Employee salary |
| `department` | Text (up to 100 characters) | Department name |
| `age` | Integer | Employee age |
| `gender` | Text (up to 20 characters) | Selected gender |

## 🛠️ Troubleshooting

- **MySQL connection error:** Confirm the MySQL service is running and that the host, port, username, and password in `database.py` are correct.
- **Connector import error:** Install the dependency with `py -m pip install mysql-connector-python`.
- **No employee changes appear:** Click **Refresh** to reload the table after checking that the operation completed successfully.

## 🔒 Credential note

`database.py` currently stores the MySQL password in the source file. Keep your credentials private, and avoid committing real passwords to a public repository. For a shared or deployed project, move database credentials to environment variables or another private configuration source.

---

Made for straightforward employee record management. 💼
