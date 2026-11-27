# Static & Informational Content

This document covers public-facing sections of the application that serve marketing, informational, or legal purposes. No authentication is required.

## 1. Homepage Sections

The `src/app/page.js` file composes the homepage using multiple static and semi-dynamic sections found in `src/Sections/`.

- **Banner (`Banner.jsx`)**: The hero section. Contains a search bar that redirects the user to `/all-properties` with `search` and `propertyType` query parameters pre-filled.
- **Why Choose Us (`WhyChooseUs.jsx`)**: Static marketing copy highlighting platform benefits.
- **Top Locations (`TopLocations.jsx`)**: A curated grid of popular cities (e.g., New York, London, Paris, Tokyo). Currently, these are static UI elements, not dynamically driven by actual property counts.
- **Customer Reviews (`CustomerReviews.jsx`)**: A dynamic marquee of top platform reviews. It fetches `GET /home-reviews` (which returns only 5-star reviews from Tenant accounts).

## 2. Contact Section (`ContactSection.jsx`)

A purely static informational section at the bottom of the homepage containing:

- Phone Number
- Email Address
- WhatsApp Chat link
- Headquarters location map link

## 3. Legal Pages (`/legal`)

The `src/app/(legal)/legal/page.jsx` route serves the platform's legal agreements.

- **Terms of Service (`Terms.jsx`)**: Outlines user responsibilities, booking policies, and platform rules.
- **Privacy Policy (`Privacy.jsx`)**: Outlines data collection, cookie usage, and tracking policies (relevant to the Activity Monitor).
- **Navigation**: The page uses scroll anchors (`#terms`, `#privacy`) to jump to specific sections from the footer links.
