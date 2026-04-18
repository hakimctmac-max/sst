# EduPro - E-Learning Platform

A production-ready e-learning platform similar to Udemy/Coursera, built with modern web technologies.

## Technical Stack

- **Frontend**: React + TypeScript + Vite + Tailwind CSS + shadcn/ui
- **Backend**: Supabase (Backend-as-a-Service)
- **Database**: PostgreSQL via Supabase
- **Authentication**: Supabase Auth (Email + Google OAuth)
- **Storage**: Supabase Storage (images, PDFs)
- **Video**: YouTube embedded videos
- **i18n**: react-i18next (Arabic RTL + French LTR)
- **Theming**: Dark/Light mode with Context API
- **Payment**: Stripe (ready for integration)
- **Deployment**: Netlify

## Architecture

### System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Client (Browser)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   React App  │  │  i18n (RTL)  │  │ Theme Context│      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
└─────────┼─────────────────┼─────────────────┼──────────────┘
          │                 │                 │
          ▼                 ▼                 ▼
┌─────────────────────────────────────────────────────────────┐
│                      Supabase Platform                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Auth (JWT)  │  │  PostgreSQL  │  │    Storage   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

### Folder Structure

```
src/
├── components/
│   ├── ui/              # shadcn/ui components
│   ├── layout/          # Layout components (MainLayout, DashboardLayout, AuthLayout)
│   ├── course/          # Course-related components
│   ├── auth/            # Auth components
│   ├── dashboard/       # Dashboard components
│   ├── certificate/     # Certificate components
│   └── payment/         # Payment components
├── pages/
│   ├── home/            # Homepage
│   ├── course/          # Courses listing, detail, lesson
│   ├── auth/            # Login, Register, Forgot Password
│   └── dashboard/       # Dashboard pages
├── lib/
│   ├── supabase/        # Supabase client & types
│   ├── i18n/            # i18n configuration
│   ├── theme/           # Theme context
│   └── utils/           # Utility functions
├── contexts/
│   └── AuthContext.tsx  # Authentication context
├── hooks/               # Custom React hooks
├── types/               # TypeScript type definitions
└── sections/            # Page sections
```

## Features

### Core Features
- **Authentication**: Email/password + Google OAuth via Supabase Auth
- **Role-Based Access**: Admin, Instructor, Student roles
- **Course Management**: Create, read, update, delete courses
- **YouTube Integration**: Embed YouTube videos with responsive player
- **Progress Tracking**: Track lesson completion with progress bars
- **Reviews & Ratings**: Course review system
- **Wishlist**: Save courses for later
- **Certificates**: Generate certificates upon completion
- **Multi-Language**: Arabic (RTL) and French (LTR) support
- **Dark Mode**: Toggle between light and dark themes
- **Responsive Design**: Mobile-first approach

### Dashboard Features

#### Student Dashboard
- Overview with statistics
- Continue learning section
- Recommended courses
- My courses with progress
- Wishlist management
- Certificate downloads

#### Instructor Dashboard
- Revenue analytics
- Course management
- Student enrollment stats
- Course creation wizard

#### Admin Dashboard
- User management
- Course moderation
- Platform statistics
- Revenue overview

## Database Schema

### Tables

#### profiles
- `id` (uuid, PK) - Links to auth.users
- `email` (text)
- `full_name` (text)
- `avatar_url` (text, nullable)
- `role` (enum: admin, instructor, student)
- `created_at` (timestamp)
- `updated_at` (timestamp)

#### courses
- `id` (uuid, PK)
- `title` (text)
- `description` (text)
- `thumbnail_url` (text)
- `instructor_id` (uuid, FK -> profiles)
- `category` (text)
- `level` (enum: beginner, intermediate, advanced)
- `price` (decimal)
- `currency` (text)
- `is_published` (boolean)
- `created_at` (timestamp)
- `updated_at` (timestamp)

