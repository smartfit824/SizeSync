# SizeSync - Smart Sizing Solution for E-commerce

SizeSync is an intelligent sizing solution that helps users find the perfect clothing size by analyzing their body measurements and size charts. The platform uses AI-powered image analysis and smart recommendation algorithms to provide accurate size recommendations.

## Table of Contents

- [Features](#features)
- [Getting Started](#getting-started)
- [Environment Variables & Secrets Configuration](#environment-variables--secrets-configuration)
- [Authentication System](#authentication-system)
- [Admin Panel](#admin-panel)
- [AI Features](#ai-features)
- [Database Structure](#database-structure)
- [API Endpoints](#api-endpoints)
- [Maintenance Guide](#maintenance-guide)
- [Troubleshooting](#troubleshooting)

## Features

- **User Authentication**: Secure sign-up and sign-in with role-based access (Admin/User)
- **Profile Management**: Create and manage user profiles with body measurements
- **AI-Powered Size Recommendations**: Upload size chart images for AI analysis
- **Smart Recommendation Algorithm**: Fallback algorithm for size calculations
- **Digital Wallet**: Store and share measurement profiles
- **Recommendation History**: Track all size recommendations
- **Admin Dashboard**: Manage users, view recommendations, and monitor system activity

## Getting Started

### Prerequisites

- Node.js 20+ 
- MongoDB database
- OpenAI API key (optional, for AI features)

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd "SizeSync 2"
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables (see [Environment Variables](#environment-variables--secrets-configuration))

4. Start the development server:
```bash
npm run dev
```

5. Build for production:
```bash
npm run build
npm start
```

The application will be available at `http://localhost:5000` (or the port specified in `PORT` environment variable).

## Environment Variables & Secrets Configuration

Create a `.env` file in the root directory with the following variables:

### Required Variables

```env
# MongoDB Connection
MONGO_DB_URI=mongodb://localhost:27017/sizesync
# Or for MongoDB Atlas:
# MONGO_DB_URI=mongodb+srv://username:password@cluster.mongodb.net/sizesync

# Session Secret (generate a random string)
SESSION_SECRET=your-super-secret-session-key-change-in-production

# JWT Secret (can be same as SESSION_SECRET or different)
JWT_SECRET=your-jwt-secret-key-change-in-production

# Server Port (default: 5000)
PORT=5000

# Node Environment
NODE_ENV=development
```

### Optional Variables

```env
# OpenAI API Key (required for AI-powered size chart analysis)
AI_INTEGRATIONS_OPENAI_API_KEY=sk-your-openai-api-key-here
```

### Generating Secure Secrets

**For SESSION_SECRET and JWT_SECRET:**

You can generate secure random strings using:

```bash
# Using Node.js
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

# Using OpenSSL
openssl rand -hex 32
```

**Security Best Practices:**

1. **Never commit `.env` files** to version control
2. Use different secrets for development and production
3. Rotate secrets periodically
4. Use environment-specific secrets in production
5. Store production secrets in secure secret management systems

## Authentication System

### Overview

SizeSync uses a dual authentication system:
- **Session-based authentication** (Express sessions stored in MongoDB)
- **JWT tokens** (stored in localStorage for API requests)

### User Roles

- **Admin**: Full access to admin dashboard, user management, and system logs
- **User**: Standard access to profile, recommendations, and digital wallet

### Sign Up Process

1. Navigate to `/signup`
2. Fill in:
   - Email address
   - Password (minimum 6 characters)
   - First Name (optional)
   - Last Name (optional)
   - **Role**: Select "Admin" or "User"
3. Upon successful signup, you'll be redirected to `/signin`

### Sign In Process

1. Navigate to `/signin`
2. Enter email and password
3. Upon successful signin:
   - Token is saved to localStorage
   - User data is cached
   - Redirected to `/dashboard` (role-based UI)

### Authentication Flow

```
Sign Up → Create Account → Redirect to Sign In
Sign In → Validate Credentials → Generate Token → Cache User Data → Redirect to Dashboard
```

### Protected Routes

The following routes require authentication:
- `/` (Dashboard)
- `/dashboard`
- `/welcome`
- `/profile/create`
- `/profile/edit/:id`
- `/clothing-selection`
- `/fabric-upload`
- `/recommendations`
- `/wallet`
- `/history`

Unauthenticated users are redirected to the landing page (`/`).

### API Authentication

API requests include the JWT token in the Authorization header:
```
Authorization: Bearer <token>
```

Tokens expire after 7 days. Sessions expire after 1 week.

## Admin Panel

### Accessing the Admin Panel

1. **Sign up or sign in with an Admin role**
   - During signup, select "Admin" as your role
   - Or update an existing user's role to "admin" in the database

2. **Navigate to Dashboard**
   - After signin, admin users are automatically shown the Admin Dashboard
   - Regular users see the standard Dashboard

3. **Direct URL**: `/dashboard` (admin users will see admin UI automatically)

### Admin Dashboard Features

#### 1. User Management Tab

**View All Users:**
- See all registered users in a table
- View user details: Name, Email, Role, Creation Date
- Filter and search users

**Manage Users:**
- **Edit User**: Click "Edit" button to modify:
  - Email (with duplicate email validation)
  - First Name
  - Last Name
  - Role (Admin/User)
- **Delete User**: Click "Delete" button to remove user accounts
  - Admins cannot delete themselves
  - Confirmation dialog prevents accidental deletions

**Statistics:**
- Total Users
- Total Admins
- Total Regular Users

#### 2. Recommendations Tab

**View All Recommendations:**
- See all size recommendations across all users
- View recommendation details:
  - User (name and email)
  - Clothing Type
  - Fabric Type
  - Recommended Size
  - Confidence Level (Perfect/Good/Loose)
  - Match Score (0-100%)
  - Created Date

**Manage Recommendations:**
- **Delete Recommendations**: Remove recommendations from the system
- Filter by user, clothing type, or date

**Statistics:**
- Total Recommendations
- Recommendations by confidence level
- Recent activity

#### 3. Activity Logs Tab

**System Activity:**
- User signups
- Profile creations
- Recommendations generated
- Timestamps for all activities

**View Logs:**
- Chronological list of system events
- Filter by activity type
- Search by user or date

### Admin API Endpoints

All admin endpoints require authentication and admin role:

```
GET    /api/admin/users              - Get all users
PUT    /api/admin/users/:id          - Update user
DELETE /api/admin/users/:id          - Delete user
GET    /api/admin/recommendations    - Get all recommendations
DELETE /api/admin/recommendations/:id - Delete recommendation
GET    /api/admin/activity           - Get activity logs
POST   /api/admin/migrate-users-role - Migrate existing users (add default role)
```

### Making a User an Admin

**Option 1: During Signup**
- Select "Admin" role in the signup form

**Option 2: Via Database**
```javascript
// Connect to MongoDB and update user
db.users.updateOne(
  { email: "user@example.com" },
  { $set: { role: "admin" } }
)
```

**Option 3: Via Admin Panel**
- Sign in as an existing admin
- Navigate to Users tab
- Click "Edit" on the user
- Change role to "Admin"
- Save

## AI Features

### AI-Powered Size Chart Analysis

SizeSync uses OpenAI's GPT-5 model to analyze size chart images and extract measurements.

#### How It Works

1. **Image Upload**: User uploads a size chart image (JPEG, PNG)
2. **AI Analysis**: Image is sent to OpenAI API with:
   - User's body measurements
   - Clothing type context
   - Fabric type considerations
3. **Size Extraction**: AI extracts all size measurements from the chart
4. **Smart Recommendation**: Extracted data is processed through the Smart Recommendation Algorithm
5. **Result**: User receives recommended size with confidence level and match score

#### AI Configuration

**Required:**
- `AI_INTEGRATIONS_OPENAI_API_KEY` environment variable

**Model Used:**
- GPT-5 (latest OpenAI model)

**Features:**
- Contextual measurement focus (prioritizes relevant measurements per clothing type)
- Fabric type considerations (stretchy/normal/rigid)
- Confidence levels: Perfect, Good, Loose
- Match score: 0-100%

#### Fallback Behavior

If OpenAI API is unavailable:
- System falls back to Smart Recommendation Algorithm
- Users can manually input size chart data
- Error messages guide users to alternative methods

### Smart Recommendation Algorithm

When AI is unavailable or as a fallback, SizeSync uses a smart recommendation algorithm that:

1. **Filters Measurements**: Only considers relevant measurements for the clothing type
2. **Calculates Match Scores**: Compares user measurements with each size
3. **Considers Fabric Type**: Adjusts recommendations based on fabric stretchiness
4. **Provides Confidence Levels**: Perfect, Good, or Loose fit

**Measurement Priorities by Clothing Type:**
- **T-Shirt**: Chest, Shoulder, Arm Length
- **Pants**: Waist, Hip, Leg Length
- **Dress**: Chest, Waist, Hip, Height
- **Jacket**: Chest, Shoulder, Arm Length
- **Formal Shirt**: Chest, Shoulder, Arm Length
- **Shorts**: Waist, Hip, Leg Length

## Database Structure

### MongoDB Collections

#### 1. `users` Collection

```typescript
{
  id: string;                    // Unique user ID
  email: string;                 // User email (normalized to lowercase)
  password: string;              // Hashed password (bcrypt)
  firstName?: string;            // Optional first name
  lastName?: string;             // Optional last name
  profileImageUrl?: string;      // Optional profile image URL
  role: string;                  // "admin" or "user"
  createdAt: Date;               // Account creation date
  updatedAt: Date;               // Last update date
}
```

**Indexes:**
- `id` (unique)
- `email` (unique, normalized)

#### 2. `profiles` Collection

```typescript
{
  id: string;                    // Unique profile ID
  userId: string;                // Reference to user
  walletId: string;              // Unique wallet identifier
  name: string;                  // Profile name
  age: number;                   // User age
  gender: "male" | "female" | "other";
  
  // Body measurements (in cm)
  height: number;
  weight: number;                // in kg
  chest: number;
  waist: number;
  hip: number;
  shoulder: number;
  armLength: number;
  legLength: number;
  
  createdAt: Date;
  updatedAt: Date;
}
```

**Indexes:**
- `id` (unique)
- `userId` (indexed for user lookups)
- `walletId` (unique)

#### 3. `recommendations` Collection

```typescript
{
  id: string;                    // Unique recommendation ID
  profileId: string;             // Reference to profile
  userId: string;                // Reference to user
  clothingType: string;          // e.g., "t-shirt", "pants"
  fabricType: string;            // "stretchy", "normal", "rigid"
  
  recommendedSize: string;       // "S", "M", "L", "XL", "XXL"
  confidence: string;            // "Perfect", "Good", "Loose"
  matchScore: number;            // 0-100 percentage
  
  sizeChartData: string;         // JSON string of size chart
  analysis: string;              // JSON string of detailed analysis
  
  createdAt: Date;
}
```

**Indexes:**
- `id` (unique)
- `userId` (indexed for user lookups)
- `profileId` (indexed)
- `createdAt` (indexed, descending for sorting)

#### 4. `sessions` Collection

Managed by `connect-mongo` for Express sessions:

```typescript
{
  _id: ObjectId;
  sid: string;                   // Session ID
  sess: object;                  // Session data
  expire: Date;                  // Expiration date
}
```

**Indexes:**
- `sid` (unique)
- `expire` (TTL index for automatic cleanup)

### Database Connection

The application connects to MongoDB using the `MONGO_DB_URI` environment variable. Connection is established on server startup in `server/db.ts`.

**Connection String Format:**
```
mongodb://[username:password@]host[:port][/database][?options]
mongodb+srv://[username:password@]cluster.mongodb.net/database[?options]
```

## API Endpoints

### Authentication Endpoints

```
POST   /api/auth/signup           - Create new user account
POST   /api/auth/signin           - Sign in user
POST   /api/auth/logout           - Sign out user
GET    /api/auth/user             - Get current user data
```

### Profile Endpoints

```
GET    /api/profile               - Get user's profile
POST   /api/profile               - Create new profile
PUT    /api/profile               - Update profile
```

### Recommendation Endpoints

```
POST   /api/recommendations/analyze - Analyze size chart (AI or manual)
GET    /api/recommendations       - Get user's recommendations
GET    /api/recommendations/:id   - Get specific recommendation
```

### Admin Endpoints (Require Admin Role)

```
GET    /api/admin/users           - Get all users
PUT    /api/admin/users/:id       - Update user
DELETE /api/admin/users/:id       - Delete user
GET    /api/admin/recommendations - Get all recommendations
DELETE /api/admin/recommendations/:id - Delete recommendation
GET    /api/admin/activity        - Get activity logs
POST   /api/admin/migrate-users-role - Migrate users (add default role)
```

## Maintenance Guide

### Regular Maintenance Tasks

#### 1. Database Maintenance

**Clean Up Expired Sessions:**
- Sessions automatically expire after 1 week (TTL index)
- MongoDB automatically removes expired sessions
- Monitor `sessions` collection size

**Backup Database:**
```bash
# MongoDB backup
mongodump --uri="MONGO_DB_URI" --out=/backup/path

# Restore
mongorestore --uri="MONGO_DB_URI" /backup/path
```

**Monitor Collection Sizes:**
```javascript
// Connect to MongoDB shell
db.users.stats()
db.profiles.stats()
db.recommendations.stats()
db.sessions.stats()
```

#### 2. User Management

**Migrate Existing Users (Add Role):**
```bash
# Via API (as admin)
POST /api/admin/migrate-users-role

# Or via MongoDB
db.users.updateMany(
  { role: { $exists: false } },
  { $set: { role: "user" } }
)
```

**Find Users Without Profiles:**
```javascript
// MongoDB query
db.users.aggregate([
  {
    $lookup: {
      from: "profiles",
      localField: "id",
      foreignField: "userId",
      as: "profile"
    }
  },
  {
    $match: {
      profile: { $size: 0 }
    }
  }
])
```

#### 3. Log Monitoring

**Check Application Logs:**
- Monitor console output for errors
- Check for API rate limiting issues
- Monitor OpenAI API usage and costs

**Common Log Messages:**
- `✅ Connected to MongoDB successfully` - Database connected
- `✅ OpenAI API key found` - AI features enabled
- `⚠️ WARNING: AI_INTEGRATIONS_OPENAI_API_KEY is not set` - AI disabled
- `❌ Error analyzing size chart` - AI analysis failed

#### 4. Performance Optimization

**Query Optimization:**
- Ensure indexes are created on frequently queried fields
- Monitor slow queries in MongoDB
- Use `explain()` to analyze query performance

**Cache Management:**
- TanStack Query caches user data for 1 hour
- Clear cache if user data seems stale
- Monitor cache hit rates

#### 5. Security Maintenance

**Rotate Secrets:**
- Change `SESSION_SECRET` and `JWT_SECRET` periodically
- Update all active sessions after secret rotation
- Notify users to re-authenticate if needed

**Review User Roles:**
- Periodically audit admin users
- Remove unnecessary admin access
- Verify role assignments

**Update Dependencies:**
```bash
# Check for outdated packages
npm outdated

# Update packages
npm update

# Update specific package
npm install package-name@latest
```

### Backup Strategy

1. **Database Backups:**
   - Daily automated backups (recommended)
   - Weekly full backups
   - Monthly archive backups

2. **Environment Variables:**
   - Store securely (never in code)
   - Use secret management systems in production
   - Document all required variables

3. **Code Backups:**
   - Use version control (Git)
   - Tag releases
   - Keep deployment documentation

### Monitoring

**Key Metrics to Monitor:**
- API response times
- Database connection pool usage
- OpenAI API usage and costs
- Error rates
- User signup/login rates
- Recommendation generation success rate

**Health Checks:**
- Database connectivity
- OpenAI API availability
- Session store health
- Memory usage

## Troubleshooting

### Common Issues

#### 1. "MONGO_DB_URI must be set" Error

**Problem:** MongoDB connection string not configured

**Solution:**
- Add `MONGO_DB_URI` to `.env` file
- Verify connection string format
- Test connection with MongoDB client

#### 2. "AI_INTEGRATIONS_OPENAI_API_KEY is not set" Warning

**Problem:** OpenAI API key missing

**Solution:**
- Add `AI_INTEGRATIONS_OPENAI_API_KEY` to `.env`
- Verify API key is valid
- Check OpenAI account has credits

**Note:** Application will still work without AI, using Smart Recommendation Algorithm

#### 3. Admin Panel Not Showing

**Problem:** User role not set correctly

**Solution:**
- Verify user has `role: "admin"` in database
- Check role is lowercase: `"admin"` not `"Admin"`
- Clear browser cache and localStorage
- Sign out and sign in again

#### 4. "User not found" During Update

**Problem:** User ID mismatch or user deleted

**Solution:**
- Verify user exists in database
- Check user ID format (should be string)
- Ensure user hasn't been deleted

#### 5. Duplicate Email Error

**Problem:** Email already exists for another user

**Solution:**
- System prevents duplicate emails automatically
- Check if email is already registered
- Use different email or update existing account

#### 6. API Returns HTML Instead of JSON

**Problem:** Vite middleware intercepting API routes

**Solution:**
- Verify API routes are registered before Vite middleware
- Check `server/vite.ts` skips `/api` routes
- Restart development server

#### 7. Session Expired / Logged Out Unexpectedly

**Problem:** Session or token expired

**Solution:**
- Sessions expire after 1 week
- JWT tokens expire after 7 days
- Sign in again to refresh session

#### 8. Recommendations Show "Unknown User"

**Problem:** User data not linked correctly

**Solution:**
- Verify `userId` in recommendations matches user `id`
- Check user exists in database
- Re-fetch recommendations after user data update

### Debug Mode

Enable detailed logging by checking console output. The application logs:
- Authentication events
- Database operations
- AI analysis progress
- API request/response details
- Error stack traces

### Getting Help

1. Check application logs for error messages
2. Verify environment variables are set correctly
3. Test database connectivity
4. Verify API keys are valid
5. Check browser console for frontend errors
6. Review network tab for API request/response details

## License

MIT License

## Support

For issues, questions, or contributions, please refer to the project repository.

---

**Last Updated:** 2025-01-27

