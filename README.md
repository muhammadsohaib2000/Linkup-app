# LinkUp

## Overview
LinkUp is a social networking application designed to connect people with similar interests and activities. The platform allows users to create profiles, search for other users, engage in activities together, and communicate through a messaging system.

## Tech Stack

### Frontend
- **Next.js**: React framework for server-side rendering and static site generation
- **React**: JavaScript library for building user interfaces
- **CSS Modules**: For component-scoped styling

### Backend & Infrastructure
- **Firebase**: 
  - Authentication: For user registration and login
  - Realtime Database: For storing and syncing user data
  - Storage: For storing user profile images and other media
  - Analytics: For tracking user engagement

### Additional Libraries
- **Axios**: For HTTP requests
- **React Icons**: For UI icons
- **React Select**: For enhanced select inputs

## Features

### User Authentication
- Email/password registration and login
- Session management with persistent user sessions

### Profile Management
- Profile creation with personal information
- Profile editing capabilities
- Profile image upload

### User Search
- Search for other users based on various criteria
- View other user profiles

### Activities
- Browse and join activities
- Create new activities
- Match with users based on activity preferences

### Messaging System
- Real-time messaging between users
- Inbox for managing conversations

## Getting Started

### Prerequisites
- Node.js 18 or later
- Firebase account

### Installation
1. Clone the repository
```bash
git clone <repository-url>
```

2. Install dependencies
```bash
npm install
```

3. Set up environment variables
Create a `.env.local` file with your Firebase configuration:
```
NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_auth_domain
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_DATABASE_URL=your_database_url
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_storage_bucket
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=your_measurement_id
```

4. Run the development server
```bash
npm run dev
```

5. Open [http://localhost:3000](http://localhost:3000) in your browser

## Building for Production

```bash
npm run build
npm run start
```

## Project Structure
- `/components`: React components organized by feature
- `/context`: React context for state management
- `/lib`: Utility functions and configuration
- `/pages`: Next.js pages and routes
- `/public`: Static assets
- `/styles`: Global styles
