# Rid - Uber Clone Ride-Hailing Application

A feature-rich ride-hailing application clone that mimics core Uber functionality, supporting both rider and driver interfaces with real-time location tracking, chat functionality, and comprehensive ride management.

## 📱 Screenshots
> Add screenshots here

## 🎥 Demo
> Add demo video/GIF here

## 📖 Description

Rid is a full-featured ride-hailing platform built with Flutter that provides seamless transportation services connecting riders with drivers. The application features real-time GPS tracking, in-app messaging, payment integration, and a comprehensive rating system. Built with scalability and user experience in mind, Rid offers all the essential features expected from modern ride-hailing apps.

## ✨ Features

### For Riders
- **Real-time Ride Booking**: Request rides with live driver tracking
- **Location Services**: Smart pickup and drop-off location selection
- **Live Tracking**: Track driver location in real-time on map
- **Fare Estimation**: Upfront pricing before booking
- **Multiple Payment Options**: Cash, card, and digital wallet support
- **Ride History**: Complete history of past rides
- **Driver Rating**: Rate drivers and provide feedback
- **In-app Chat**: Communicate with drivers through built-in messaging
- **Quick Messages**: Pre-defined quick message templates
- **Emergency SOS**: Quick access to emergency contacts
- **Ride Sharing**: Share ride details with friends and family

### For Drivers
- **Driver Dashboard**: Comprehensive earnings and performance overview
- **Accept/Reject Rides**: Control over ride requests
- **Navigation Integration**: Turn-by-turn navigation to pickup and destinations
- **Earnings Tracker**: Real-time earnings and trip history
- **Document Management**: Upload and manage driver documents
- **Schedule Management**: Set availability and working hours
- **Rating System**: Build reputation through rider ratings
- **Offline Mode**: Toggle availability on/off

### Admin Features
- **User Management**: Manage riders and drivers
- **Ride Monitoring**: Real-time monitoring of all active rides
- **Payment Management**: Transaction tracking and dispute resolution
- **Analytics Dashboard**: Platform-wide performance metrics
- **Document Verification**: Verify driver documents and credentials

## 🛠 Tech Stack

- **Framework**: Flutter 3.6+
- **Language**: Dart
- **State Management**: Provider & Riverpod
- **Backend**: AWS Amplify
  - Cognito (Authentication)
  - AppSync (GraphQL API)
  - Lambda Functions
  - DynamoDB
  - S3 (Storage)
- **Maps**: Google Maps Flutter
- **Location**: Geolocator
- **Real-time Communication**: WebSockets
- **Authentication**: Firebase Auth (Alternative) / AWS Cognito
- **Database**: Cloud Firestore / DynamoDB
- **Payment Gateway**: Stripe Integration
- **SMS**: Twilio (OTP Verification)
- **Notifications**: Firebase Cloud Messaging

## 🏗 Architecture

### Clean Architecture Pattern
```
lib/
├── main.dart
├── screens/
│   ├── auth/              # Authentication screens
│   │   ├── login_screen.dart
│   │   ├── otp_screen.dart
│   │   └── profile_setup_screen.dart
│   ├── home/              # Main app screens
│   │   ├── home.dart
│   │   └── ride_request_sheet.dart
│   ├── ride/              # Ride management
│   │   ├── ride_details_screen.dart
│   │   └── cancel_ride_screen.dart
│   ├── driver/            # Driver-specific screens
│   │   ├── driver_home_screen.dart
│   │   ├── documents_screen.dart
│   │   └── scheduling_screen.dart
│   ├── chat/              # Messaging
│   │   ├── chat_screen.dart
│   │   └── quick_messages_screen.dart
│   ├── history/           # Ride history
│   │   ├── ride_history_screen.dart
│   │   └── history_ride_details_screen.dart
│   ├── payment/           # Payment screens
│   │   └── payment_screen.dart
│   ├── profile/           # User profile
│   │   └── profile_screen.dart
│   ├── rating/            # Rating system
│   │   └── rate_ride_screen.dart
│   ├── navigation/        # Navigation
│   │   ├── navigation_screen.dart
│   │   └── route_options_screen.dart
│   ├── notifications/     # Notifications
│   │   ├── notifications_screen.dart
│   │   └── notification_settings_screen.dart
│   ├── settings/          # Settings
│   │   └── settings_screen.dart
│   ├── help/              # Support
│   │   └── help_screen.dart
│   └── about/             # About app
│       └── about_screen.dart
├── models/                # Data models
├── services/              # Business logic
│   ├── auth_service.dart
│   ├── ride_service.dart
│   ├── location_service.dart
│   └── payment_service.dart
├── providers/             # State management
├── widgets/               # Reusable widgets
└── utils/                 # Helper functions
    └── app_file_navigation_service.dart
```

