# User Authentication System

A secure and responsive Full-Stack User Authentication System developed as part of the Prodigy InfoTech Full Stack Web Development Internship.Task 01
This project allows users to register, log in securely, access a protected dashboard, and manage sessions while ensuring password security through bcrypt hashing and MongoDB database integration.

# Features

* User Registration
* Secure User Login
* Password Hashing using bcryptjs
* MongoDB Database Integration
* Protected Dashboard Access
* Session Management
* Logout Functionality
* Responsive User Interface

# Technologies Used

## Frontend

* HTML5
* CSS3
* JavaScript
 
## Backend

* Node.js
* Express.js

 ## Database

* MongoDB

## Dependencies

* bcryptjs
* mongoose
* dotenv

# Project Structure

```text
secure-auth-system/
│
├── models/
├── routes/
├── views/
├── public/
├── server.js
├── package.json
├── package-lock.json
├── README.md
└── .env
```

## Installation & Setup

### Clone Repository

```bash
git clone https://github.com/manyasrivastava17/PRODIGY_FS_01.git
```

### Install Dependencies

```bash
npm install
```

### Start Server

```bash
node server.js
```

### Open Browser

```text
http://localhost:3000
```

# Authentication Workflow

### Registration

* User enters username, email and password
* Password is hashed using bcryptjs
* User data is stored securely in database

### Login

* User enters registered credentials
* Password is verified
* Session is created after successful authentication

### Dashboard

* Only authenticated users can access dashboard
* Unauthorized access is restricted

### Logout

* Session is destroyed
* User is redirected to login page

## Testing

* User Registration Tested Successfully
* User Login Tested Successfully
* Dashboard Protection Tested
* Session Management Tested
* Logout Functionality Tested

## Security Features

* Password Hashing using bcryptjs
* Protected Dashboard Access
* Session-Based Authentication
* Secure Database Storage
# Screenshots

## Register Page
![Register](screenshots/register.png)

## Login Page
![Login](screenshots/login.png)

## Dashboard
![Dashboard](screenshots/dashboard.png)

## MongoDB Data
![MongoDB Data](screenshots/mongodb_data.png)
## Author

**Manya Srivastava**

B.Tech (AI & ML) Student | Aspiring Software Engineer | Full-Stack Web Development Intern at Prodigy InfoTech

GitHub: https://github.com/manyasrivastava17
## Acknowledgements

Special thanks to **Prodigy InfoTech** for providing this internship opportunity and supporting my learning journey in Full-Stack Web Development.



