# Booking Management (Owner)

Owners must review and approve booking requests made by Tenants for their properties.

## 1. Viewing Booking Requests (`/dashboard/owner/booking-requests`)

- **Data Source**: Fetches `GET /owner-bookings/:ownerId`. (This retrieves all bookings associated with properties owned by this user).
- **Display (`BookingRequestsTable.jsx`)**: A table showing the Tenant's name, email, contact number, desired move-in date, payment status, and current approval status.
- **Context**: Owners can view the "Additional Notes" provided by the Tenant during the booking process to help inform their decision.

## 2. Approving or Rejecting a Booking

The "Action" column contains dropdowns for managing the booking lifecycle.

- **Approve**: Changes the `bookingStatus` to "Approved". Fires `PATCH /all-bookings/:bookingId`.
- **Reject**: Changes the `bookingStatus` to "Rejected". Fires `PATCH /all-bookings/:bookingId`.

## Dependency on Payment Status

The Owner's approval workflow is technically independent of the Tenant's payment workflow on Stripe. However, Owners are expected to check the `paymentStatus` column (which will show "Paid" if the Stripe transaction completed) before deciding to Approve a booking.
