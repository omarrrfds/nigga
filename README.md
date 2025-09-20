# AutoSpark - Automotive Marketplace

A complete automotive marketplace with both frontend and backend, featuring MongoDB integration, user authentication, and live auction capabilities.

## 🚗 Features

### Frontend
- **Modern React-like SPA** built with vanilla JavaScript
- **Responsive design** with Tailwind CSS
- **Dark/Light theme** toggle
- **Real-time UI updates**
- **Shopping cart** functionality
- **User authentication** with JWT
- **Product galleries** with image modals
- **Auction system** with live badges
- **Mobile-optimized** navigation

### Backend
- **RESTful API** with Express.js
- **MongoDB integration** with Mongoose
- **JWT Authentication** with secure cookies
- **Role-based authorization** (User, Seller, Admin)
- **Input validation** with express-validator
- **Rate limiting** and security middleware
- **File upload** support
- **Comprehensive error handling**

## 🛠️ Quick Start

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- Modern web browser

### Installation

1. **Clone/Download** the project files
2. **Backend Setup:**
   ```bash
   cd backend
   npm install

   # Copy environment file and update with your MongoDB credentials
   cp .env.example .env
   # Edit .env file with your MONGODB_URI

   # Start the backend server
   npm run dev
   ```

3. **Frontend Setup:**
   ```bash
   cd frontend
   # Simply open index.html in your browser
   # Or use a local server:
   python -m http.server 8080
   # OR
   npx serve .
   ```

4. **Access the application:**
   - Frontend: http://localhost:8080
   - Backend API: http://localhost:5000
   - API Health: http://localhost:5000/health

## 📁 Project Structure

```
automotive-marketplace/
├── frontend/
│   ├── index.html          # Main HTML file
│   ├── index.css           # Styles and animations
│   └── index.js            # Frontend JavaScript logic
├── backend/
│   ├── app.js              # Express app configuration
│   ├── server.js           # Server startup
│   ├── config/
│   │   └── mongodb.js      # MongoDB connection
│   ├── controllers/
│   │   ├── authController.js    # Authentication logic
│   │   └── productController.js # Product management
│   ├── middleware/
│   │   ├── auth.js         # JWT verification
│   │   ├── errorHandler.js # Error handling
│   │   └── validation.js   # Input validation
│   ├── models/
│   │   ├── User.js         # User schema
│   │   └── Product.js      # Product schema
│   ├── routes/
│   │   ├── auth.js         # Authentication routes
│   │   └── products.js     # Product routes
│   ├── utils/
│   │   └── errorResponse.js # Custom error class
│   ├── package.json        # Dependencies
│   └── .env                # Environment variables
└── README.md               # This file
```

## 🔧 Configuration

### Environment Variables (.env)
```
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/automotive_marketplace
JWT_SECRET=your_secret_key_here
JWT_EXPIRE=30d
```

### MongoDB Setup
1. Create a MongoDB Atlas account or use local MongoDB
2. Create a database named `automotive_marketplace`
3. Update the `MONGODB_URI` in your `.env` file
4. The application will automatically create collections

## 🎯 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `GET /api/auth/profile` - Get user profile
- `PUT /api/auth/profile` - Update user profile

### Products
- `GET /api/products` - Get all products
- `GET /api/products/:id` - Get single product
- `POST /api/products` - Create product (Protected)
- `PUT /api/products/:id` - Update product (Protected)
- `DELETE /api/products/:id` - Delete product (Protected)
- `POST /api/products/:id/like` - Like/unlike product (Protected)

## 🎨 Features Overview

### User Management
- **Registration/Login** with email validation
- **JWT tokens** for secure authentication
- **Profile management** with avatar support
- **Role-based permissions** (User, Seller, Admin)

### Product Management
- **Add products** with detailed specifications
- **Car-specific fields** (model, year, engine, mileage)
- **Image galleries** with multiple photos
- **Category filtering** (Cars, Steering Wheels, Wheels, Accessories)
- **Advanced search** with price and condition filters

### Auction System
- **Enable auctions** on any product
- **Live auction badges** and timers
- **Bid tracking** (ready for implementation)
- **Auction status indicators**

### UI/UX Features
- **Responsive design** for all devices
- **Dark/Light theme** with smooth transitions
- **Loading states** and error handling
- **Shopping cart** with persistent storage
- **Wishlist/Favorites** functionality

## 🔒 Security Features

- **JWT Authentication** with secure cookies
- **Password hashing** with bcrypt
- **Rate limiting** to prevent abuse
- **Input validation** and sanitization
- **CORS** configuration
- **Security headers** with Helmet
- **Error handling** without sensitive data exposure

## 🚀 Deployment

### Backend (Node.js)
- Deploy to Heroku, Vercel, or any Node.js hosting
- Set environment variables
- Ensure MongoDB connection string is correct

### Frontend (Static)
- Deploy to Netlify, Vercel, GitHub Pages, or any static hosting
- Update API_BASE_URL in index.js to your backend URL

## 📝 Usage

1. **Register** a new account or login
2. **Browse** products by category or search
3. **Add products** to your cart or favorites
4. **List your own products** for sale
5. **Enable auctions** for competitive selling
6. **Manage your profile** and view your products

## 🔧 Development

### Adding New Features
- **Backend**: Add routes, controllers, and models in respective folders
- **Frontend**: Extend the SPA by adding new templates and handlers
- **Database**: Modify schemas in the models folder

### Testing
```bash
cd backend
npm test
```

## 📞 Support

For issues or questions:
1. Check the browser console for frontend errors
2. Check the server logs for backend errors
3. Verify MongoDB connection and credentials
4. Ensure all dependencies are installed

## 📄 License

MIT License - Feel free to use this project for learning or commercial purposes.

---

**Happy Coding! 🚗💨**
