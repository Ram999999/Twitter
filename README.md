# Twitter Clone - Full Stack Social Media Application

A production-ready Twitter clone built with modern web technologies featuring real-time updates, image uploads, and social networking capabilities.

[Features](#-features) • [Tech Stack](#-tech-stack) • [Getting Started](#-getting-started) • [Documentation](#-documentation) • [Contributing](#-contributing)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Getting Started](#-getting-started)
- [Configuration](#-configuration)
- [API Documentation](#-api-documentation)
- [Database Schema](#-database-schema)
- [Deployment](#-deployment)
- [Performance](#-performance)
- [Security](#-security)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌟 Overview

This is a feature-rich Twitter clone that replicates core Twitter functionality with modern web development practices. The application demonstrates:

- **Full-stack TypeScript** implementation
- **GraphQL API** with Apollo Server
- **Real-time caching** with Redis
- **Cloud storage** integration with AWS S3
- **Responsive design** with Tailwind CSS
- **Type-safe** development with comprehensive TypeScript coverage

### Live Demo
🚀 [View Live Demo](#) (Add your deployment URL)

### Screenshots

<div align="center">
  <img src="docs/home-feed.png" alt="Home Feed" width="45%" />
  <img src="docs/profile-page.png" alt="Profile Page" width="45%" />
</div>

---

## ✨ Features

### 🔐 Authentication & Authorization
- **Google OAuth 2.0** integration for secure authentication
- **JWT-based** session management
- **Secure token** storage and refresh mechanism
- **Protected routes** and API endpoints
- **User session** persistence

### 📝 Tweet Management
- **Create tweets** with text content (up to 280 characters)
- **Upload images** with tweets (JPEG, PNG, WebP supported)
- **View timeline** with all tweets from users
- **Chronological feed** (newest tweets first)
- **Image previews** before upload
- **Rate limiting** to prevent spam (10-second cooldown)
- **Optimistic UI updates** for better UX

### 👥 Social Networking
- **Follow/Unfollow** users
- **View followers** list
- **View following** list
- **Smart user recommendations** based on network graph
- **User profiles** with bio and stats
- **View user-specific** tweet feeds
- **Follow suggestions** based on mutual connections

### 🎨 User Interface
- **Responsive design** (mobile, tablet, desktop)
- **Twitter-inspired** UI/UX
- **Dark mode** interface
- **Smooth animations** and transitions
- **Toast notifications** for user feedback
- **Infinite scroll** capability (ready to implement)
- **Skeleton loaders** for better perceived performance

### ⚡ Performance
- **Server-side rendering** (SSR) for initial page loads
- **Redis caching** for frequently accessed data
- **Database query optimization** with Prisma
- **Image optimization** with Next.js Image component
- **Code splitting** and lazy loading
- **CDN integration** for static assets

### 🔒 Security
- **JWT token** authentication
- **CORS protection** configured
- **SQL injection** prevention via Prisma ORM
- **XSS protection** with React
- **Rate limiting** on API endpoints
- **Secure file uploads** with pre-signed URLs
- **Environment variables** for sensitive data

---

## 🛠️ Tech Stack

### Frontend Architecture

```
Next.js 13 (Pages Router)
├── TypeScript                 # Type safety
├── React 18                   # UI library
├── Tailwind CSS              # Styling
├── TanStack React Query      # Server state management
├── GraphQL Request           # GraphQL client
├── GraphQL Code Generator    # Type generation
├── React OAuth Google        # Authentication
├── React Hot Toast           # Notifications
├── React Icons               # Icon library
└── Axios                     # HTTP client
```

### Backend Architecture

```
Node.js + TypeScript
├── Apollo Server 4           # GraphQL server
├── Express.js               # HTTP server
├── Prisma ORM              # Database ORM
├── PostgreSQL              # Primary database
├── Redis                   # Caching layer
├── JWT                     # Authentication
├── AWS S3                  # Image storage
├── AWS SDK v3             # Cloud services
└── Dotenv                 # Configuration
```

### Infrastructure

| Service | Purpose | Provider |
|---------|---------|----------|
| Database | PostgreSQL | AWS RDS / Local |
| Cache | Redis | AWS ElastiCache / Local |
| Storage | Object Storage | AWS S3 |
| Hosting | Web Hosting | Vercel (Frontend) / AWS EC2 (Backend) |
| CDN | Content Delivery | CloudFront |

---

## 🏗️ Architecture

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                         │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Next.js Application                      │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐    │   │
│  │  │   Pages    │  │ Components │  │   Hooks    │    │   │
│  │  └────────────┘  └────────────┘  └────────────┘    │   │
│  │         │               │               │            │   │
│  │         └───────────────┴───────────────┘            │   │
│  │                      │                                │   │
│  │              ┌───────▼────────┐                      │   │
│  │              │ GraphQL Client │                      │   │
│  │              └───────┬────────┘                      │   │
│  └──────────────────────┼───────────────────────────────┘   │
└─────────────────────────┼───────────────────────────────────┘
                          │ HTTPS
┌─────────────────────────▼───────────────────────────────────┐
│                      API GATEWAY                             │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           Apollo Server + Express                     │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐    │   │
│  │  │   Schema   │  │ Resolvers  │  │Middleware  │    │   │
│  │  └────────────┘  └────────────┘  └────────────┘    │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                          │
            ┌─────────────┴─────────────┐
            │                           │
┌───────────▼─────────┐    ┌───────────▼─────────┐
│   SERVICE LAYER     │    │   CACHE LAYER       │
│  ┌───────────────┐  │    │  ┌───────────────┐  │
│  │  User Service │  │    │  │     Redis     │  │
│  │ Tweet Service │  │    │  │   - Tweets    │  │
│  │  JWT Service  │  │    │  │   - Users     │  │
│  └───────────────┘  │    │  │   - Limits    │  │
└─────────┬───────────┘    └──────────────────┘
          │
┌─────────▼────────────────────────────────────┐
│           DATA LAYER                         │
│  ┌──────────────┐        ┌──────────────┐   │
│  │  PostgreSQL  │        │    AWS S3    │   │
│  │  - Users     │        │  - Images    │   │
│  │  - Tweets    │        │  - Media     │   │
│  │  - Follows   │        │              │   │
│  └──────────────┘        └──────────────┘   │
└──────────────────────────────────────────────┘
```

### Data Flow

#### Tweet Creation Flow
```
User Input → Upload Image → Get Presigned URL → Upload to S3 
→ Create Tweet → Cache Invalidation → Update UI
```

#### Authentication Flow
```
Google OAuth → Verify Token → Create/Find User → Generate JWT 
→ Store Token → Send to Client → Store in LocalStorage
```

---

## 🚀 Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v14.16.0 or higher) - [Download](https://nodejs.org/)
- **npm** or **yarn** package manager
- **PostgreSQL** (v12 or higher) - [Download](https://www.postgresql.org/download/)
- **Redis** (v6 or higher) - [Download](https://redis.io/download)
- **Git** - [Download](https://git-scm.com/downloads)

### Optional Services

- **AWS Account** for S3 storage
- **Google Cloud Console** account for OAuth

### Installation

#### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/twitter-clone.git
cd twitter-clone
```

#### 2️⃣ Setup Backend

```bash
# Navigate to server directory
cd server

# Install dependencies
npm install

# Copy environment file
cp .env.example .env

# Edit .env with your configuration
nano .env
```

**Required Environment Variables:**

```env
# Database
DATABASE_URL="postgresql://username:password@localhost:5432/twitter_db"

# Redis
REDIS_URL="redis://localhost:6379"

# AWS S3
AWS_DEFAULT_REGION="us-east-1"
AWS_S3_BUCKET="your-bucket-name"
AWS_ACCESS_KEY_ID="your-access-key"
AWS_SECRET_ACCESS_KEY="your-secret-key"

# JWT Secret (generate a secure random string)
JWT_SECRET="your-super-secret-jwt-key"
```

**Setup Database:**

```bash
# Create database
createdb twitter_db

# Run migrations
npx prisma migrate dev

# Generate Prisma client
npx prisma generate

# (Optional) Seed database
npm run seed
```

#### 3️⃣ Setup Frontend

```bash
# Navigate to client directory
cd ../client

# Install dependencies
npm install

# Copy environment file
cp .env.local.example .env.local

# Edit .env.local
nano .env.local
```

**Required Environment Variables:**

```env
# API URL
NEXT_PUBLIC_API_URL="http://localhost:8000/graphql"

# Google OAuth
NEXT_PUBLIC_GOOGLE_CLIENT_ID="your-google-client-id"
```

#### 4️⃣ Google OAuth Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing
3. Enable **Google+ API**
4. Create **OAuth 2.0 credentials**
5. Add authorized redirect URIs:
   - `http://localhost:3000`
   - `http://localhost:3000/api/auth/callback/google`
6. Copy the **Client ID** to your environment variables

#### 5️⃣ AWS S3 Setup

1. Create an **S3 bucket** in AWS Console
2. Set bucket policy for public read access:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::your-bucket-name/*"
    }
  ]
}
```

3. Create **IAM user** with S3 access
4. Copy **Access Key ID** and **Secret Access Key**

### Running the Application

#### Option 1: Development Mode (Recommended)

**Terminal 1 - Start Redis:**
```bash
redis-server
```

**Terminal 2 - Start Backend:**
```bash
cd server
npm run dev
```
Server will start at `http://localhost:8000`
GraphQL Playground: `http://localhost:8000/graphql`

**Terminal 3 - Start Frontend:**
```bash
cd client
npm run dev
```
Application will start at `http://localhost:3000`

#### Option 2: Production Build

**Build Backend:**
```bash
cd server
npm run build
npm start
```

**Build Frontend:**
```bash
cd client
npm run build
npm start
```

### Verify Installation

1. Open browser to `http://localhost:3000`
2. Click "Login with Google"
3. Create a test tweet
4. Verify image upload works
5. Test follow/unfollow functionality

---

## ⚙️ Configuration

### Environment Variables Reference

#### Backend (.env)

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `DATABASE_URL` | PostgreSQL connection string | Yes | - |
| `REDIS_URL` | Redis connection string | Yes | - |
| `AWS_DEFAULT_REGION` | AWS region | Yes | us-east-1 |
| `AWS_S3_BUCKET` | S3 bucket name | Yes | - |
| `AWS_ACCESS_KEY_ID` | AWS access key | Yes | - |
| `AWS_SECRET_ACCESS_KEY` | AWS secret key | Yes | - |
| `JWT_SECRET` | JWT signing secret | Yes | - |
| `PORT` | Server port | No | 8000 |
| `NODE_ENV` | Environment | No | development |

#### Frontend (.env.local)

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `NEXT_PUBLIC_API_URL` | Backend GraphQL URL | Yes | - |
| `NEXT_PUBLIC_GOOGLE_CLIENT_ID` | Google OAuth client ID | Yes | - |

