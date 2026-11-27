# Booking and Payment Workflow

The booking process is a multi-step transaction involving the Tenant, the backend API, and Stripe.

## Prerequisites

- The user must be logged in.
- The user must hold the **"Tenant"** role.

## Step 1: The Booking Form

Located in `src/components/Booking/BookProperty.jsx`.

- **Trigger**: The Tenant clicks "Book Property" on the Property Detail page.
- **Form Fields**:
  - Desired Move-in Date
  - Contact Number
  - Name (pre-filled from session)
  - Email (pre-filled from session)
  - Additional Notes
- **Submission**: Fires `POST /all-bookings`.
- **Initial State**: The booking is created in the database with `bookingStatus: "Pending"` and `paymentStatus: "Unpaid"`.

## Step 2: Stripe Redirection

Immediately after the booking record is created, the flow hands off to payment.

- **Next.js API Call**: The client posts to the internal Next.js route `POST /api/payment`, passing the new `bookingId`, property title, and rent price.
- **Session Creation**: The Next.js API creates a Stripe Checkout Session (one-time payment mode) and embeds the `bookingId` in the Stripe session's metadata.
- **Redirect**: The API returns the Stripe URL, and the client redirects the user to the Stripe hosted checkout page.
- *Tracking Event*: `trackEvent("PAYMENT_STARTED")` is fired.

## Step 3: Payment Success Handling

After successful payment on Stripe, the user is redirected back to the platform at `/paymentSuccessful?session_id=...`.

- **Validation**: The page retrieves the Stripe checkout session using the `session_id` query parameter.
- **Data Extraction**: It extracts the `bookingId` from the metadata and the `payment_intent` (transaction ID).
- **Update Booking**: It fires `PATCH /all-bookings/:bookingId` to update the record:
  - `paymentStatus: "Paid"`
  - `transactionId: <payment_intent>`
- **Completion**: Displays a success receipt to the user.
- *Tracking Event*: `trackEvent("PAYMENT_COMPLETED")` is fired.

## Step 4: Awaiting Approval

At this point, the Tenant's involvement in the transaction is complete.

- The booking appears in the Tenant Dashboard as "Paid" but "Pending" approval.
- The Owner will review it (see [Owner Booking Management](../owner/booking-management.md)).
