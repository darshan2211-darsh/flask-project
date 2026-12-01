# Flask with MySQL





## Introduction

Flask with MySQL is a web application that lets users register, log in, and view a personalized dashboard. It uses secure authentication with bcrypt password hashing, CSRF-protected forms, and session-based login. The project is ideal for learning how Flask connects with a MySQL database.






# Skills Used

* Python
* Flask
* MySQL
* bcrypt (password hashing)
* CSRF protection
* Session-based authentication
* HTML, CSS and Jinja2 templates





# Database Configuration
CREATE DATABASE IF NOT EXISTS `cloud_test_db` DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

USE `cloud_test_db`;

CREATE TABLE IF NOT EXISTS `users` (
    `id` INT AUTO_INCREMENT PRIMARY KEY,
    `username` VARCHAR(50) NOT NULL UNIQUE,
    `email` VARCHAR(100) NOT NULL UNIQUE,
    `password_hash` VARCHAR(255) NOT NULL,
    `role` ENUM('user', 'admin') DEFAULT 'user',
    `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;


INSERT INTO `users` (`username`, `email`, `password_hash`, `role`)
VALUES (
    'admin', 
    'admin@cloudtest.com', 
    'scrypt:admin123', 
    'admin'
)
ON DUPLICATE KEY UPDATE `username`=`username`;


## Or Import the schema.sql file directly

mysql -u root -p < schema.sql



## clone repo

sudo git clone  https://github.com/darshan2211-darsh/flask-project.git







## Create and Activate Virtual Environment
python3 -m venv venv  source venv/bin/activate



## Install Dependencies


pip install -r requirements.txt



# Configure Environment Variables (.env)

cp .env.example .env





## Open .env and set your configuration


MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=your_mysql_password
MYSQL_DB=cloud_test_db

SECRET_KEY=super_secret_cloud_test_key



PORT=5000




## Run the Application



python app.py




# Input

* Registration: name, email and password
* Login: registered email and password

  <img width="1920" height="1080" alt="Screenshot (24)" src="https://github.com/user-attachments/assets/21ce821c-8430-4261-a5df-fccbeb0e07ef" />






# Output

* A new user account created in the MySQL database, with the password stored as a bcrypt hash
* A successful login that starts a secure session
* A dashboard showing the logged-in user's personal details
* Error or validation messages for invalid input or wrong credentials

  <img width="1920" height="1080" alt="Screenshot (23)" src="https://github.com/user-attachments/assets/92d0c3a2-28c6-4392-aa70-5ac5e677a2f2" />




# Data Store in SQL




<img width="1920" height="1080" alt="Screenshot (25)" src="https://github.com/user-attachments/assets/3c945e11-5391-4096-8df7-3f62e5e9bbab" />



## Open your browser and visit: http://public-ip:5000



# 🔐 Default Admin Test Credentials

Username: admin
Email: admin@cloudtest.com
Password: admin123
Admin Portal Link: http://public-ip:5000/admin/login




# Project Structure


 flask_with_mysql/
├── app.py                  # Core Flask routes & PyMySQL logic
├── config.py               # Environment configuration loader
├── schema.sql              # Database setup & admin seed queries
├── requirements.txt        # Python package dependencies
├── .env.example            # Environment setup template
├── .env                    # Local environment variables (DB host/user/pass)
├── README.md               # Student deployment guide & instructions
├── templates/
│   ├── base.html           # Base layout with navigation & toast alerts
│   ├── index.html          # Landing page with DB connection status
│   ├── register.html       # Student registration page
│   ├── login.html          # User login page
│   ├── reset_password.html # Password reset page
│   ├── dashboard.html      # User dashboard
│   ├── admin_login.html    # Administrator login portal
│   └── admin_dashboard.html# Admin panel showing total user counts & directory
└── static/
    └── css/
        └── style.css       # Glassmorphism dark mode design system














# Conclusion

This project demonstrates a complete authentication flow with Flask and MySQL: registration, login, and a protected dashboard. It follows secure practices such as password hashing, CSRF protection and session management, and it gives beginners a solid base that can be extended with profile editing, password reset or role-based access.







## Author
  ### Darshan Patil




