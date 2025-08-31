# User Management API

A robust RESTful API built with Spring Boot for managing user accounts with JWT-based authentication and authorization. This application provides comprehensive user management functionality including registration, authentication, and CRUD operations.

## 🚀 Features

- **User Authentication**: Secure login and registration with JWT tokens
- **User Management**: Complete CRUD operations for user accounts
- **Security**: JWT-based authentication and authorization
- **Database Integration**: PostgreSQL database with JPA/Hibernate
- **API Documentation**: Interactive Swagger/OpenAPI documentation
- **Password Encryption**: Secure password hashing
- **Validation**: Input validation for all endpoints
- **CORS Support**: Cross-origin resource sharing enabled

## 🛠️ Technology Stack

- **Framework**: Spring Boot 3.4.4
- **Language**: Java 21
- **Database**: PostgreSQL
- **Security**: Spring Security with JWT
- **ORM**: Spring Data JPA with Hibernate
- **Documentation**: SpringDoc OpenAPI (Swagger)
- **Build Tool**: Maven
- **Additional Libraries**:
  - Lombok for reducing boilerplate code
  - Auth0 Java JWT for token handling
  - Spring Boot DevTools for development

## 📋 Prerequisites

Before running this application, make sure you have:

- Java 21 or higher installed
- PostgreSQL database server running
- Maven 3.6+ installed
- Git for version control


### 1. Database Setup
Create a PostgreSQL database:
```sql
CREATE DATABASE user_management;
```

### 3. Configuration
Update the database configuration in `src/main/resources/application.properties`:
```properties
# Database configuration
spring.datasource.url=jdbc:postgresql://localhost:5432/user_management
spring.datasource.username=postgres
spring.datasource.password=your_password

# JWT Configuration (recommended to use environment variable in production)
app.jwt.secret=YourJWTSecretKeyHereMakeSureThisIsLongEnoughForProduction
```

**Security Note**: For production environments, use environment variables:
```bash
export DATABASE_PASSWORD=your_secure_password
export JWT_SECRET=your_super_secure_jwt_secret_key
```

### 4. Build and Run
```bash
# Build the project
mvn clean install

# Run the application
mvn spring-boot:run
```

The application will start on `http://localhost:8080`

## 📚 API Documentation

### Interactive Documentation
Once the application is running, access the interactive API documentation at:
- **Swagger UI**: http://localhost:8080/swagger-ui.html
- **OpenAPI JSON**: http://localhost:8080/api-docs

### Authentication Endpoints

#### Register New User
```http
POST /api/auth/signup
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "password": "securePassword123"
}
```

#### Login User
```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "john.doe@example.com",
  "password": "securePassword123"
}
```

**Response**:
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "id": 1,
  "username": "john.doe@example.com",
  "email": "john.doe@example.com"
}
```

### User Management Endpoints
All user management endpoints require authentication. Include the JWT token in the Authorization header:
```http
Authorization: Bearer your_jwt_token_here
```

#### Get All Users
```http
GET /api/users
Authorization: Bearer your_jwt_token_here
```

#### Get User by ID
```http
GET /api/users/{id}
Authorization: Bearer your_jwt_token_here
```

#### Update User
```http
PUT /api/users/{id}
Content-Type: application/json
Authorization: Bearer your_jwt_token_here

{
  "name": "Updated Name",
  "email": "updated.email@example.com"
}
```

#### Delete User
```http
DELETE /api/users/{id}
Authorization: Bearer your_jwt_token_here
```

## 🔐 Authentication Flow

1. **Register**: Create a new user account using `/api/auth/signup`
2. **Login**: Authenticate with `/api/auth/login` to receive a JWT token
3. **Access Protected Endpoints**: Include the JWT token in the Authorization header for all user management operations

## 🗃️ Database Schema

### Users Table
| Field | Type | Constraints |
|-------|------|-------------|
| id | BIGINT | Primary Key, Auto Increment |
| name | VARCHAR(50) | Not Null |
| email | VARCHAR(50) | Not Null, Unique |
| password | VARCHAR(120) | Not Null (Encrypted) |
| created_at | TIMESTAMP | Auto-generated |
| updated_at | TIMESTAMP | Auto-updated |

## 🧪 Testing the API

### Using cURL

1. **Register a user**:
```bash
curl -X POST http://localhost:8080/api/auth/signup \
-H "Content-Type: application/json" \
-d '{
  "name": "Test User",
  "email": "test@example.com",
  "password": "password123"
}'
```

2. **Login and get token**:
```bash
curl -X POST http://localhost:8080/api/auth/login \
-H "Content-Type: application/json" \
-d '{
  "email": "test@example.com",
  "password": "password123"
}'
```

3. **Get all users** (replace `YOUR_JWT_TOKEN` with actual token):
```bash
curl -X GET http://localhost:8080/api/users \
-H "Authorization: Bearer YOUR_JWT_TOKEN"
```

### Using Swagger UI
1. Navigate to http://localhost:8080/swagger-ui.html
2. Use the `/api/auth/login` endpoint to get a JWT token
3. Click the "Authorize" button and enter: `Bearer your_jwt_token_here`
4. Test all endpoints interactively

## 🏗️ Project Structure

```
src/
├── main/
│   ├── java/com/nathan/usermanagementapi/
│   │   ├── config/          # Configuration classes
│   │   ├── controller/      # REST controllers
│   │   ├── dto/            # Data Transfer Objects
│   │   ├── exception/      # Custom exceptions
│   │   ├── model/          # JPA entities
│   │   ├── repository/     # Data repositories
│   │   ├── security/       # Security configuration
│   │   └── service/        # Business logic services
│   └── resources/
│       └── application.properties  # Application configuration
└── test/                   # Test classes
```

## 🔧 Configuration Options

### JWT Configuration
- `app.jwt.secret`: Secret key for JWT token signing
- `app.jwt.expiration`: Token expiration time in milliseconds (default: 24 hours)

### Database Configuration
- `spring.datasource.url`: PostgreSQL database URL
- `spring.datasource.username`: Database username
- `spring.datasource.password`: Database password

### Swagger Configuration
- `springdoc.swagger-ui.path`: Swagger UI path (default: /swagger-ui.html)
- `springdoc.api-docs.path`: OpenAPI docs path (default: /api-docs)

## 🚨 Security Considerations

1. **JWT Secret**: Use a strong, unique secret key for production
2. **Password Security**: Passwords are encrypted using Spring Security's BCrypt
3. **Environment Variables**: Store sensitive configuration in environment variables
4. **HTTPS**: Use HTTPS in production environments
5. **Token Expiration**: Configure appropriate token expiration times

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👨‍💻 Author

**Nkenmoue MBoutchouang Stella Duchelle**
- Email: duchellemboutchouang@gmail.com




## 📈 Future Enhancements

- [ ] Role-based access control (RBAC)
- [ ] Password reset functionality
- [ ] Email verification
- [ ] User profile pictures
- [ ] Audit logging
- [ ] Rate limiting
- [ ] Caching with Redis
- [ ] Unit and integration tests

---

**Happy Coding! 🎉**
