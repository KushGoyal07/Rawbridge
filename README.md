# RWABridge Application

RWABridge is a full-stack application for tokenizing and managing Real-World Assets (RWA) on the blockchain. The platform provides features for asset tokenization, investment simulation, and a marketplace for trading tokenized assets.

## Project Structure

The project is divided into two main components:
- Frontend (Next.js)
- Backend (Node.js/Express)

### Tech Stack

- **Frontend:**
  - Next.js
  - TypeScript
  - TailwindCSS
  - NextAuth.js for authentication

- **Backend:**
  - Node.js
  - Express.js
  - MongoDB (assumed from model structure)
  - JWT Authentication

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- Docker and Docker Compose
- MongoDB instance (if running without Docker)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/KushGoyal07/Rawbridge.git
cd rwabridge-app-main
```

2. Install dependencies for both frontend and backend:
```bash
# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install
```

### Running with Docker

The application can be run using Docker Compose:

```bash
docker-compose up --build
```

This will start both the frontend and backend services.

### Running Locally

1. Start the backend server:
```bash
cd backend
npm start
```

2. Start the frontend development server:
```bash
cd frontend
npm run dev
```

## Features

- **User Authentication**
  - Registration and login functionality
  - Secure JWT-based authentication

- **Asset Tokenization**
  - Simulate the tokenization of real-world assets
  - Manage tokenized assets

- **Investment Simulation**
  - Simulate investment scenarios
  - Analyze potential returns

- **Marketplace**
  - Browse available tokenized assets
  - Trade assets (simulated)

## Project Structure

```
├── backend/                 # Backend server
│   ├── controllers/         # Request handlers
│   ├── middleware/         # Custom middleware
│   ├── models/            # Database models
│   ├── routes/            # API routes
│   └── tests/             # Backend tests
│
├── frontend/               # Frontend application
│   ├── src/
│   │   ├── app/          # Next.js pages
│   │   ├── components/   # React components
│   │   └── tests/        # Frontend tests
│   └── public/           # Static files
```

## Testing

Run tests for the backend:
```bash
cd backend
npm test
```

Run tests for the frontend:
```bash
cd frontend
npm test
```

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contact

Project Link: [https://github.com/KushGoyal07/Rawbridge](https://github.com/KushGoyal07/Rawbridge)
