# Platform Ledger (Admin)

The Admin dashboard provides global views of all bookings and financial transactions on the platform.

## 1. All Bookings (`/dashboard/admin/all-bookings`)

- **Data Source**: Fetches `GET /all-bookings`.
- **Purpose**: Provides oversight of the booking approval process between Tenants and Owners.
- **Display**: Shows Tenant info, Owner info, Property name, and current `bookingStatus` (Pending, Approved, Rejected).

## 2. Transactions (`/dashboard/admin/transactions`)

- **Data Source**: Also fetches `GET /all-bookings`.
- **Purpose**: Serves as the financial ledger for Stripe payments.
- **Display**: Focuses on the financial fields: `amountPaid`, `paymentStatus`, and `transactionId`.
- **Note on Filtering**: The UI queries `/all-bookings` but currently applies no hard filter for `paymentStatus: "Paid"`. This means unpaid bookings will appear on this page with a "transactionId" rendered as `N/A`.
