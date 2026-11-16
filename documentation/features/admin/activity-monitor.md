# Activity Monitor (Admin)

The Activity Monitor (`/dashboard/admin/activity-monitor`) provides a real-time, comprehensive view of user and guest behavior across the Rent-Ease platform.

## 1. Real-Time Stats Bar

Displays aggregate numbers of current platform activity.

- **Data Source**: `GET /admin/tracking-stats`.
- **Metrics**: "Active Now" (sessions pinged within the last 1 minute), breakdown of active Guests, Tenants, and Owners.

## 2. Session Table (`ActivityMonitorClient.jsx`)

A data grid displaying all active browser sessions.

- **Data Source**: Fetches `GET /admin/tracking-sessions`.
- **Filters**: Admins can filter the table by Role (Guest, Tenant, Owner, All) and Status (Active, Expired, All).
- **Displayed Data**: User ID/Email (if logged in), Role, Device (Browser/OS icon), Location (City, Country from Vercel edge), Entry Page, Current Page, and Time on Site.

## 3. Session Detail Drawer (`SessionDetailDrawer.jsx`)

Clicking on a row in the Session Table opens a detailed side drawer for that specific session.

- **Route History**: Displays a timeline of the user's path through the app (e.g., `/` -> `/all-properties` -> `/all-properties/[id]`).
- **Activity Events**: Fetches `GET /admin/tracking-activities/:sessionId`. Displays a chronological list of discrete events fired by the user during this session, such as:
  - `PROPERTY_VIEW`
  - `PAYMENT_STARTED`
  - `LOGOUT`
- **Technical Details**: Displays the user's raw IP address, raw user agent string, and exact geographic coordinates if available.

For details on how the client captures and sends this data, refer to the [Tracking Architecture](../../architecture/frontend.md) and [Data Models](../../data-models/tracking.md).
