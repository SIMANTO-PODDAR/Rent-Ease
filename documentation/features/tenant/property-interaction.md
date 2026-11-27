# Property Interaction (Tenant)

This document covers how a logged-in Tenant interacts with a property listing.

## 1. Accessing Property Details (`/all-properties/[id]`)

- **Authentication Required**: The route `/all-properties/[id]` is guarded. Unauthenticated users are redirected to `/authentication` by the `proxy.js` middleware. If they bypass the middleware, the backend `verifyUserToken` will reject the request, resulting in a "Property Not Found" UI.
- **Component**: `src/app/(pages)/all-properties/[id]/page.jsx`.
- **Data Displayed**: Full description, all amenities, extra features, owner contact info (name/email), and the Property Actions panel.

## 2. Property Actions (`PropertyActions.jsx`)

This component houses interactive elements available only to Tenants. It verifies the user's role on the client side before allowing interaction.

### Managing Favorites

- **State**: The component calls `GET /all-favorites/:userId` on mount to check if the property is already favorited, turning the heart icon red if true.
- **Add to Favorites**: Clicking the heart fires `POST /all-favorites`. The backend prevents duplicate entries.
- **Remove from Favorites**: Clicking again fires `DELETE /all-favorites/:favoriteId`.

### Submitting Reviews

- **Form**: Tenants can select a 1-5 star rating (hover state supported) and enter a text review.
- **Submission**: Fires `POST /all-reviews`. The tenant's name and image are snapshotted from their current session into the review document.
- **Display**: Reviews are immediately displayed via the adjacent `PropertyReviews.jsx` component, which fetches `GET /all-reviews/:id`.

## 3. Tracking Integration

When a user visits a property detail page, the `PropertyActions.jsx` component explicitly fires a tracking event:
`trackEvent("PROPERTY_VIEW", { propertyId })`.
