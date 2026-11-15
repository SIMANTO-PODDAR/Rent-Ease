# Setup Prerequisites

Before running the Rent-Ease platform locally, ensure you have the following software and accounts configured.

## Software Requirements

- **Node.js**: Recommended v18+ (compatible with Next.js 14/15/16).
- **npm** or **yarn**: For package management.
- **Git**: For version control.

## External Services & Accounts

You will need accounts and API keys for the following services:

1. **MongoDB Atlas**

   - Create a free cluster.
   - Obtain the connection string (URI).
   - Ensure your IP address is whitelisted in the Network Access settings.

2. **Stripe**

   - Create a Stripe developer account.
   - Obtain the **Publishable Key** and **Secret Key**.

3. **Google Cloud Console**

   - Create a project.
   - Configure the OAuth consent screen.
   - Create OAuth 2.0 Client IDs (Web application).
   - Add authorized redirect URIs: `http://localhost:3000/api/auth/callback/google`.
   - Obtain the **Client ID** and **Client Secret**.

4. **ImgBB**

   - Create an account.
   - Generate an API key for image uploads.

5. **better-auth Secret**
   - You need a secure random string (e.g., generated via `openssl rand -base64 32`) to sign session cookies.
