# 📝 Blog Platform API

A RESTful API for a personal blogging platform built with Node.js, Express, and MongoDB. This API provides complete CRUD operations for blog posts, user authentication, and content management.

## 🚀 Features

- **User Authentication** - JWT-based authentication system
- **Blog Post Management** - Full CRUD operations for blog posts
- **Content Organization** - Tag-based categorization system
- **Security** - Rate limiting, input validation, and security headers
- **Database Integration** - MongoDB with Mongoose ODM
- **Error Handling** - Comprehensive error handling middleware
- **Testing** - Jest testing framework setup

## 🛠️ Tech Stack

- **Backend:** Node.js, Express.js
- **Database:** MongoDB Atlas (Cloud) / MongoDB (Local)
- **Authentication:** JWT (JSON Web Tokens)
- **Validation:** Express Validator
- **Security:** Helmet, bcryptjs, Rate Limiting
- **Testing:** Jest, Supertest
- **Development:** Nodemon for hot reloading

## 📁 Project Structure

```
blogplatformapi/
├── src/
│   ├── config/
│   │   └── db.js                 # Database connection configuration
│   ├── controllers/
│   │   ├── authController.js     # Authentication logic
│   │   └── postController.js     # Blog post operations
│   ├── middleware/
│   │   ├── authMiddleware.js     # JWT authentication middleware
│   │   ├── errorMiddleware.js    # Global error handling
│   │   └── validateMiddleware.js # Input validation
│   ├── models/
│   │   ├── userModel.js          # User schema
│   │   └── postModel.js          # Blog post schema
│   ├── routes/
│   │   ├── authRoutes.js         # Authentication endpoints
│   │   └── postRoutes.js         # Blog post endpoints
│   ├── services/
│   │   ├── authService.js        # Authentication business logic
│   │   └── postService.js        # Blog post business logic
│   ├── utils/
│   │   └── generateToken.js       # JWT token utilities
│   └── tests/                    # Test files
├── app.js                        # Application entry point
├── package.json                  # Dependencies and scripts
├── .env                          # Environment variables
└── README.md                     # Project documentation
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- MongoDB Atlas account or local MongoDB installation
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd blogplatformapi
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**
   ```bash
   # Copy the example environment file
   cp env.example .env
   
   # Edit .env file with your configuration
   PORT=5000
   MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/blogplatform?retryWrites=true&w=majority
   JWT_SECRET=your_super_secret_jwt_key_here
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```

5. **Start the production server**
   ```bash
   npm start
   ```

## 📚 API Endpoints

### Authentication Routes (`/api/auth`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/register` | Register a new user | No |
| POST | `/login` | Login user | No |
| GET | `/profile` | Get user profile | Yes |

### Blog Post Routes (`/api/posts`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/` | Get all blog posts | No |
| GET | `/:id` | Get single blog post | No |
| POST | `/` | Create new blog post | Yes |
| PUT | `/:id` | Update blog post | Yes |
| DELETE | `/:id` | Delete blog post | Yes |

## 🔧 Environment Variables

Create a `.env` file in the root directory with the following variables:

```env
# Server Configuration
PORT=5000

# Database Configuration
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/blogplatform?retryWrites=true&w=majority

# JWT Configuration
JWT_SECRET=your_super_secret_jwt_key_here

# Optional: Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
```

## 🧪 Testing

Run the test suite:

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm test -- --coverage
```

## 📝 API Usage Examples

### User Registration
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "john_doe",
    "email": "john@example.com",
    "password": "securepassword123"
  }'
```

### User Login
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "securepassword123"
  }'
```

### Create Blog Post
```bash
curl -X POST http://localhost:5000/api/posts \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{
    "title": "My First Blog Post",
    "content": "This is the content of my blog post...",
    "tags": ["javascript", "nodejs", "api"]
  }'
```

### Get All Blog Posts
```bash
curl -X GET http://localhost:5000/api/posts
```

## 🔒 Security Features

- **JWT Authentication** - Secure token-based authentication
- **Password Hashing** - bcryptjs for password security
- **Rate Limiting** - Prevents API abuse
- **Input Validation** - Express Validator for data validation
- **Security Headers** - Helmet for security headers
- **CORS** - Cross-Origin Resource Sharing configuration

## 🚀 Deployment

### MongoDB Atlas Setup
1. Create a MongoDB Atlas account
2. Create a new cluster
3. Get your connection string
4. Update `MONGODB_URI` in your `.env` file

### Environment Variables for Production
```env
NODE_ENV=production
PORT=5000
MONGODB_URI=your_production_mongodb_uri
JWT_SECRET=your_production_jwt_secret
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🐛 Troubleshooting

### Common Issues

1. **MongoDB Connection Error**
   - Ensure MongoDB Atlas cluster is running
   - Check your connection string format
   - Verify network access settings

2. **JWT Token Issues**
   - Ensure JWT_SECRET is set in environment variables
   - Check token expiration time
   - Verify token format in Authorization header

3. **Port Already in Use**
   - Change PORT in .env file
   - Kill existing processes on the port

## 📞 Support

If you encounter any issues or have questions:

1. Check the [Issues](https://github.com/yourusername/blogplatformapi/issues) page
2. Create a new issue with detailed description
3. Include error logs and environment details

## 🎯 Future Enhancements

- [ ] Comment system for blog posts
- [ ] Image upload functionality
- [ ] Search and filtering capabilities
- [ ] Email notifications
- [ ] Admin dashboard
- [ ] API documentation with Swagger
- [ ] Caching with Redis
- [ ] Docker containerization

---

**Happy Coding! 🚀**