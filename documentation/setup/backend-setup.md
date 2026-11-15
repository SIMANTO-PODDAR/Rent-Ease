# Backend Setup Guide

Follow these steps to run the Express backend server locally.

## 1. Installation

Navigate to the backend directory and install dependencies:

```bash
cd a10/rent-ease-server
npm install
```

## 2. Environment Variables

Create a `.env` file in the `rent-ease-server/` root directory:

```env
# MongoDB Connection
MONGODB_URI="mongodb+srv://<user>:<password>@cluster0.mongodb.net/?retryWrites=true&w=majority"

# Allowed Frontend Origins (CORS & JWKS targeting)
CLIENT_URL="http://localhost:3000"

# Port (Optional, defaults to 5000 if not specified internally)
PORT=5000
```

_Note: The `CLIENT_URL` can be a comma-separated list if you have multiple frontend origins._

## 3. Startup Dependency (JWKS)

**Important:** The backend fetches the public JSON Web Key Set (JWKS) from the frontend URL (`CLIENT_URL/api/auth/jwks`) upon startup.

Therefore, **the frontend development server MUST be running** before you start the backend, or the backend will fail to initialize its JWT validation mechanisms.

## 4. Running the Server

Start the Express server:

```bash
node index.js
```

The server will be available at `http://localhost:5000`.
