# 🔗 LinkShrink - Professional URL Shortener

A complete, production-ready URL shortener application built with modern technologies. Features a beautiful React frontend and robust Node.js backend with analytics, custom aliases, and user authentication.

![LinkShrink](https://img.shields.io/badge/LinkShrink-URL_Shortener-blue)
![React](https://img.shields.io/badge/React-18+-blue)
![Node.js](https://img.shields.io/badge/Node.js-18+-green)
![MongoDB](https://img.shields.io/badge/MongoDB-6+-green)

## ✨ Features

### Core Features
- 🔗 **URL Shortening**: Generate collision-free short URLs with base62 encoding
- 🚀 **Fast Redirects**: Lightning-fast redirect service with caching
- 📊 **Analytics**: Comprehensive click tracking and statistics
- ⏰ **Expiry Support**: Set expiration dates for short URLs
- 🎨 **Custom Aliases**: Create memorable custom short codes
- 📱 **QR Codes**: Generate QR codes for easy sharing

### Advanced Features
- 👤 **User Authentication**: JWT-based secure authentication
- 📈 **Dashboard**: Beautiful analytics dashboard with charts
- 🌙 **Dark/Light Mode**: Toggle between themes
- 📱 **Responsive Design**: Perfect on all devices
- 🛡️ **Security**: Rate limiting, input validation, and XSS protection
- 🐳 **Docker Ready**: Complete containerization setup

## 🏗️ Architecture

```
url-shortener/
├── backend/                 # Node.js + Express API
│   ├── src/
│   │   ├── controllers/     # Route handlers
│   │   ├── models/          # MongoDB models
│   │   ├── middleware/      # Custom middleware
│   │   ├── routes/          # API routes
│   │   ├── utils/           # Helper functions
│   │   └── config/          # Configuration files
│   └── Dockerfile
├── frontend/               # React + TailwindCSS
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── pages/          # Page components
│   │   ├── hooks/          # Custom hooks
│   │   ├── utils/          # Helper functions
│   │   └── styles/         # CSS files
│   └── Dockerfile
└── docker-compose.yml     # Full stack deployment
```

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ and npm
- MongoDB instance
- Docker (optional)

### Local Development

1. **Clone and setup:**
```bash
git clone <repository-url>
cd url-shortener
```

2. **Backend setup:**
```bash
cd backend
npm install
cp .env.example .env
# Edit .env with your MongoDB connection string
npm run dev
```

3. **Frontend setup:**
```bash
cd frontend
npm install
npm start
```

4. **Access the application:**
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000

### Docker Deployment

```bash
# Build and run the entire stack
docker-compose up --build

# Run in background
docker-compose up -d
```

## 🔧 Environment Variables

### Backend (.env)
```env
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://localhost:27017/linkshrinker
JWT_SECRET=your-super-secret-jwt-key
REDIS_URL=redis://localhost:6379
FRONTEND_URL=http://localhost:3000
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
```

### Frontend (.env)
```env
REACT_APP_API_URL=http://localhost:5000/api
REACT_APP_FRONTEND_URL=http://localhost:3000
```

## 📚 API Documentation

### Core Endpoints

#### Shorten URL
```http
POST /api/shorten
Content-Type: application/json

{
  "url": "https://example.com",
  "customCode": "optional-custom-code",
  "expiresAt": "2024-12-31T23:59:59Z"
}
```

#### Redirect
```http
GET /:code
```

#### Analytics
```http
GET /api/analytics/:code
```

### Authentication Endpoints

#### Register
```http
POST /api/auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "securepassword",
  "name": "John Doe"
}
```

#### Login
```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "securepassword"
}
```

## 🚀 Deployment

### Render.com (Recommended)

1. **Backend Deployment:**
   - Connect your GitHub repository
   - Select "Web Service"
   - Build command: `cd backend && npm install`
   - Start command: `cd backend && npm start`
   - Add environment variables

2. **Frontend Deployment:**
   - Select "Static Site"
   - Build command: `cd frontend && npm install && npm run build`
   - Publish directory: `frontend/build`

### Vercel (Frontend)

```bash
cd frontend
npx vercel --prod
```

### Railway (Backend)

```bash
cd backend
railway login
railway init
railway add
railway deploy
```

### AWS EC2

```bash
# On your EC2 instance
git clone <repository-url>
cd url-shortener
docker-compose up -d
```

## 🛠️ Development

### Available Scripts

#### Backend
- `npm run dev` - Start development server with hot reload
- `npm start` - Start production server
- `npm test` - Run tests
- `npm run lint` - Lint code

#### Frontend
- `npm start` - Start development server
- `npm run build` - Build for production
- `npm test` - Run tests
- `npm run lint` - Lint code

### Code Quality
- ESLint configuration for consistent code style
- Prettier for code formatting
- Husky for pre-commit hooks
- Jest for testing

## 🔒 Security Features

- **Rate Limiting**: Prevents abuse with configurable limits
- **Input Validation**: Comprehensive URL and data validation
- **XSS Protection**: Sanitized inputs and outputs
- **CORS Configuration**: Secure cross-origin requests
- **JWT Authentication**: Secure user sessions
- **Password Hashing**: Bcrypt for secure password storage

## 📊 Analytics Features

- **Click Tracking**: Real-time click counting
- **Geographic Data**: Country/region analytics
- **Device Information**: Browser and OS statistics
- **Referrer Tracking**: Traffic source analysis
- **Time-based Analytics**: Daily/weekly/monthly charts

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with ❤️ using React, Node.js, and MongoDB
- Icons from Heroicons
- UI inspiration from modern SaaS applications
- Charts powered by Recharts

## 📞 Support

For support, email support@linkshrinker.com or join our Discord community.

---

**Made with ❤️ by [Your Name]** | [Website](https://linkshrinker.com) | [Twitter](https://twitter.com/linkshrinker)