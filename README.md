# Auto Service - Local Auto Booking Platform

A comprehensive auto booking platform built with React Native Expo (Frontend) and Node.js/Express (Backend). The platform supports three user roles: Users (customers), Drivers, and Admin.

## Features

### User Features
- 📱 User registration and login
- 🗺️ Book auto rides with real-time location
- 📍 Track rides in real-time
- 💳 Multiple payment options (Cash, Card, UPI)
- ⭐ Rate and review drivers
- 📜 View booking history

### Driver Features
- 🚗 Driver registration with document verification
- 🔄 Online/Offline status toggle
- 📱 Receive and accept ride requests
- 💰 Track earnings and ride history
- ⭐ View ratings and reviews
- 📊 Earnings dashboard

### Admin Features
- 👥 Manage users and drivers
- ✅ Approve/reject driver registrations
- 🚕 Assign drivers to bookings manually
- 💵 Monitor all payments and transactions
- 📊 Dashboard with comprehensive statistics
- 🔐 Superior access to all platform features

## Technology Stack

### Frontend
- React Native with Expo
- React Navigation
- React Native Paper (UI Library)
- Socket.io Client (Real-time updates)
- Axios (API requests)
- Formik & Yup (Form handling & validation)
- Stripe React Native (Payment processing)
- React Native Maps (Location services)
- Zustand (State management)

### Backend
- Node.js & Express.js
- MongoDB with Mongoose
- JWT Authentication
- Socket.io (Real-time communication)
- Stripe (Payment gateway)
- Bcrypt (Password hashing)
- Express Validator

## Project Structure

```
Auto service/
├── backend/
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── bookingController.js
│   │   ├── driverController.js
│   │   ├── adminController.js
│   │   └── paymentController.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Driver.js
│   │   ├── Booking.js
│   │   └── Payment.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── bookingRoutes.js
│   │   ├── driverRoutes.js
│   │   ├── adminRoutes.js
│   │   ├── userRoutes.js
│   │   └── paymentRoutes.js
│   ├── middleware/
│   │   └── auth.js
│   ├── server.js
│   ├── package.json
│   └── .env.example
│
└── frontend/
    ├── src/
    │   ├── screens/
    │   │   ├── auth/
    │   │   │   ├── LoginScreen.js
    │   │   │   └── RegisterScreen.js
    │   │   ├── user/
    │   │   │   ├── HomeScreen.js
    │   │   │   ├── BookRideScreen.js
    │   │   │   ├── TrackRideScreen.js
    │   │   │   ├── BookingHistoryScreen.js
    │   │   │   └── ProfileScreen.js
    │   │   ├── driver/
    │   │   │   ├── HomeScreen.js
    │   │   │   ├── RideRequestsScreen.js
    │   │   │   ├── EarningsScreen.js
    │   │   │   └── ProfileScreen.js
    │   │   └── admin/
    │   │       ├── DashboardScreen.js
    │   │       ├── ManageUsersScreen.js
    │   │       ├── ManageDriversScreen.js
    │   │       ├── ManageBookingsScreen.js
    │   │       └── PaymentsScreen.js
    │   ├── navigation/
    │   │   └── AppNavigator.js
    │   ├── services/
    │   │   ├── api.js
    │   │   └── apiService.js
    │   ├── context/
    │   │   └── AuthContext.js
    │   └── config/
    │       └── constants.js
    ├── App.js
    ├── app.json
    ├── package.json
    └── babel.config.js
```

## Installation & Setup

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (local or cloud)
- Expo CLI (`npm install -g expo-cli`)
- Android Studio / Xcode (for mobile testing)

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file from `.env.example`:
```bash
cp .env.example .env
```

4. Update `.env` with your configuration:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/auto-service
JWT_SECRET=your_secret_key_here
STRIPE_SECRET_KEY=your_stripe_secret_key
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_password
```

5. Start MongoDB service:
```bash
# Windows
net start MongoDB

# macOS/Linux
sudo systemctl start mongod
```

6. Run the backend server:
```bash
# Development mode with auto-restart
npm run dev

# Production mode
npm start
```

The backend will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Update API URLs in `src/config/constants.js`:
```javascript
export const API_URL = 'http://YOUR_LOCAL_IP:5000/api';
export const SOCKET_URL = 'http://YOUR_LOCAL_IP:5000';
```

4. Add your Google Maps API key in:
   - `app.json` (Android config)
   - `src/config/constants.js`

5. Add your Stripe publishable key in:
   - `App.js`
   - `src/config/constants.js`

6. Start Expo development server:
```bash
npm start
```

7. Run on device/emulator:
```bash
# For Android
npm run android

