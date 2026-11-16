# User Management (Admin)

Admins can view all registered accounts and modify their roles.

## 1. Viewing Users (`/dashboard/admin/all-users`)

- **Data Source**: Fetches `GET /all-user`.
- **Display (`UsersTable.jsx`)**: A paginated table listing user names, emails, signup dates, and current roles.

## 2. Modifying Roles

Admins use dropdowns in the table to change a user's role.

- **Promotion**: Promoting a user from "Tenant" to "Owner" grants them access to the Owner Dashboard and the ability to list properties.
- **Demotion**: Demoting a user from "Owner" to "Tenant" revokes their listing capabilities.
- **Submission**: Fires `PATCH /all-user/:userId` with `{ role: "NewRole" }`.

## 3. Admin Protection

The UI and backend restrict role modifications that would compromise the platform:

- Admins cannot change the role of another Admin.
- The Admin role itself cannot be selected from the dropdown (a user cannot be promoted to Admin via the UI).
