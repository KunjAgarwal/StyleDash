# Kapda - Fashion E-commerce Platform

A fully functional e-commerce web application built with modern technologies, featuring a complete workflow from user registration to order delivery with vendor management and feedback systems.

## 🚀 Features

### User Journey
- **Authentication**: JWT-based signup/login with email verification
- **Location Services**: Delivery location management
- **Product Browsing**: Category-based product discovery
- **Special Use Cases**: Quick selection for specific occasions
  - Date Night
  - Wardrobe Malfunction
  - Quick Meeting
  - Casual
  - Bachelor
- **Wishlist & Cart**: Save items and manage shopping cart
- **Checkout & Payment**: Stripe integration with retry functionality
- **Order Tracking**: Real-time order status updates

### Vendor & Inventory System
- **Vendor Dashboard**: Inventory management and order tracking
- **Inventory Sync**: Automated stock updates
- **Order Management**: Pack, ship, and deliver tracking
- **Analytics**: Sales and performance metrics

### Feedback & Incentives
- **Rating System**: Multi-criteria product and vendor ratings
- **Review System**: Detailed feedback with images
- **Incentive Program**: Automatic rewards for high ratings
- **Vendor Responses**: Two-way communication system

## 🛠️ Tech Stack

### Frontend
- **Next.js 14** - React framework with App Router
- **TypeScript** - Type-safe development
- **TailwindCSS** - Utility-first CSS framework
- **React Context** - State management
- **Axios** - HTTP client
- **React Hot Toast** - Notifications
- **Heroicons** - Icon library

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication
- **Stripe** - Payment processing
- **Bcrypt** - Password hashing
- **Express Validator** - Input validation

### DevOps
- **Docker** - Containerization
- **Docker Compose** - Multi-container orchestration
- **MongoDB** - Database container
- **Redis** - Caching (optional)

## 📁 Project Structure

```
kapda/
├── backend/                 # Backend API
│   ├── models/             # Database models
│   ├── routes/             # API routes
│   ├── middleware/         # Custom middleware
│   ├── scripts/            # Utility scripts
│   └── server.js           # Entry point
├── frontend/               # Frontend application
│   ├── app/                # Next.js app directory
│   ├── components/         # React components
│   ├── contexts/           # React contexts
│   └── public/             # Static assets
├── docker-compose.yml      # Docker orchestration
├── Dockerfile              # Production build
└── README.md              # This file
```

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ 
- MongoDB 7.0+
- Docker & Docker Compose (optional)
- Stripe account (for payments)

### Option 1: Local Development

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd kapda
   ```

2. **Install dependencies**
   ```bash
   npm run install-all
   ```

3. **Set up environment variables**
   
   Create `backend/.env`:
   ```env
   NODE_ENV=development
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/kapda-ecommerce
   JWT_SECRET=your_jwt_secret_key_here
   STRIPE_SECRET_KEY=sk_test_your_stripe_secret_key_here
   STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key_here
   FRONTEND_URL=http://localhost:3000
   ```

   Create `frontend/.env.local`:
   ```env
   NEXT_PUBLIC_API_URL=http://localhost:5000/api
   NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key_here
   ```

4. **Start MongoDB**
   ```bash
   # Using MongoDB locally
   mongod
   
   # Or using Docker
   docker run -d -p 27017:27017 --name mongodb mongo:7.0
   ```

5. **Seed the database**
   ```bash
   cd backend
   npm run seed
   ```

6. **Start the development servers**
   ```bash
   # From root directory
   npm run dev
   
   # Or start individually
   npm run server  # Backend on :5000
   npm run client  # Frontend on :3000
   ```

### Option 2: Docker Development

1. **Clone and setup**
   ```bash
   git clone <repository-url>
   cd kapda
   ```

2. **Configure environment**
   ```bash
   cp backend/env.example backend/.env
   cp frontend/.env.example frontend/.env.local
   # Edit the .env files with your configuration
   ```

3. **Start with Docker Compose**
   ```bash
   docker-compose up -d
   ```

4. **Seed the database**
   ```bash
   docker-compose exec backend npm run seed
   ```

5. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000
   - MongoDB: localhost:27017

## 🔧 Configuration

### Environment Variables

#### Backend (.env)
```env
NODE_ENV=development|production
PORT=5000
MONGODB_URI=mongodb://localhost:27017/kapda-ecommerce
JWT_SECRET=your_secure_jwt_secret
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLISHABLE_KEY=pk_test_...
FRONTEND_URL=http://localhost:3000
```

#### Frontend (.env.local)
```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
```

### Stripe Setup
1. Create a Stripe account at https://stripe.com
2. Get your API keys from the dashboard
3. Add them to your environment variables
4. For webhooks, use: `http://localhost:5000/api/payments/webhook`

## 📊 Database Schema

### Key Models
- **User**: Authentication, profile, preferences
- **Product**: Items with inventory, ratings, special use cases
- **Category**: Hierarchical product categorization
- **Vendor**: Business information, inventory management
- **Cart**: Shopping cart with items and totals
- **Wishlist**: Saved items for later purchase
- **Order**: Complete order lifecycle tracking
- **Feedback**: Ratings, reviews, and vendor responses

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user
- `PUT /api/auth/profile` - Update profile
- `PUT /api/auth/delivery-location` - Update location

### Products
- `GET /api/products` - List products with filters
- `GET /api/products/:id` - Get product details
- `GET /api/products/featured` - Featured products
- `GET /api/products/special-use-cases/:useCase` - Products by use case

### Cart & Wishlist
- `GET /api/cart` - Get user's cart
- `POST /api/cart/add` - Add item to cart
- `PUT /api/cart/update/:itemId` - Update cart item
- `DELETE /api/cart/remove/:itemId` - Remove from cart

### Orders & Payments
- `POST /api/payments/create-payment-intent` - Create Stripe payment
- `POST /api/payments/confirm-payment` - Confirm payment
- `GET /api/orders` - User's orders
- `GET /api/orders/tracking/:orderNumber` - Track order

## 🧪 Testing

### Test Credentials
After seeding the database:
- **Admin**: admin@kapda.com / admin123
- **User**: user@kapda.com / user123

### Sample Data
The seed script creates:
- 5 categories with subcategories
- 3 verified vendors
- 6 sample products
- 2 test users

## 🚀 Deployment

### Production Build
```bash
# Build frontend
cd frontend
npm run build

# Start production server
cd backend
npm start
```

### Docker Production
```bash
# Build and run with Docker Compose
docker-compose -f docker-compose.prod.yml up -d
```

### Environment Setup
1. Set `NODE_ENV=production`
2. Use production MongoDB URI
3. Configure production Stripe keys
4. Set secure JWT secret
5. Configure domain URLs

## 🔒 Security Features

- JWT-based authentication
- Password hashing with bcrypt
- Input validation and sanitization
- Rate limiting
- CORS configuration
- Helmet security headers
- Environment variable protection

## 📱 Responsive Design

The application is fully responsive and works on:
- Desktop (1200px+)
- Tablet (768px - 1199px)
- Mobile (320px - 767px)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

For support and questions:
- Create an issue in the repository
- Check the documentation
- Review the API endpoints

## 🎯 Roadmap

- [ ] Advanced search with filters
- [ ] Real-time notifications
- [ ] Mobile app (React Native)
- [ ] Advanced analytics dashboard
- [ ] Multi-language support
- [ ] Social media integration
- [ ] Advanced recommendation engine

---

**Happy Shopping with Kapda! 🛍️**
