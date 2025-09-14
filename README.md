# Vehicle Sales Aggregator

A comprehensive MERN stack application for aggregating and managing vehicle sales listings. This application serves as a platform for buyers, sellers, and dealers to interact with vehicle listings.

## Features

### For Buyers
- Search and filter vehicles by make, model, year, price, location, and more
- View detailed vehicle information with high-quality images
- Save favorite vehicles and receive notifications
- Compare vehicles side-by-side
- Contact sellers directly

### For Sellers/Dealers
- Create and manage vehicle listings
- Upload multiple images for each vehicle
- Track listing performance and views
- Manage inquiries from potential buyers
- Role-based access control

### For Administrators
- User management and moderation
- Content management
- Analytics and reporting
- System monitoring

## Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web application framework
- **MongoDB** - Database
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication
- **bcrypt** - Password hashing
- **Multer** - File upload handling
- **Helmet** - Security middleware
- **Express Rate Limit** - Rate limiting

### Frontend
- **React 18+** - UI framework
- **TypeScript** - Type safety
- **Material-UI** - Component library
- **React Router** - Client-side routing
- **React Query** - Data fetching and caching
- **Formik** - Form management
- **Yup** - Form validation
- **Axios** - HTTP client

## Project Structure

```
vehicle-sales-aggregator/
├── server/                 # Backend API
│   ├── controllers/       # Route handlers
│   ├── middleware/        # Custom middleware
│   ├── models/           # MongoDB models
│   ├── routes/           # API routes
│   ├── services/         # Business logic
│   ├── utils/            # Utility functions
│   ├── config/           # Configuration files
│   └── server.js         # Main server file
├── client/                # Frontend React app
│   ├── src/
│   │   ├── components/   # Reusable components
│   │   ├── pages/        # Page components
│   │   ├── hooks/        # Custom hooks
│   │   ├── context/      # React contexts
│   │   ├── services/     # API services
│   │   ├── types/        # TypeScript types
│   │   └── utils/        # Utility functions
│   └── public/           # Static assets
└── README.md
```

## Installation and Setup

### Prerequisites
- Node.js 18+ and npm
- MongoDB 6+
- Git

### Backend Setup

1. Navigate to the server directory:
```bash
cd server
```

2. Install dependencies:
```bash
npm install
```

3. Copy environment variables:
```bash
cp .env.example .env
```

4. Update the `.env` file with your configuration:
```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/vehicle_aggregator
JWT_SECRET=your-secret-key-here
JWT_EXPIRE=7d
```

5. Start the server:
```bash
npm run dev
```

### Frontend Setup

1. Navigate to the client directory:
```bash
cd client
```

2. Install dependencies:
```bash
npm install
```

3. Create environment file:
```bash
echo "REACT_APP_API_URL=http://localhost:5000/api" > .env
```

4. Start the React app:
```bash
npm start
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user
- `GET /api/auth/me` - Get current user
- `PUT /api/auth/updatedetails` - Update user details
- `PUT /api/auth/updatepassword` - Update password

### Vehicles
- `GET /api/vehicles` - Get all vehicles (with filters)
- `GET /api/vehicles/:id` - Get single vehicle
- `POST /api/vehicles` - Create new vehicle listing
- `PUT /api/vehicles/:id` - Update vehicle listing
- `DELETE /api/vehicles/:id` - Delete vehicle listing
- `POST /api/vehicles/:id/favorite` - Add to favorites
- `DELETE /api/vehicles/:id/favorite` - Remove from favorites

## Database Schema

### User Model
- Basic user information (name, email, role)
- Profile details (location, phone, avatar)
- Authentication fields (password, tokens)
- Timestamps and status

### Vehicle Model
- Vehicle specifications (make, model, year, etc.)
- Pricing and location information
- Images and descriptions
- Seller information
- Views and favorites tracking

### SearchQuery Model
- User search preferences
- Filter combinations
- Alert settings
- Search history

## Security Features

- JWT-based authentication
- Password hashing with bcrypt
- Rate limiting
- Input validation and sanitization
- CORS configuration
- Helmet security headers
- Role-based access control

## Development Guidelines

### Code Standards
- Use TypeScript for type safety
- Follow ESLint and Prettier configurations
- Implement comprehensive error handling
- Use async/await for asynchronous operations
- Maintain consistent naming conventions

### Testing
- Unit tests for utility functions
- Integration tests for API endpoints
- Component tests for React components
- E2E tests for critical user flows

### Deployment
- Environment-specific configurations
- Docker containerization
- CI/CD pipeline setup
- Database migrations
- Error monitoring and logging

## Future Enhancements

- Real-time chat between buyers and sellers
- Advanced search with Elasticsearch
- Price prediction using ML
- Mobile app development
- Third-party integrations (CarFax, KBB)
- Advanced analytics dashboard
- Multi-language support

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is licensed under the MIT License.

## Support

For support, please contact the development team or create an issue in the repository.