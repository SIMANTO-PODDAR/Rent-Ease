# Feature Workflows Overview

Rent-Ease features are strictly organized by the user role required to access them.

## End-to-End Workflow

1. **Discovery (Public)**: Any visitor can land on the homepage, browse featured properties, or search through all approved listings.
2. **Account Creation (Auth)**: A visitor decides to book or list a property, so they register for an account (becoming a Tenant by default).
3. **Property Listing (Owner)**: A user promoted to an Owner adds a new property. It defaults to a "Pending" status.
4. **Moderation (Admin)**: An Admin reviews the property and sets its status to "Approved". It now appears in public search.
5. **Booking (Tenant)**: A Tenant finds the approved property, views the details, and submits a booking request.
6. **Payment (Tenant)**: The Tenant is redirected to Stripe to pay the rent amount. The booking becomes "Paid".
7. **Approval (Owner)**: The Owner reviews the paid booking request and marks it "Approved".

## Directory Organization

This `features/` directory isolates UI workflows by the role that executes them. If a business rule spans multiple roles (like Property Status), the definitive logic lives in [Data Models](../data-models/overview.md).

- **[Public](./public/property-discovery.md)**: Features available without an account.
- **[Authentication](./authentication/auth-workflows.md)**: Login, registration, and session management.
- **[Tenant](./tenant/property-interaction.md)**: Renting, reviewing, and favoriting properties.
- **[Owner](./owner/property-management.md)**: Managing listings, approving bookings, and viewing analytics.
- **[Admin](./admin/property-moderation.md)**: Moderating the platform, managing users, and monitoring activity.
