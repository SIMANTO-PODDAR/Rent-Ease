# Property Moderation (Admin)

Admins control the quality of the platform by moderating all property listings.

## Route Protection

All routes under `/dashboard/admin/*` are guarded by a server-side layout (`src/app/dashboard/admin/layout.js`) that executes `verifyRole("Admin")`.

## 1. Viewing All Properties (`/dashboard/admin/all-properties`)

- **Data Source**: Fetches `GET /all-properties/admin`. This unique endpoint returns ALL properties in the database, bypassing the "Approved only" filter applied to public searches.
- **Display (`AllPropertiesTable.jsx`)**: A paginated table showing the property details, owner info, and current status.

## 2. Approving a Property (`ApproveBtn.jsx`)

- **Action**: Clicking the "Approve" (Checkmark) button.
- **Submission**: Fires `PATCH /all-properties/:propertyId` with `{ status: "Approved" }`.
- **Result**: The property becomes visible in public search results.

## 3. Rejecting a Property (`RejectBtn.jsx`)

- **Action**: Clicking the "Reject" (X) button opens a required Feedback Modal.
- **Feedback**: The Admin must type a reason for rejection (max 250 characters).
- **Submission**: Fires `PATCH /all-properties/:propertyId` with `{ status: "Rejected", rejectionFeedback: "..." }`.
- **Result**: The property remains hidden from the public. The Owner will see the rejection status and the feedback text on their dashboard, prompting them to fix the listing. (See [Owner Property Management](../owner/property-management.md)).

## 4. Fallback Actions

As a last resort, Admins have full CRUD access.

- **Update**: An Admin can edit a property's details directly. Unlike Owner updates, an Admin update does *not* reset the status to "Pending".
- **Delete**: An Admin can permanently delete any property from the database.