# For iOS
npm run ios
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user
- `POST /api/auth/logout` - Logout

### Bookings
- `POST /api/bookings` - Create booking
- `GET /api/bookings/my-bookings` - Get user bookings
- `GET /api/bookings/:id` - Get booking details
- `PUT /api/bookings/:id/cancel` - Cancel booking
- `PUT /api/bookings/:id/rate` - Rate booking

### Driver
- `GET /api/drivers/profile` - Get driver profile
- `PUT /api/drivers/profile` - Update driver profile
- `PUT /api/drivers/location` - Update driver location
- `PUT /api/drivers/status` - Update online/offline status
- `GET /api/drivers/ride-requests` - Get available ride requests
- `PUT /api/drivers/accept-ride/:bookingId` - Accept ride
- `PUT /api/drivers/complete-ride/:bookingId` - Complete ride
- `GET /api/drivers/earnings` - Get earnings

### Admin
- `GET /api/admin/dashboard` - Get dashboard statistics
- `GET /api/admin/users` - Get all users
- `GET /api/admin/drivers/pending` - Get pending driver approvals
- `PUT /api/admin/drivers/:id/approve` - Approve driver
- `PUT /api/admin/drivers/:id/reject` - Reject driver
- `GET /api/admin/bookings` - Get all bookings
- `PUT /api/admin/bookings/:id/assign` - Assign driver to booking
- `PUT /api/admin/users/:id/deactivate` - Deactivate user
- `GET /api/admin/payments` - Get all payments

### Payments
- `POST /api/payments/create-intent` - Create payment intent
- `POST /api/payments/confirm` - Confirm payment
- `POST /api/payments/cash` - Process cash payment
- `GET /api/payments/history` - Get payment history
- `POST /api/payments/:id/refund` - Refund payment

## User Roles & Permissions

### User
- Can book rides
- View booking history
- Make payments
- Rate drivers

### Driver
- Needs admin approval
- Can accept/complete rides
- View earnings
- Update online/offline status

### Admin
- Full platform access
- Approve/reject drivers
- Manually assign drivers
- View all transactions
- Manage users and drivers

## Real-time Features

The platform uses Socket.io for real-time updates:
- New ride requests notification to drivers
- Driver assignment notification to users
- Live driver location tracking
- Ride status updates

## Payment Integration

Supports multiple payment methods:
- **Cash**: Recorded after ride completion
- **Card**: Stripe integration
- **UPI**: Through Stripe
- **Wallet**: Future implementation

Platform fee: 15% commission on each ride

## Security Features

- JWT-based authentication
- Password hashing with bcrypt
- Role-based access control
- Protected API routes
- Input validation
- Environment variable configuration

## Testing

### Create Test Admin User

Run this in MongoDB shell:
```javascript
use auto-service
db.users.insertOne({
  name: "Admin User",
  email: "admin@autoservice.com",
  phone: "1234567890",
  password: "$2a$10$hash_here", // Use bcrypt to hash "Admin@123"
  role: "admin",
  isActive: true,
  isVerified: true,
  createdAt: new Date()
})
```

### Test Credentials

After registration, you can test with:
- **User**: Register through app as "user" role
- **Driver**: Register through app as "driver" role (needs admin approval)
- **Admin**: Use the credentials created above

## Deployment

### Backend Deployment (Heroku/Railway/Render)

1. Set environment variables in your platform
2. Ensure MongoDB Atlas is configured
3. Deploy using Git

### Frontend Deployment (Expo)

1. Build for production:
```bash
expo build:android
expo build:ios
```

2. Publish to Expo:
```bash
expo publish
```

3. Or build standalone apps for app stores

## Troubleshooting

### Common Issues

1. **MongoDB Connection Error**
   - Ensure MongoDB is running
   - Check connection string in `.env`

2. **Maps Not Loading**
   - Verify Google Maps API key
   - Enable required APIs in Google Cloud Console

3. **Socket Connection Failed**
   - Check SOCKET_URL in constants
   - Ensure backend is running

4. **Payment Issues**
   - Verify Stripe keys
   - Check Stripe dashboard for errors

## Future Enhancements

- 🌐 Multi-language support
- 📱 Push notifications
- 💬 In-app chat
- 📍 Saved addresses
- 🎫 Promo codes & discounts
- 📊 Advanced analytics
- 🚗 Multiple vehicle types
- 📅 Scheduled rides

## Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is licensed under the MIT License.

## Support

For support, email support@autoservice.com or raise an issue in the repository.
