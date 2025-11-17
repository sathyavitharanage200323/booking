# Community Board - MVC Architecture

A modern web application built with MVC (Model-View-Controller) architecture, featuring a React frontend and Node.js/Express backend with MongoDB.

## 📁 Project Structure

```
Booking/
├── web-frontend/          # React Frontend (View Layer)
│   ├── src/
│   │   ├── components/    # Reusable UI components
│   │   ├── pages/         # Page components (Views)
│   │   ├── services/      # API service layer
│   │   ├── contexts/      # React Context providers
│   │   ├── utils/         # Utility functions
│   │   └── styles/        # CSS and styling files
│   ├── public/            # Static assets
│   └── package.json       # Frontend dependencies
│
├── web-backend/           # Node.js Backend (Model & Controller Layer)
│   ├── models/            # Data models (MongoDB schemas)
│   │   └── Post.js        # Post model with validation
│   ├── controllers/       # Business logic controllers
│   │   └── PostController.js # Post CRUD operations
│   ├── routes/           # API route definitions
│   │   ├── index.js       # Main router
│   │   └── posts.js       # Post-specific routes
│   ├── middleware/        # Custom middleware functions
│   │   └── index.js       # CORS, logging, error handling
│   ├── config/           # Configuration files
│   │   └── database.js   # MongoDB connection config
│   ├── public/           # Static file serving
│   ├── server.js         # Main server file
│   ├── package.json      # Backend dependencies
│   └── .env              # Environment variables
│
└── README.md             # This file

## ✅ Recent Fixes Applied

1. **Environment Configuration**: Added `.env` files for both frontend and backend with proper configuration
2. **Database Connection**: Updated backend to use MongoDB Atlas instead of requiring local MongoDB installation
3. **Instructions**: Added detailed instructions for installation and running the application

## 🚀 Getting Started

### Prerequisites
- Node.js (v16+)
- Git

**Note**: MongoDB installation is NOT required as we're using MongoDB Atlas (cloud database)

### Installation Steps

1. **Install Node.js**:
   - Download and install Node.js (version 16 or higher) from [nodejs.org](https://nodejs.org/)
   - This will also install npm (Node Package Manager)
   - Restart your terminal/command prompt after installation

2. **Verify Installation**:
   ```bash
   node --version
   npm --version
   ```

3. **Install Backend Dependencies**:
   ```bash
   cd web-backend
   npm install
   ```

4. **Install Frontend Dependencies**:
   ```bash
   cd web-frontend
   npm install
   ```

### Running the Application

1. **Start the Backend Server**:
   In the `web-backend` directory:
   ```bash
   npm start
   ```
   Or for development with auto-restart:
   ```bash
   npm run dev
   ```

2. **Start the Frontend Server**:
   In the `web-frontend` directory:
   ```bash
   npm run dev
   ```

### Access the Applications

- Backend API: http://localhost:4000
- Frontend Application: http://localhost:5173

## 🏗️ MVC Architecture Overview

### **Model Layer** (`web-backend/models/`)
- **Post.js**: MongoDB schema with Mongoose
- Defines data structure, validation rules, and database operations
- Includes virtual properties and instance methods
- Handles data persistence and retrieval

### **View Layer** (`web-frontend/src/`)
- **Pages**: React components representing different views
- **Components**: Reusable UI components
- **Services**: API communication layer
- **Contexts**: State management for global data

### **Controller Layer** (`web-backend/controllers/`)
- **PostController.js**: Handles HTTP requests and business logic
- Processes user input, validates data, and coordinates with models
- Returns appropriate HTTP responses
- Implements CRUD operations and business rules

## 📡 API Endpoints

### Posts API (`/api/posts`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/posts` | Get all posts |
| GET | `/api/posts/stats` | Get post statistics |
| GET | `/api/posts/author/:author` | Get posts by author |
| GET | `/api/posts/:id` | Get single post |
| POST | `/api/posts` | Create new post |
| PUT | `/api/posts/:id` | Update post |
| DELETE | `/api/posts/:id` | Delete post |

### System API

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/health` | Health check |
| GET | `/api` | API information |

## 🗄️ Database Schema

### Post Model
```javascript
{
  type: String,        // 'text' or 'image'
  content: String,     // Post content (text or base64 image)
  author: String,      // Author name
  timestamp: Date,     // Creation/update timestamp
  position: {          // Position on board
    x: Number,
    y: Number
  }
}
```

## 🔧 Features

### Backend Features
- **MVC Architecture**: Clean separation of concerns
- **MongoDB Integration**: Mongoose ODM with validation
- **RESTful API**: Standard HTTP methods and status codes
- **Error Handling**: Comprehensive error management
- **CORS Support**: Cross-origin resource sharing
- **Rate Limiting**: Request throttling protection
- **Logging**: Request/response logging with Morgan
- **Health Checks**: System monitoring endpoints

### Frontend Features
- **React Components**: Modular UI components
- **Context API**: Global state management
- **API Integration**: RESTful API communication
- **Error Handling**: Graceful error management
- **Responsive Design**: Mobile-friendly interface
- **Real-time Updates**: Dynamic content updates

## 🛡️ Security Features

- **Input Validation**: Server-side data validation
- **CORS Protection**: Controlled cross-origin access
- **Rate Limiting**: Prevents abuse and DoS attacks
- **Error Sanitization**: Safe error messages
- **MongoDB Injection Protection**: Mongoose ODM security

## 📊 Monitoring & Logging

- **Health Checks**: `/api/health` endpoint
- **Request Logging**: Morgan middleware
- **Error Tracking**: Comprehensive error logging
- **Performance Monitoring**: Request timing and metrics

## 🔄 Development Workflow

1. **Backend Development**: Modify models, controllers, or routes
2. **Frontend Development**: Update components, pages, or services
3. **API Testing**: Use curl, Postman, or frontend integration
4. **Database Management**: MongoDB Atlas web interface

## 📝 Environment Variables

### Backend (.env)
```
PORT=4000
NODE_ENV=development
MONGODB_URI=mongodb+srv://admin:root@cluster0.zhgptcl.mongodb.net/community-board
CORS_ORIGIN=http://localhost:5173
```

### Frontend (.env)
```
VITE_API_URL=http://localhost:4000/api
```

## 🚀 Deployment

### Backend Deployment
1. Set production environment variables
2. Use PM2 or similar process manager
3. Configure reverse proxy (Nginx)
4. Set up SSL certificates

### Frontend Deployment
1. Build production bundle: `npm run build`
2. Deploy to static hosting (Vercel, Netlify)
3. Configure environment variables
4. Set up CDN for assets

## 📚 Additional Resources

- [Express.js Documentation](https://expressjs.com/)
- [Mongoose Documentation](https://mongoosejs.com/)
- [React Documentation](https://reactjs.org/)
- [MongoDB Atlas](https://www.mongodb.com/atlas)

## 🤝 Contributing

1. Fork the repository
2. Create feature branch: `git checkout -b feature-name`
3. Commit changes: `git commit -m 'Add feature'`
4. Push to branch: `git push origin feature-name`
5. Submit pull request

## 📄 License

This project is licensed under the MIT License.

---

**Built with ❤️ using MVC Architecture**"# booking" 
