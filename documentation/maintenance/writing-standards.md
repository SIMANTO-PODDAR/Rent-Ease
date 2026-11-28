# Writing Standards

To maintain consistency and readability across the Rent-Ease documentation suite, please adhere to the following standards.

## Markdown Formatting

- Use standard **GitHub Flavored Markdown (GFM)**.
- Use fenced code blocks with language identifiers (e.g., `json`, `javascript`).
- Use tables for structured reference data (e.g., database fields, API endpoints).
- Emphasize important warnings using blockquotes (`> **Note:**`).

## Terminology

- **Roles**: Capitalize user roles exactly as they appear in the codebase: **Tenant**, **Owner**, **Admin**.
- **Statuses**: Quote and capitalize status enums: `"Pending"`, `"Approved"`, `"Rejected"`, `"Paid"`, `"Unpaid"`.
- **System Components**: Refer to the Next.js application as "the frontend" and the Express application as "the backend".
- **Collections**: Use exact MongoDB collection names (e.g., `all-properties`, `tracking-sessions`).

## File Structure & Linking

- **Relative Links**: All links between documentation files must be relative (e.g., `../api/properties.md`). Do not use absolute URLs for internal docs.
- **Single Source of Truth**:
  - Business rules and field definitions live in `data-models/`.
  - API endpoint contracts live in `api/`.
  - Feature documents (`features/`) should cross-reference these sources rather than duplicating the information.

## Code Examples

- Do not include real secrets, API keys, or personal data in any examples.
- When demonstrating JSON payloads, use realistic placeholder data.
- Include the source file path as context when quoting implementation logic.
