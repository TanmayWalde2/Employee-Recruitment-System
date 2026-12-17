
# Employee Recruitment System

A DBMS college project built using HTML, CSS, JavaScript, Python Flask, and MySQL.

## Tech Stack
- Frontend: HTML, CSS, JavaScript
- Backend: Python Flask
- Database: MySQL 8.0+

## Setup Instructions

### 1. Clone the repository
```bash
git clone https://github.com/TanmayWalde2/Employee-Recruitment-System.git
cd Employee-Recruitment-System
```

### 2. Create the MySQL database
1. Open MySQL Workbench.
2. Open `recruitment_db.sql`.
3. Execute the SQL script.
4. This creates the `recruitment_db` database, tables, views, triggers, and sample data.

### 3. Create a virtual environment
```bash
python -m venv venv
```

Activate it on Windows:
```powershell
venv\Scripts\activate
```

### 4. Install dependencies
```bash
pip install -r requirements.txt
```

### 5. Configure environment variables

Create a `.env` file in the project root:

```env
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=recruitment_db
```

Replace `your_mysql_password` with your own MySQL password.

**Never upload your `.env` file to GitHub.**

### 6. Run the application
```bash
python app.py
```

Open your browser at:

http://127.0.0.1:5000

## Database Details

The project includes the following tables:

- department
- vacancy
- applicant
- qualification
- interviewer
- application
- interview
- selection

It also includes database views and triggers for recruitment-related operations.

