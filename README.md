# Grama-Angana – Community Space Manager

Grama-Angana is a sophisticated, AI-powered village management application designed to bridge the gap between citizens and community resources. Built specifically for village panchayats, it streamlines the booking of community halls, promotes local events, and fosters a collaborative spirit through maintenance crowdfunding.

## Key Features

- **Splash Screen**: Engaging entrance with community-focused messaging.
- **Unified Auth**: Secure login powered by Firebase, supporting role-based access for Citizens and Admins.
- **Smart Dashboard**: A modern, tile-based interface providing quick access to all village services.
- **Intelligent Calendar**: 
  - Real-time availability tracking.
  - **AI Conflict Detection**: Powered by Gemini 3, analyzing booking requests against historical data to ensure smooth scheduling and suggest alternatives.
- **Event Board**: 
  - Centralized feed for community news, health camps, and workshops.
  - **AI Content Generator**: Helps admins create inviting event descriptions in seconds.
- **Maintenance Jar**: 
  - Interactive crowdfunding system for village hall repairs (e.g., fan fixes, new chairs).
  - Animated progress bars and real-time contributor tracking.
- **Key Holder Directory**: Integrated contact system for authorized personnel with live availability status.
- **Admin Hub**: Advanced analytics using `recharts` to track hall usage and manage community requests.

## Tech Stack

- **Frontend**: React 19, TypeScript, Tailwind CSS (Design Guidelines compliant).
- **Backend**: Firebase (Auth, Firestore).
- **AI Engine**: Google Gemini 3 (via @google/genai).
- **Animations**: Framer Motion for smooth transitions.
- **Data Viz**: Recharts for administrative analytics.

## Future Enhancements

1. **Digital Payments**: Integration of UPI/Gateways directly into the Maintenance Jar for seamless contributions.
2. **Push Notifications**: Real-time alerts for booking approvals and emergency village meetings.
3. **Multi-language Support**: Expanding the UI to include local regional languages (Hindi, Kannada, Telugu, etc.).
4. **Energy Monitoring**: Integrating IoT sensors to track hall electricity usage and water levels.

## Implementation Details

This application is built as a highly responsive web-app (PWA ready), adhering to safe server-side practices while providing a desktop-first precision with mobile-first code. 

**Developed with ❤️ for Village Communities.**