### Backend Architecture (AWS)
- **API Gateway**: REST & WebSocket endpoints
- **Lambda Functions**: Business logic (Node.js/TypeScript)
- **Database**: 
  - PostgreSQL (RDS) - Main data
  - Redis - Caching & real-time features
- **Storage**: S3 for documents and images
- **Authentication**: Cognito for user management

### Database Schema
```sql
-- Users (riders and drivers)
users (id, role, email, phone, name, profile_photo, rating, created_at)

-- Driver details
driver_details (user_id, vehicle_type, vehicle_number, license_number, 
                is_active, current_location, last_location_update)

-- Rides
rides (id, rider_id, driver_id, status, pickup_location, dropoff_location,
       pickup_address, dropoff_address, fare, distance, start_time, end_time)

-- Payments
payments (id, ride_id, amount, status, payment_method, transaction_id)
```

## 👨‍💻 My Role & Contributions

**Position**: Lead Developer & System Architect

### Key Responsibilities
- Architected complete application from scratch using clean architecture principles
- Designed and implemented both rider and driver mobile applications
- Built scalable backend infrastructure using AWS Amplify and serverless architecture
- Developed real-time location tracking and driver-rider matching algorithm
- Integrated payment gateway (Stripe) for secure transactions
- Implemented in-app chat system with WebSockets
- Created comprehensive analytics dashboard
- Led development team of 3 developers

### Technical Contributions
- Designed GraphQL schema for efficient API queries
- Implemented real-time location updates using WebSockets
- Built intelligent driver-rider matching algorithm based on proximity and ratings
- Developed fare calculation system with surge pricing
- Created secure authentication flow with OTP verification
- Implemented offline-first architecture for better UX
- Optimized map performance for smooth real-time tracking
- Built comprehensive testing suite (unit, widget, integration tests)

### System Features Developed
- Complete authentication system (Phone OTP, Profile setup)
- Real-time GPS tracking with Google Maps integration
- Driver-rider matching algorithm
- In-app messaging system
- Payment processing integration
- Rating and review system
- Ride history and analytics
- Document verification system for drivers
- Push notification system

## 🚀 Getting Started

### Prerequisites
```bash
flutter --version  # Flutter 3.6 or higher
dart --version     # Dart 3.6 or higher
```

### Installation

1. Clone the repository
```bash
git clone https://github.com/yourusername/rid.git
cd rid
```

2. Install dependencies
```bash
flutter pub get
```

3. Configure environment variables
Create a `.env` file with necessary API keys

4. Set up backend
- Configure AWS Amplify
- Set up Google Maps API
- Configure Stripe API keys

5. Run the app
```bash
flutter run
```

## 📝 Environment Setup

Create a `.env` file:
```env
GOOGLE_MAPS_API_KEY=your-google-maps-key
STRIPE_PUBLISHABLE_KEY=your-stripe-key
TWILIO_ACCOUNT_SID=your-twilio-sid
TWILIO_AUTH_TOKEN=your-twilio-token
AWS_REGION=your-aws-region
```

## 📦 Dependencies

Key dependencies:
- `amplify_flutter` - AWS Amplify integration
- `amplify_api` - GraphQL API
- `amplify_auth_cognito` - Authentication
- `google_maps_flutter` - Map integration
- `geolocator` - Location services
- `pin_code_fields` - OTP input
- `country_code_picker` - Phone number input
- `provider` - State management
- `web_socket_channel` - Real-time communication

## 🔐 Security Features

- Phone number verification with OTP
- Secure token-based authentication
- Encrypted data transmission
- PCI-compliant payment processing
- Background check integration for drivers
- Real-time ride tracking for safety
- Emergency SOS feature

## 📊 Performance Optimization

- Lazy loading of map markers
- Efficient image caching
- Network request optimization
- Background location updates optimization
- Memory management for long-running sessions
- Database query optimization

## 🎯 Business Logic

### Fare Calculation
```typescript
fare = baseFare + (distance × perKmRate) + (duration × perMinRate) × demandMultiplier × serviceFee
```

### Driver Matching Algorithm
- Finds drivers within 5km radius
- Filters by minimum rating (4.0)
- Sorts by proximity to rider
- Considers driver availability and acceptance rate

## 🚀 Future Enhancements

- Multi-language support
- Dark mode
- Ride scheduling
- Ride sharing (carpooling)
- Loyalty program
- Advanced analytics for drivers
- Driver heat maps
- Accessibility features

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📄 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](../LICENSE) file for details.

## 📧 Contact

**Developer**: Shoeb
**Project Link**: [https://github.com/yourusername/rid](https://github.com/yourusername/rid)

---

Built with ❤️ using Flutter
