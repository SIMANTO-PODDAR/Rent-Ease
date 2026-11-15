# Frontend Setup Guide

Follow these steps to run the Next.js frontend application locally.

## 1. Installation

Navigate to the frontend directory and install dependencies:

```bash
cd a10/rent-ease
npm install
```

## 2. Environment Variables

Create a `.env` file in the `rent-ease/` root directory. Use the following template, replacing values with your actual credentials:

```env
# MongoDB Connection (for better-auth)
MONGODB_URI="mongodb+srv://<user>:<password>@cluster0.mongodb.net/?retryWrites=true&w=majority"

# better-auth Configuration
BETTER_AUTH_SECRET="your_random_secure_secret_string"
BETTER_AUTH_URL="http://localhost:3000"

# Google OAuth
GOOGLE_CLIENT_ID="your_google_client_id.apps.googleusercontent.com"
GOOGLE_CLIENT_SECRET="your_google_client_secret"

# Stripe Configuration
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY="pk_test_your_publishable_key"
STRIPE_SECRET_KEY="sk_test_your_secret_key"

# Backend API URL
NEXT_PUBLIC_BASE_URL="http://localhost:5000"

# ImgBB Image Upload API Key
NEXT_PUBLIC_IMAGE_UPLOAD_API="your_imgbb_api_key"
```

## 3. Running the Development Server

Start the Next.js development server:

```bash
npm run dev
```

The application will be available at `http://localhost:3000`.

## 4. Production Build

To test the production build locally:

```bash
npm run build
npm run start
```
