# Property Discovery & Search

This document covers the public-facing property browsing experience. No authentication is required for any feature listed here.

## 1. Homepage Featured Properties

The homepage displays a carousel/grid of featured properties (`src/Sections/FeaturedProperties.jsx`).

- **Data Source**: Fetches `GET /featured-properties`.
- **Display**: Renders a maximum of 6 properties that are explicitly marked as "Approved".
- **Interaction**: Clicking a property card redirects the user to `/all-properties/[id]`. Note that the detail page *does* require authentication (see [Property Interaction](../tenant/property-interaction.md)).

## 2. All Properties Listing Page (`/all-properties`)

The primary property discovery page (`src/app/(pages)/all-properties/page.jsx`).

- **Data Source**: Fetches `GET /all-properties` (only returns "Approved" properties).
- **Pagination**: The frontend forces `limit=9` per page via search parameters.
- **Empty State**: If no properties match the search criteria, a "No Properties Found" placeholder is shown.

## 3. Search & Filter (`PropertyFilter.jsx`)

A client-side component that updates the URL search parameters to trigger server-side re-fetching.

- **Search by Location**: Text input. The backend performs a `$regex` search against the `location` field.
- **Filter by Property Type**: Dropdown. Exact match against the `propertyType` enum.
- **Sort by Price**: Dropdown ("priceAsc" or "priceDesc").

## 4. Property Cards (`PropertyCard.jsx`)

The reusable UI component representing a single property in a grid.

- **Visible Data**: Main image (ImgBB URL), Rent Price, Rent Type (e.g., /month), Title, Location, Bedrooms, Bathrooms, Size (sqft).
- **Status Indicator**: If a property is somehow fetched that is not "Approved", a yellow status badge appears over the image (useful for Owner/Admin views that reuse this card).
- **Interaction**: Contains a placeholder "Heart" icon (favoriting requires login) and a "View Details" button linking to `/all-properties/[id]`.