#### lessons
- `id` (uuid, PK)
- `course_id` (uuid, FK -> courses)
- `title` (text)
- `description` (text)
- `video_url` (text)
- `video_type` (enum: youtube, vimeo, upload)
- `duration` (integer) - in minutes
- `order_index` (integer)
- `is_free` (boolean)
- `created_at` (timestamp)

#### enrollments
- `id` (uuid, PK)
- `user_id` (uuid, FK -> profiles)
- `course_id` (uuid, FK -> courses)
- `status` (enum: active, completed, cancelled)
- `enrolled_at` (timestamp)
- `completed_at` (timestamp, nullable)

#### progress
- `id` (uuid, PK)
- `user_id` (uuid, FK -> profiles)
- `course_id` (uuid, FK -> courses)
- `lesson_id` (uuid, FK -> lessons)
- `is_completed` (boolean)
- `completed_at` (timestamp, nullable)

#### reviews
- `id` (uuid, PK)
- `user_id` (uuid, FK -> profiles)
- `course_id` (uuid, FK -> courses)
- `rating` (integer) - 1-5
- `comment` (text)
- `created_at` (timestamp)

#### wishlists
- `id` (uuid, PK)
- `user_id` (uuid, FK -> profiles)
- `course_id` (uuid, FK -> courses)
- `created_at` (timestamp)

#### certificates
- `id` (uuid, PK)
- `user_id` (uuid, FK -> profiles)
- `course_id` (uuid, FK -> courses)
- `course_title` (text)
- `user_name` (text)
- `certificate_number` (text)
- `issued_at` (timestamp)
- `pdf_url` (text, nullable)

## Environment Variables

Create a `.env` file in the root directory:

```env
# Supabase
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key

# Stripe (optional)
VITE_STRIPE_PUBLIC_KEY=your_stripe_public_key
```

## Setup Instructions

### 1. Clone and Install

```bash
git clone <repository-url>
cd edupro
npm install
```

### 2. Supabase Setup

1. Create a new project at [supabase.com](https://supabase.com)
2. Run the SQL schema in the Supabase SQL editor
3. Enable Google OAuth in Authentication > Providers
4. Copy your project URL and anon key

### 3. Environment Variables

```bash
cp .env.example .env
# Edit .env with your Supabase credentials
```

### 4. Run Development Server

```bash
npm run dev
```

### 5. Build for Production

```bash
npm run build
```

## Deployment on Netlify

### Option 1: Git Integration (Recommended)

1. Push your code to GitHub/GitLab/Bitbucket
2. Connect your repository to Netlify
3. Configure build settings:
   - Build command: `npm run build`
   - Publish directory: `dist`
4. Add environment variables in Netlify dashboard
5. Deploy!

### Option 2: Manual Deploy

```bash
# Build the project
npm run build

# Install Netlify CLI
npm install -g netlify-cli

# Deploy
netlify deploy --prod --dir=dist
```

### Netlify Configuration

The `netlify.toml` file is already configured with:
- SPA redirect rules
- Build settings
- Node.js version

## Multi-Language Support

The platform supports Arabic (RTL) and French (LTR):

- Language detection via browser settings
- Manual toggle in the UI
- Full RTL layout support for Arabic
- All UI text is translated

## Theme System

- Dark/Light mode toggle
- System preference detection
- Preference saved in localStorage
- Smooth transitions between themes

## YouTube Integration

- Automatic URL parsing for YouTube videos
- Responsive embedded player
- Support for standard YouTube URLs
- Optimized for all screen sizes

## Certificate Generation

- Modern, attractive certificate design
- Includes student name, course title, completion date
- Unique certificate number
- PDF download capability
- Share functionality

## Payment Integration (Ready)

The platform is structured for Stripe integration:
- Payment form components ready
- Webhook handling prepared
- Subscription management structure

## SEO & Performance

- Semantic HTML structure
- Meta tags for social sharing
- Lazy loading for images
- Code splitting support
- Optimized bundle size

## Security

- Row Level Security (RLS) in Supabase
- JWT token authentication
- Secure password handling
- Protected routes

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## License

MIT License
