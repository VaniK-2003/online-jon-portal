# 💼 Online Job Portal - Full-Stack Java Application

A complete job portal application built with **Java Spring Boot** backend and **HTML/CSS/JavaScript** frontend. This project demonstrates role-based authentication, RESTful API design, and modern web development practices.

## 🚀 Features

### For Job Seekers (USER)
- ✅ Browse and search job listings
- ✅ Apply for jobs with cover letter
- ✅ Track application status
- ✅ Manage profile and resume
- ✅ Withdraw pending applications

### For Recruiters (RECRUITER)
- ✅ Post new job openings
- ✅ Manage job postings (edit, delete, close)
- ✅ View applications for posted jobs
- ✅ Update application status
- ✅ Add recruiter notes to applications

### For Administrators (ADMIN)
- ✅ Manage all users
- ✅ View system statistics
- ✅ Delete users
- ✅ Manage all jobs

## 🛠️ Technology Stack

### Backend
- **Java 17**
- **Spring Boot 3.2.1**
- **Spring Security** with JWT authentication
- **Spring Data JPA** with Hibernate
- **MySQL 8.x**
- **Maven** for dependency management

### Frontend
- **HTML5**
- **CSS3** with modern design
- **JavaScript (ES6+)**
- **Fetch API** for HTTP requests

## 📋 Prerequisites

Before running this project, ensure you have:

- ✅ **Java 17** or higher installed
- ✅ **MySQL 8.x** installed and running
- ✅ **Maven 3.6+** installed
- ✅ A web browser (Chrome, Firefox, Edge, etc.)

## 🔧 Installation & Setup

### 1. Clone or Download the Project

```bash
cd "c:\Users\VANI K\OneDrive\Desktop\online job portal"
```

### 2. Configure MySQL Database

Create a new MySQL database:

```sql
CREATE DATABASE job_portal_db;
```

Update database credentials in `src/main/resources/application.properties` if needed:

```properties
spring.datasource.username=root
spring.datasource.password=root
```

### 3. Build the Project

```bash
mvn clean install
```

### 4. Run the Application

```bash
mvn spring-boot:run
```

The backend server will start at: **http://localhost:8080**

### 5. Access the Frontend

Open the frontend in your browser:

```bash
# Navigate to frontend directory
cd frontend

# Open index.html in your browser
# Or use Live Server extension in VS Code
```

Access at: **http://localhost:5500** (or your local server port)

## 📁 Project Structure

```
online-job-portal/
├── src/
│   ├── main/
│   │   ├── java/com/jobportal/
│   │   │   ├── entity/          # Database entities
│   │   │   ├── repository/      # JPA repositories
│   │   │   ├── service/         # Business logic
│   │   │   ├── controller/      # REST controllers
│   │   │   ├── security/        # JWT & Security config
│   │   │   ├── dto/             # Data Transfer Objects
│   │   │   └── JobPortalApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/                    # Unit tests
├── frontend/
│   ├── css/
│   │   └── styles.css          # Global styles
│   ├── js/
│   │   ├── api.js              # API client
│   │   └── auth.js             # Authentication utilities
│   ├── index.html              # Landing page
│   ├── login.html              # Login page
│   ├── register.html           # Registration page
│   ├── user-dashboard.html     # Job seeker dashboard
│   ├── recruiter-dashboard.html # Recruiter dashboard
│   └── admin-dashboard.html    # Admin dashboard
├── pom.xml                     # Maven configuration
└── README.md
```

## 🔐 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user

### Users
- `GET /api/users/profile` - Get current user profile
- `PUT /api/users/profile` - Update profile
- `GET /api/users` - Get all users (Admin only)
- `DELETE /api/users/{id}` - Delete user (Admin only)

### Jobs
- `GET /api/jobs` - Get all active jobs (Public)
- `GET /api/jobs/{id}` - Get job details
- `GET /api/jobs/search?keyword=` - Search jobs
- `POST /api/jobs` - Create job (Recruiter/Admin)
- `PUT /api/jobs/{id}` - Update job (Recruiter/Admin)
- `DELETE /api/jobs/{id}` - Delete job (Recruiter/Admin)
- `GET /api/jobs/my-jobs` - Get recruiter's jobs

### Applications
- `POST /api/applications` - Submit application (User)
- `GET /api/applications/my` - Get user's applications
- `GET /api/applications/job/{jobId}` - Get applications for job (Recruiter)
- `PUT /api/applications/{id}/status` - Update status (Recruiter)
- `DELETE /api/applications/{id}` - Withdraw application (User)

## 🧪 Testing with Postman

1. Import the Postman collection (see `POSTMAN_COLLECTION.json`)
2. Register a new user via `/api/auth/register`
3. Login via `/api/auth/login` to get JWT token
4. Copy the token and add to Authorization header: `Bearer <token>`
5. Test other endpoints with the token

## 👥 Default User Roles

After registration, users can choose their role:
- **USER** - Job Seeker
- **RECRUITER** - Company Recruiter
- **ADMIN** - System Administrator

## 🎨 Features Highlights

### Security
- ✅ JWT-based authentication
- ✅ Role-based access control
- ✅ Password encryption with BCrypt
- ✅ CORS configuration for frontend

### Database
- ✅ Automatic table creation
- ✅ Entity relationships (One-to-Many, Many-to-One)
- ✅ Unique constraints
- ✅ Timestamps for auditing

### Frontend
- ✅ Modern, responsive design
- ✅ Gradient backgrounds
- ✅ Card-based UI
- ✅ Real-time form validation
- ✅ Dynamic content loading
- ✅ Role-based navigation

## 📝 Resume-Ready Project Description

> "Developed a Full-Stack Online Job Portal using Java, Spring Boot, Spring Security with JWT authentication, MySQL database, and RESTful APIs. Implemented role-based access control for Job Seekers, Recruiters, and Administrators. Built responsive frontend with HTML, CSS, and JavaScript featuring dynamic job search, application tracking, and real-time updates. Utilized Spring Data JPA for database operations and implemented secure authentication with BCrypt password encryption."

## 🐛 Troubleshooting

### Database Connection Issues
- Ensure MySQL is running
- Check database credentials in `application.properties`
- Verify database `job_portal_db` exists

### CORS Errors
- Ensure backend is running on port 8080
- Check CORS configuration in `SecurityConfig.java`

### JWT Token Errors
- Token expires after 24 hours
- Re-login to get a new token
- Ensure token is sent in Authorization header

## 📚 Learning Resources

This project demonstrates:
- Spring Boot REST API development
- Spring Security configuration
- JWT authentication implementation
- JPA/Hibernate ORM
- Role-based authorization
- Frontend-backend integration
- Modern web design practices

## 🤝 Contributing

This is a learning project. Feel free to:
- Fork the repository
- Add new features
- Fix bugs
- Improve documentation

## 📄 License

This project is open source and available for educational purposes.

## 👨‍💻 Author

**Fresher Java Developer**
- Built as a portfolio project
- Demonstrates full-stack development skills
- Ready for production deployment

---

### 🎯 Next Steps for Enhancement

1. Add email notifications
2. Implement file upload for resumes
3. Add advanced search filters
4. Create analytics dashboard
5. Add chat functionality
6. Implement pagination
7. Add unit and integration tests
8. Deploy to cloud (AWS, Heroku, etc.)

---

**Happy Coding! 🚀**
