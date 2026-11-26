# Authentication Workflows

All authentication is powered by `better-auth`. The workflows described here apply to all user roles.

## 1. The Authentication Portal (`/authentication`)

This page (`src/app/(auth)/authentication/page.jsx`) is a unified portal handling both login and registration.

- **Mode Toggle**: A client-side state (`userSelectedMode`) toggles the view between Login and Register. It can be initialized via the URL query parameter `?mode=register`.
- **Layout**: Uses a specialized layout (`(auth)/layout.js`) that hides the main navigation bar and footer to minimize distractions during auth.

## 2. Registration Flow (`RegisterForm.jsx`)

- **Fields**: Name, Email, Password, and Profile Image.
- **Image Upload**: Users can optionally upload a profile picture. The `ProfileImageUpload.jsx` component uploads the file directly to ImgBB (using `NEXT_PUBLIC_IMAGE_UPLOAD_API`) and returns the URL before the form is submitted.
- **Submission**: Calls `authClient.signUp.email()`.
- **Role Assignment**: The backend adapter assigns the default role of **"Tenant"** upon successful creation. (See [Users Data Model](../../data-models/users.md)).

## 3. Login Flow (`LoginForm.jsx`)

- **Email/Password**: Standard credential login via `authClient.signIn.email()`.
- **Google OAuth**: Users can click the Google login button (`GoogleLoginButton.jsx`), which triggers `authClient.signIn.social({ provider: "google" })`.
- **Redirect**: Upon successful login, the user is typically redirected to the homepage (`/`).

## 4. Session & Token Management

Once authenticated:

- **Cookies**: `better-auth` sets an HTTP-only cookie to maintain the session across page reloads.
- **JWT Generation**: The `jwt()` plugin running on the frontend issues a token.
- **API Requests**: When the frontend needs to call the Express backend, it retrieves the raw JWT string via `authClient.token()` (client-side) or `getUserToken.js` (server-side) and attaches it as a `Bearer` token.

## 5. Logout Flow

Initiated from the `Navbar.jsx` component.

- **Tracking Event**: Fires a `"LOGOUT"` tracking event to the Activity Monitor.
- **Sign Out**: Calls `authClient.signOut()`.
- **Redirect**: Reloads the window and redirects to `/`.
