# Airbnb Clone Web Application

This README file provides information about the web application component of the Airbnb Clone project.

## Overview

The Airbnb Clone web application is built using React and serves as the frontend for the Airbnb Clone project. It allows users to search for listings, view property details, and manage bookings.

## Project Structure

The project is organized as follows:

```
airbnb-clone/
├── apps/
│   ├── web/                # Web application
│   │   ├── src/            # Source files
│   │   │   ├── pages/      # Page components
│   │   │   ├── components/  # Reusable components
│   │   │   └── index.tsx    # Entry point for the web app
│   │   └── package.json     # Web app dependencies and scripts
│   └── mobile/             # Mobile application
├── backend/                # Backend application
├── database/               # Database migrations
└── README.md               # Root project documentation
```

## Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd airbnb-clone/apps/web
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Run the application:**
   ```bash
   npm start
   ```

## Development

- The main entry point for the web application is located in `src/index.tsx`.
- Page components can be found in the `src/pages` directory.
- Reusable components are located in the `src/components` directory.

## Contributing

Contributions are welcome! Please submit a pull request or open an issue for any enhancements or bug fixes.

## License

This project is licensed under the MIT License. See the LICENSE file for details.