# Technical Engineering Roadmap

A comprehensive web application designed to help Tier 3 college students navigate their technical engineering career paths. Built with React, TypeScript, Tailwind CSS, and Firebase.

## Features

### 🎯 Landing Page
- Interactive 3D Spline model background
- Animated "Confused?" button with hover effects
- Typewriter animations for motivational text
- Smooth transitions and modern UI

### 🔐 Authentication System
- Firebase Authentication integration
- Email verification with OTP
- Comprehensive user registration form
- Secure login/logout functionality

### 📊 Dashboard
- Personalized user dashboard
- User profile with branch and year information
- Motivational content about technical engineering
- Interactive bot section for stream selection

### 🛣️ Stream Selection
- 9 different technical engineering streams
- Detailed information for each path
- Interactive modal with smooth animations
- Comprehensive learning roadmaps

### 🎨 Modern UI/UX
- Responsive design for all devices
- Dark mode support
- Smooth animations with Framer Motion
- Beautiful gradient backgrounds
- Glassmorphism design elements

## Technical Streams Available

1. **Software Developer** 💻
2. **Data Scientist** 📊
3. **Cybersecurity Specialist** 🔒
4. **Game Design and Development** 🎮
5. **Cloud Engineer** ☁️
6. **UI/UX Designer** 🎨
7. **Product Developer** 🚀
8. **QA Engineer** 🧪
9. **QC Engineer** 🔍

## Tech Stack

- **Frontend**: React 19, TypeScript, Tailwind CSS
- **Animations**: Framer Motion
- **3D Graphics**: Spline
- **Authentication**: Firebase Auth
- **Database**: Firestore
- **Routing**: React Router DOM
- **Icons**: Lucide React
- **Build Tool**: Vite

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- Firebase project

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd my-roadmap
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Firebase Setup**
   - Create a new Firebase project at [Firebase Console](https://console.firebase.google.com/)
   - Enable Authentication (Email/Password)
   - Enable Firestore Database
   - Get your Firebase configuration

4. **Configure Firebase**
   - Open `src/contexts/AuthContext.tsx`
   - Replace the `firebaseConfig` object with your Firebase project configuration:
   ```typescript
   const firebaseConfig = {
     apiKey: "your-api-key",
     authDomain: "your-project-id.firebaseapp.com",
     projectId: "your-project-id",
     storageBucket: "your-project-id.appspot.com",
     messagingSenderId: "your-messaging-sender-id",
     appId: "your-app-id"
   };
   ```

5. **Spline 3D Model**
   - Replace the Spline scene URL in `src/components/LandingPage.tsx`:
   ```typescript
   <Spline 
     scene="https://prod.spline.design/your-spline-scene-url" 
     style={{ width: '100%', height: '100%' }}
   />
   ```

6. **Start the development server**
   ```bash
   npm run dev
   ```

7. **Open your browser**
   Navigate to `http://localhost:5173`

## Project Structure

```
src/
├── components/
│   ├── LandingPage.tsx          # Landing page with 3D model
│   ├── HomePage.tsx             # Loading and auth modal
│   ├── Dashboard.tsx            # Main dashboard
│   ├── AuthModal.tsx            # Authentication modal
│   ├── Navbar.tsx               # Navigation bar
│   ├── StreamSelectionModal.tsx # Stream selection modal
│   └── StreamInfo.tsx           # Individual stream details
├── contexts/
│   └── AuthContext.tsx          # Firebase authentication context
├── App.tsx                      # Main app component
├── main.tsx                     # App entry point
└── index.css                    # Tailwind CSS imports
```

## Features in Detail

### Authentication Flow
1. User clicks "Confused?" button on landing page
2. Loading animation simulates computer setup
3. Authentication modal appears for login/signup
4. User fills comprehensive form with personal details
5. Email verification with OTP (placeholder: use "123456")
6. Redirect to personalized dashboard

### Dashboard Features
- **User Profile**: Display name, branch, year, and languages
- **Stats Cards**: Visual representation of user information
- **Motivational Content**: Information about technical engineering
- **Interactive Bot**: Stream selection with animated modal
- **Navigation**: Dark mode toggle, notifications, brochure download

### Stream Information
Each stream includes:
- Detailed description and skills required
- Salary ranges and market demand
- Learning duration and top companies
- Step-by-step learning roadmap
- Interactive UI with animations

## Customization

### Adding New Streams
1. Add stream data to `StreamInfo.tsx`
2. Update the streams array in `Dashboard.tsx`
3. Add corresponding route in `App.tsx`

### Styling
- Modify Tailwind classes for visual changes
- Update color scheme in `tailwind.config.js`
- Customize animations in Framer Motion components

### Firebase Configuration
- Update authentication methods in `AuthContext.tsx`
- Modify Firestore collections and fields
- Add additional user data fields as needed

## Deployment

### Vercel (Recommended)
1. Install Vercel CLI: `npm i -g vercel`
2. Run: `vercel`
3. Follow the prompts to deploy

### Netlify
1. Build the project: `npm run build`
2. Upload the `dist` folder to Netlify

### Firebase Hosting
1. Install Firebase CLI: `npm i -g firebase-tools`
2. Initialize: `firebase init hosting`
3. Build: `npm run build`
4. Deploy: `firebase deploy`

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support and questions:
- Create an issue in the repository
- Contact the development team
- Check the documentation

## Roadmap

- [ ] Add more technical streams
- [ ] Implement real-time chat support
- [ ] Add progress tracking
- [ ] Create mobile app version
- [ ] Add video tutorials
- [ ] Implement AI-powered recommendations
