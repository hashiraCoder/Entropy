# Entropy Project Setup Guide

## Project Overview

**Entropy** is a complete DevSecOps CI/CD Scanner SaaS platform that automatically scans GitHub Pull Requests for security vulnerabilities.

## What Was Created

### Backend (`/backend`)
- **Express.js** TypeScript server with GitHub OAuth authentication
- **MongoDB** models for Users, Repositories, Scans, and Vulnerabilities
- **Secret Scanner Engine** with three-layer verification:
  - Layer 1: Pattern matching for known API key formats
  - Layer 2: Shannon entropy calculation for random/unstructured secrets
  - Layer 3: Context analysis to eliminate false positives
- **API Routes**:
  - `/auth` - GitHub OAuth and user management
  - `/api/repositories` - Repository management
  - `/api/scans` - Scan results and history
  - `/api/dashboard` - Metrics and analytics
  - `/webhook/github` - GitHub webhook handler
- **Middleware**: Authentication, error handling, CORS

### Frontend (`/frontend`)
- **React + TypeScript** with Vite bundler
- **Tailwind CSS** with DevSecOps dark mode aesthetic
- **Pages**:
  - Login: GitHub OAuth authentication
  - Dashboard: Real-time security metrics and scan audit log
  - Scan Detail: Vulnerability analysis with code highlighting
- **Components**:
  - NavBar: Navigation with user profile
  - MetricsCard: Summary statistics
  - ScanTable: Sortable vulnerability list
- **Services**:
  - API client with token-based authentication
  - Auth context for state management

### Infrastructure
- **Docker Compose**: Complete stack setup with MongoDB, Redis, Backend, Frontend
- **Configuration**: Environment files, build configs, docker setup
- **Documentation**: Comprehensive README with architecture details

## Project Structure

```
entropy/
├── backend/                          # Node.js/Express backend
│   ├── src/
│   │   ├── config/                  # Configuration management
│   │   ├── models/                  # MongoDB schemas
│   │   ├── routes/                  # API endpoints
│   │   ├── middleware/              # Authentication & error handling
│   │   ├── services/                # Business logic
│   │   ├── worker/scanner/          # Secret scanning engine
│   │   └── index.ts                 # Server entry point
│   ├── package.json
│   ├── tsconfig.json
│   └── Dockerfile
│
├── frontend/                         # React frontend
│   ├── src/
│   │   ├── components/              # Reusable UI components
│   │   ├── pages/                   # Route pages
│   │   ├── services/                # API & auth services
│   │   ├── App.tsx                  # Router & layout
│   │   ├── main.tsx                 # Entry point
│   │   └── index.css                # Tailwind styles
│   ├── index.html
│   ├── package.json
│   ├── vite.config.ts
│   ├── tailwind.config.js
│   └── Dockerfile
│
├── docker-compose.yml               # Multi-container orchestration
├── .env.example                     # Environment template
├── README.md                        # Full documentation
├── package.json                     # Root workspace config
└── .gitignore
```

## Key Features

### Secret Detection (3-Layer Pipeline)
1. **Pattern Matching**: AWS, Stripe, GitHub, Google, private keys, databases
2. **Shannon Entropy**: Detects random/unstructured secrets
3. **Context Analysis**: Reduces false positives via variable name and file analysis

### Integration
- GitHub OAuth for secure authentication
- GitHub webhooks for PR scanning
- GitHub Checks API for PR status updates
- Real-time dashboard with WebSocket support

### Security
- JWT token-based API authentication
- Secure webhook signature verification
- User data isolation via logical separation
- HTTPS-ready infrastructure

## Getting Started

### Prerequisites
- Node.js v18+
- Yarn v3+
- Docker & Docker Compose (optional, for full stack)
- GitHub OAuth App credentials

### 1. Clone and Install
```bash
cd entropy
yarn install
```

### 2. Environment Setup
```bash
cp .env.example .env
# Edit .env with your GitHub OAuth credentials:
# - GITHUB_CLIENT_ID
# - GITHUB_CLIENT_SECRET
# - GITHUB_APP_WEBHOOK_SECRET
```

### 3. Create GitHub OAuth App
1. Go to GitHub Settings → Developer settings → OAuth Apps
2. Create new OAuth App with:
   - Authorization callback URL: `http://localhost:5000/auth/github/callback`
3. Copy Client ID and Secret to `.env`

### 4. Start Services
```bash
# Using Docker Compose (recommended)
docker-compose up -d

# Or manually:
# Terminal 1: MongoDB
docker run -d -p 27017:27017 -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=password mongo:7.0

# Terminal 2: Redis
docker run -d -p 6379:6379 redis:7-alpine
```

### 5. Run Development Servers
```bash
yarn dev
```

- Backend: http://localhost:5000
- Frontend: http://localhost:3000

## API Endpoints

### Authentication
- `POST /auth/github/callback` - OAuth callback (body: code, state)
- `GET /auth/me` - Get current user
- `POST /auth/logout` - Logout

### Repositories
- `GET /api/repositories` - List user's repositories
- `POST /api/repositories/:id/activate` - Enable scanning
- `POST /api/repositories/:id/deactivate` - Disable scanning
- `DELETE /api/repositories/:id` - Remove repository

