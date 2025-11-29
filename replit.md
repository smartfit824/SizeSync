# SizeSync - Smart Sizing Solution for E-commerce

## Overview

SizeSync is an AI-powered clothing size recommendation platform that helps online shoppers find their perfect fit by comparing their body measurements against product size charts. The application uses OpenAI's vision API to analyze uploaded size chart images and provides intelligent size recommendations with confidence levels. Users create a digital measurement profile (Digital Wallet) that can be reused across multiple shopping sessions, reducing returns and increasing purchase confidence.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack:**
- **Framework**: React 18 with TypeScript
- **Build Tool**: Vite for fast development and optimized production builds
- **Routing**: Wouter (lightweight client-side routing)
- **State Management**: TanStack Query (React Query) for server state management
- **Forms**: React Hook Form with Zod validation
- **UI Components**: Radix UI primitives with custom styling (shadcn/ui pattern)
- **Styling**: Tailwind CSS with custom design system

**Design System:**
- Clean monochromatic theme with light gray/off-white backgrounds (#F7F8FA)
- Pure white cards with subtle gray borders for data clarity
- Dark gray text (#1F2937) for maximum readability
- Strategic use of color for status indicators (green/indigo/amber/red)
- Typography: Inter font family with weight-based hierarchy
- Spacing based on Tailwind's consistent scale (2, 3, 4, 6, 8, 12, 16)
- Mobile-first responsive design

**Key Components:**
- `GlassCard`: Reusable white card component with subtle gray borders
- `GradientButton`: Custom button with solid dark/light color variants
- `ProgressStepper`: 4-step journey visualization (Profile → Clothing Type → Fabric & Upload → Recommendation)
- `LanguageSwitcher`: Multi-language support component (English/Arabic ready)
- Enhanced `Recommendations` page with measurement comparison cards and size grid

**User Flow:**
1. Landing page with feature highlights and "Get Started" CTA
2. Login via Replit Auth (Google/GitHub/Email)
3. Profile creation (name, age, gender, 8 body measurements)
4. Dashboard showing profile summary, digital wallet access, recommendation history
5. Clothing type selection (6 categories)
6. Fabric type selection and size chart image upload
7. AI-powered recommendation results with confidence scores
8. Recommendation history tracking with filtering and deletion
9. Digital wallet view for sharing measurements

### Backend Architecture

**Technology Stack:**
- **Runtime**: Node.js with Express.js
- **Language**: TypeScript with ES modules
- **API Style**: RESTful JSON APIs
- **Development**: tsx for TypeScript execution in development
- **Production Build**: esbuild for bundling server code

**Storage Strategy:**
- PostgreSQL database using Neon serverless
- Database operations via Drizzle ORM
- Connection via `@neondatabase/serverless` driver
- Automatic migrations with `drizzle-kit push`

**Authentication:**
- Replit Auth (OpenID Connect) integration
- Session-based authentication with PostgreSQL session storage
- Protected routes with `isAuthenticated` middleware
- Auto user provisioning on first login

**API Endpoints:**
- `GET /api/login` - Initiate OIDC authentication
- `GET /api/logout` - Sign out and clear session
- `GET /api/callback` - OIDC callback handler
- `GET /api/auth/user` - Get current authenticated user (protected)
- `GET /api/profile` - Retrieve user's profile (protected)
- `POST /api/profile` - Create new profile with auto-generated wallet ID (protected)
- `PUT /api/profile/:id` - Update profile measurements (protected)
- `POST /api/analyze-size-chart` - Analyze size chart image and generate recommendation (protected)
- `GET /api/recommendations` - Get all recommendations for current user (protected)
- `GET /api/recommendations/:id` - Retrieve specific recommendation (protected)
- `DELETE /api/recommendations/:id` - Delete recommendation with ownership check (protected)

**Schema Design:**
- **Users**: Authentication data (id, email, firstName, lastName, profileImageUrl)
- **Sessions**: Express session storage for auth (sid, sess, expire)
- **Profiles**: User measurements with unique wallet ID (format: `SW-{timestamp}-{random}`), linked to user
- **Recommendations**: Size analysis results linked to profiles and users, includes clothing type, fabric type, AI analysis, confidence scores, and timestamps

### AI Integration

**OpenAI Vision API:**
- Uses Replit's AI Integrations service wrapper
- Model: GPT-5 (configurable via environment variables)
- Analyzes uploaded size chart images to extract measurement data
- Compares user measurements against extracted size chart
- Provides structured JSON response with:
  - Extracted sizes and measurements
  - Recommended size with confidence level (Perfect/Good/Loose)
  - Overall match score percentage
  - Detailed analysis text

**Prompt Engineering:**
- Comprehensive system prompt includes user profile, clothing type, and fabric type context
- Accounts for fabric stretch characteristics (stretchy/normal/rigid)
- Provides measurement comparisons with tolerance ranges
- Returns structured data for UI rendering

### Data Validation

**Zod Schemas:**
- `insertProfileSchema`: Validates all profile fields (age 13-120, measurements in cm)
- `analyzeSizeChartSchema`: Validates analysis request payload
- Schema-driven type safety with `drizzle-zod` integration
- Runtime validation on all API endpoints

## External Dependencies

### Third-Party Services

**Replit AI Integrations:**
- Provides OpenAI API access via environment variables
- Base URL: `process.env.AI_INTEGRATIONS_OPENAI_BASE_URL`
- API Key: `process.env.AI_INTEGRATIONS_OPENAI_API_KEY`

**Database (Ready for Integration):**
- Neon serverless PostgreSQL configured but not yet provisioned
- Connection via `@neondatabase/serverless` driver
- Environment variable: `DATABASE_URL`
- Migration system ready with Drizzle Kit

### UI Component Libraries

**Radix UI:**
- Comprehensive set of headless UI primitives (30+ components)
- Accessible, unstyled components for dropdowns, dialogs, tooltips, forms, etc.
- Provides behavior and accessibility, styled via Tailwind

**Icon Library:**
- Lucide React for consistent iconography

### Development Tools

**Replit Plugins:**
- `@replit/vite-plugin-runtime-error-modal`: Development error overlay
- `@replit/vite-plugin-cartographer`: Code navigation assistance
- `@replit/vite-plugin-dev-banner`: Development environment indicator

### Image Handling

**File Upload:**
- Client-side image preview using FileReader API
- Base64 encoding for API transmission
- Supported formats: PNG, JPG, JPEG, GIF, WEBP
- Drag-and-drop interface for size chart uploads