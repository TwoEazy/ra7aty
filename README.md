# Airbnb Clone Project

## Overview
This project is an Airbnb clone that aims to replicate the core functionalities of the Airbnb platform, allowing users to list, search, and book properties. The application is structured into a web application, a mobile application, and a backend service, all of which work together to provide a seamless user experience.

## Project Structure
The project is organized as follows:

```
airbnb-clone
├── apps
│   ├── web                # Web application (React)
│   ├── mobile             # Mobile application (React Native)
├── backend                # Backend service (Node.js + Express)
├── database               # Database migrations and setup
├── .gitignore             # Git ignore file
├── package.json           # Root package.json for overall project
├── README.md              # Root README file
└── airbnb_clone_plan.md   # Project plan and features
```

## Setup Instructions

### Prerequisites
- Node.js (version 14 or higher)
- npm (Node Package Manager)
- PostgreSQL (for the backend database)

### Installation
1. Clone the repository:
   ```
   git clone <repository-url>
   cd airbnb-clone
   ```

2. Install dependencies for the backend:
   ```
   cd backend
   npm install
   ```

3. Install dependencies for the web application:
   ```
   cd apps/web
   npm install
   ```

4. Install dependencies for the mobile application:
   ```
   cd apps/mobile
   npm install
   ```

### Running the Applications
- **Backend**: 
  ```
  cd backend
  npm start
  ```

- **Web Application**: 
  ```
  cd apps/web
  npm start
  ```

- **Mobile Application**: 
  ```
  cd apps/mobile
  npm start
  ```

## Features
- User authentication (registration, login, social logins)
- Property listings with detailed information
- Booking system with calendar integration
- Search and filtering capabilities
- Payment integration with Stripe
- Messaging system between hosts and guests
- Reviews and ratings for properties

## Contributing
Contributions are welcome! Please open an issue or submit a pull request for any enhancements or bug fixes.

## License
This project is licensed under the MIT License. See the LICENSE file for details.