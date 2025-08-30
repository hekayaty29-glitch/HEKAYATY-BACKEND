# 🚀 Hekayaty Backend API

A robust Node.js/Express backend for the Hekayaty storytelling platform, built with TypeScript and optimized for Railway deployment.

## 🏗️ Architecture

- **Framework**: Node.js + Express + TypeScript
- **Database**: PostgreSQL via Supabase
- **File Storage**: Cloudinary
- **Authentication**: JWT + Supabase Auth
- **Security**: Multi-layer protection with rate limiting, input sanitization, and monitoring

## 📁 Project Structure

```
├── server/           # Backend API code
│   ├── index.ts     # Main server entry point
│   ├── routes.ts    # API routes
│   ├── auth-security.ts
│   ├── supabase-*.ts
│   └── ...
├── shared/          # Shared types and schemas
│   └── schema.ts
├── package.json     # Dependencies and scripts
├── tsconfig.json    # TypeScript configuration
├── railway.json     # Railway deployment config
└── nixpacks.toml    # Build configuration
```

## 🚀 Quick Deploy to Railway

1. **Connect Repository**: Link this repo to Railway
2. **Set Environment Variables**: Use the variables from `.env.example`
3. **Deploy**: Railway will auto-build and deploy

## 🔧 Environment Variables

Copy `.env.example` to `.env` and configure:

```bash
NODE_ENV=production
SUPABASE_URL=your_supabase_url
SUPABASE_SERVICE_ROLE_KEY=your_service_key
JWT_SECRET=your_jwt_secret
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
RESEND_API_KEY=your_resend_key
```

## 📊 API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/register` - User registration
- `GET /api/auth/me` - Current user profile

### Stories
- `GET /api/stories` - List stories with filtering
- `POST /api/stories/create-with-chapters` - Create story with chapters
- `GET /api/stories/:id` - Get single story
- `PUT /api/stories/:id` - Update story
- `DELETE /api/stories/:id` - Delete story

### Chapters
- `POST /api/stories/:id/chapters` - Upload chapters
- `GET /api/stories/:id/chapters` - List chapters
- `GET /api/stories/:id/chapters/:order` - Get specific chapter

### Admin
- `GET /api/admin/stats` - Dashboard statistics
- `POST /api/admin/expire-subscriptions` - Manage subscriptions

## 🛡️ Security Features

- **Rate Limiting**: Multiple tiers based on endpoint sensitivity
- **Input Sanitization**: XSS and SQL injection prevention
- **Authentication**: JWT token verification with Supabase
- **File Upload Security**: Magic number validation and content scanning
- **Security Monitoring**: Threat detection and automatic blocking

## 🔧 Development

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

## 📈 Scaling

This backend is designed to handle:
- **10K+ concurrent users**
- **500+ stories with unlimited chapters**
- **High-volume file uploads via Cloudinary**
- **Real-time features via WebSocket**

## 🏥 Health Monitoring

- Health check endpoint: `/api/health`
- Automatic restart on failure
- Built-in logging and monitoring

## 🌐 CORS Configuration

Configured to accept requests from:
- `https://hekayaty-platform-clickers.vercel.app`
- Local development environments

## 📝 License

MIT License - Built for the Hekayaty storytelling platform.