### Scans
- `GET /api/scans` - List recent scans
- `GET /api/scans/:id` - Get scan details
- `GET /api/scans/:id/vulnerabilities` - List vulnerabilities

### Dashboard
- `GET /api/dashboard/metrics` - Security metrics summary
- `GET /api/dashboard/analytics` - 30-day analytics data

### Webhooks
- `POST /webhook/github` - GitHub pull_request events

## Database Schema

### User
```typescript
{
  githubId: number,
  username: string,
  email: string,
  avatar: string,
  accessToken: string,
  refreshToken?: string,
  createdAt: Date,
  updatedAt: Date
}
```

### Scan
```typescript
{
  repositoryId: ObjectId,
  prNumber: number,
  prTitle: string,
  authorName: string,
  commitSha: string,
  status: 'queued' | 'scanning' | 'completed' | 'failed',
  vulnerabilityCount: number,
  criticalCount: number,
  highCount: number,
  passedCheck: boolean,
  startedAt?: Date,
  completedAt?: Date,
  createdAt: Date,
  updatedAt: Date
}
```

### Vulnerability
```typescript
{
  scanId: ObjectId,
  type: 'secret' | 'vulnerable_dependency' | 'configuration',
  severity: 'critical' | 'high' | 'medium' | 'low',
  message: string,
  filePath: string,
  lineNumber: number,
  lineContent: string,
  pattern?: string,
  entropy?: number,
  confidence: number (0-1),
  recommendation: string,
  createdAt: Date
}
```

## Scanner Detection Patterns

### Supported Formats
- **AWS**: Access keys (AKIA...), Secret keys
- **Stripe**: Live keys (sk_live_), Test keys, Restricted keys
- **GitHub**: PAT (ghp_), OAuth tokens (gho_), App tokens (ghu_)
- **Google**: API keys (AIzaSy...)
- **Private Keys**: RSA, OpenSSH
- **Database**: MongoDB, PostgreSQL, MySQL connection strings
- **Generic**: Password, API key, token patterns

### Entropy Settings
- Detection threshold: 4.0
- Minimum string length: 16 characters
- Confidence scoring: 0.6 base + context adjustments

## Deployment

### Docker Deployment
```bash
docker-compose -f docker-compose.yml up -d
```

### Environment Variables (Production)
```
NODE_ENV=production
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/entropy
REDIS_URL=redis://redis.azure.com:6379
BACKEND_URL=https://api.entropy.com
FRONTEND_URL=https://entropy.com
JWT_SECRET=<strong-random-string>
GITHUB_CLIENT_ID=<github-oauth-client-id>
GITHUB_CLIENT_SECRET=<github-oauth-client-secret>
GITHUB_APP_WEBHOOK_SECRET=<webhook-secret>
```

## Development Guidelines

### Code Style
- TypeScript strict mode enabled
- ESLint for code quality
- Prettier for formatting
- 2-space indentation

### UI/UX Standards
- Dark mode DevSecOps aesthetic
- Semantic color usage:
  - Emerald (#34d399) for success/pass
  - Rose (#f43f5e) for critical/fail
  - Amber (#fbbf24) for warnings
- Monospace font for technical content

### Testing
```bash
# Run tests
yarn test

# With coverage
yarn test:coverage
```

## Troubleshooting

### MongoDB Connection Error
```bash
# Verify MongoDB is running
docker ps | grep mongo

# Check connection string in .env
# Default: mongodb://localhost:27017/entropy
```

### Redis Connection Error
```bash
# Verify Redis is running
docker ps | grep redis

# Check REDIS_URL in .env
# Default: redis://localhost:6379
```

### GitHub OAuth Not Working
1. Verify credentials in `.env`
2. Check "Authorization callback URL" matches in GitHub settings
3. Ensure app is public (GitHub requirement)

### Port Already in Use
```bash
# Find and kill process
lsof -ti:5000 | xargs kill -9  # Backend
lsof -ti:3000 | xargs kill -9  # Frontend
```

## Performance Considerations

- Scanner runs asynchronously via job queue
- Caches repository list for faster loading
- Pagination on scan history (50 limit)
- Indexes on frequently queried fields
- WebSocket support for real-time updates

## Security Best Practices

- ✅ JWT tokens expire in 24 hours
- ✅ Webhook signatures verified with HMAC-SHA256
- ✅ CORS restricted to frontend URL
- ✅ Helmet.js for HTTP headers
- ✅ User data isolation in MongoDB
- ✅ Secrets never logged or cached
- ✅ HTTPS enforced in production

## Next Steps

1. ✅ Backend is ready for GitHub webhook integration
2. ✅ Frontend pages ready for customization
3. TODO: Set up GitHub App in your organization
4. TODO: Deploy to Azure/AWS/Heroku
5. TODO: Add email notifications
6. TODO: Implement SCA (npm vulnerability scanning)
7. TODO: Add team collaboration features

## Support & Documentation

- Full README: See `README.md`
- Backend routes: See `backend/src/routes/`
- Frontend components: See `frontend/src/components/`
- Scanner engine: See `backend/src/worker/scanner/`

---

**Status**: ✅ Project scaffolding complete. Ready for development!

Last updated: 2026-06-19
