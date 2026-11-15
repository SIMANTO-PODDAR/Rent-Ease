# Deployment Guide

Both the frontend and backend of Rent-Ease are optimized for deployment on Vercel.

## Backend Deployment (Express)

1. Import the `rent-ease-server` directory into a new Vercel project.
2. Vercel will automatically detect the `vercel.json` file, which configures the Node.js runtime and routes all requests to `index.js`.
3. Configure the Environment Variables:
   - `MONGODB_URI`
   - `CLIENT_URL` (Set this to the anticipated production URL of your frontend).
4. Deploy the project. Note the resulting deployment URL.

## Frontend Deployment (Next.js)

1. Import the `rent-ease` directory into a new Vercel project.
2. Vercel will auto-detect the Next.js framework.
3. Configure the Environment Variables (from `setup/frontend-setup.md`), ensuring you update the following for production:
   - `BETTER_AUTH_URL`: Your actual Vercel frontend URL.
   - `NEXT_PUBLIC_BASE_URL`: The URL of your deployed backend.
4. Deploy the project.

## Post-Deployment Check

After both are deployed, ensure that the backend's `CLIENT_URL` accurately matches the frontend's domain so that CORS policies and the JWKS fetching mechanism function correctly. If you changed the frontend domain, you must redeploy the backend to pick up the new `CLIENT_URL`.
