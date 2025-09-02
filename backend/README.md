# Airbnb Clone Backend

## Overview
This is the backend for the Airbnb clone project. It is built using Node.js and Express, providing a RESTful API for the web and mobile applications.

## Project Structure
- **src/**: Contains the source code for the backend application.
  - **controllers/**: Handles incoming requests and responses.
  - **models/**: Defines the data models and interacts with the database.
  - **routes/**: Contains the API route definitions.
  - **services/**: Contains business logic and data manipulation functions.
  - **app.ts**: The main entry point for the application.

## Setup Instructions

### Prerequisites
- Node.js (version 14 or higher)
- PostgreSQL (or your preferred database)

### Installation
1. Clone the repository:
   ```
   git clone <repository-url>
   cd airbnb-clone/backend
   ```

2. Install dependencies:
   ```
   npm install
   ```

3. Set up your database and update the connection settings in the environment configuration.

### Running the Application
To start the backend server, run:
```
npm start
```

### API Documentation
Refer to the API documentation for details on available endpoints and their usage.

## Testing
To run tests, use:
```
npm test
```

## License
This project is licensed under the MIT License. See the LICENSE file for details.