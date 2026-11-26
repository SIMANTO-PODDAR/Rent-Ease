# Owner Analytics

The root Owner Dashboard (`/dashboard/owner`) provides a quick snapshot of the Owner's portfolio performance.

## 1. Summary Cards (`SummaryCards.jsx`)

The dashboard header displays three key metrics:

- **Total Properties**: The count of all properties belonging to this Owner, regardless of status.
- **Total Approved Bookings**: The count of bookings specifically marked as `bookingStatus: "Approved"`.
- **Total Earnings**: The sum of `amountPaid` for all bookings that are both "Approved" (by the Owner) and "Paid" (via Stripe).

## 2. Monthly Earnings Chart (`MonthlyEarningsChart.jsx`)

A Recharts-powered bar chart visualizing income over the current year.

- **Aggregation Logic**: The component iterates over the Owner's bookings. It filters for bookings that are "Approved" and "Paid".
- **Mapping**: It extracts the month from the `bookingDate` and aggregates the `amountPaid` into a 12-month array (Jan-Dec) for rendering.
