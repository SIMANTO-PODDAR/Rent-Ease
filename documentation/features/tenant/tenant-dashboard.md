# Tenant Dashboard

The Tenant Dashboard (`/dashboard/tenant`) provides the user with a centralized view of their account, bookings, and saved properties.

## Route Protection

All routes under `/dashboard/tenant/*` are guarded by a server-side layout (`src/app/dashboard/tenant/layout.js`) that executes `verifyRole("Tenant")`. Unauthorized access results in a redirect to `/unauthorized`.

## 1. Profile Overview (`/dashboard/tenant`)

- **Component**: `page.jsx` (TenantProfile)
- **Content**: Displays the user's name, email, verified status, member-since date, and role badge.
- **Actions**: Contains placeholder buttons for "Update Profile" (UI only) and "Return Home".

## 2. My Bookings (`/dashboard/tenant/my-bookings`)

- **Component**: `BookingTable.jsx`
- **Data Source**: Fetches `GET /tenant-bookings/:tenantId`.
- **Display**: A table listing all properties the Tenant has attempted to book.
- **Key Indicators**:
  - **Payment Status**: Shows whether the Stripe transaction was completed ("Paid" vs "Unpaid").
  - **Approval Status**: Shows whether the Owner has approved the stay ("Pending", "Approved", "Rejected").

## 3. My Favorites (`/dashboard/tenant/my-favorites`)

- **Component**: `FavoritesTable.jsx`
- **Data Source**: Fetches `GET /all-favorites/:userId`.
- **Display**: A grid of property cards representing saved listings.
- **Interaction**: Tenants can click a "Remove" button on any card, which fires `DELETE /all-favorites/:itemId` and removes the card from the UI.
