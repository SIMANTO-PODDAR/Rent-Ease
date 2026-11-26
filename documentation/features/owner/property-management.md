# Property Management (Owner)

Owners are responsible for creating and maintaining property listings.

## Route Protection

All routes under `/dashboard/owner/*` are guarded by a server-side layout (`src/app/dashboard/owner/layout.js`) that executes `verifyRole("Owner")`.

## 1. Adding a Property (`/dashboard/owner/add-property`)

- **Form Interface**: Owners fill out details including Title, Type, Rent Price, Bedrooms, Bathrooms, Size, Amenities, and Extra Features.
- **Image Handling**: When a user selects an image and submits, the file is uploaded to ImgBB using the `NEXT_PUBLIC_IMAGE_UPLOAD_API` key. The returned URL is included in the payload.
- **Submission**: Fires `POST /all-properties`.
- **Status Lifecycle**: The backend forces the initial `status` to **"Pending"**. (See [Roles & Permissions](../../roles/readme.md) for how status affects visibility).

## 2. Viewing My Properties (`/dashboard/owner/my-properties`)

- **Data Source**: Fetches `GET /owner-properties/:ownerId`.
- **Display (`OwnerPropertyTable.jsx`)**: A paginated table showing all properties owned by the user.
- **Feedback Visibility**: If an Admin rejected a property, its status shows as "Rejected" and an info icon appears. Hovering/clicking reveals the `rejectionFeedback` provided by the Admin.

## 3. Updating a Property

- **Action**: From the My Properties table, an Owner clicks the Edit icon.
- **Form (`PropertyUpdateBtn.jsx`)**: Opens a modal populated with the property's current data.
- **Submission**: Fires `PATCH /all-properties/:propertyId`.
- **Lifecycle Reset**: **Crucially, when an Owner updates a property, the backend automatically resets its status back to "Pending" and clears any existing `rejectionFeedback`.** The property must be re-reviewed by an Admin.

## 4. Deleting a Property

- **Action**: From the My Properties table, an Owner clicks the Trash icon.
- **Warning**: A SweetAlert2 confirmation modal prevents accidental deletion.
- **Submission**: Fires `DELETE /all-properties/:propertyId`.
