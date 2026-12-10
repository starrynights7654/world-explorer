# World Explorer

A responsive, static worldwide place-discovery website.

## Live website
https://starrynights7654.github.io/world-explorer/

## Available in this launch version
- Responsive homepage and mobile navigation.
- Interactive world map using Leaflet and OpenStreetMap.
- Place search using the public Nominatim geocoder.
- Eight featured destination summaries and map markers.
- Destination filters for culture, nature, cities and local gems.
- Save places locally in the current browser.
- Share a destination link and use the Surprise Me feature.
- Travel-planning and responsible-travel tips.
- Interface translations for 12 languages (some secondary content remains in English).
- Eight original destination guide pages with page-specific metadata and structured data.
- About and privacy information pages.
- International editorial standards focused on useful, original content.
- Page-specific titles, descriptions, canonical URLs, Open Graph metadata and Article/FAQ structured data.
- XML sitemap covering the homepage, destination guides and trust pages; robots.txt points to the sitemap.

## Important limitations
This is a static launch version, not yet a full social network or monetized travel marketplace.

- No user registration, login, public profiles, database, public photo/video uploads, comments, moderation dashboard or creator dashboard.
- Saved places are stored only in local browser storage on the current device. They do not sync between devices.
- Contributor earning opportunities are plans only. No applications, rates, commissions, payment processing or payouts are active.
- No AdSense code or advertising is installed.
- Destination summaries are introductory, not live travel advice. Verify entry rules, opening hours, local safety and access through official sources.
- Demo photography is loaded from Unsplash image URLs. Check image terms and replace with owned or properly licensed images before commercial use.
- The public OpenStreetMap tile service is capacity-limited and subject to its usage policy: https://operations.osmfoundation.org/policies/tiles/
- The public Nominatim geocoder has a strict usage policy, including a maximum of one request per second and restrictions on autocomplete and bulk use: https://operations.osmfoundation.org/policies/nominatim/
- For significant traffic, arrange an appropriate tile/geocoding provider and caching strategy instead of assuming community services are unlimited.

## Before a production community launch
1. Choose and configure a secure backend for authentication, database and file storage.
2. Add server-side validation, abuse prevention, rate limits, reporting and human moderation.
3. Publish privacy, terms, contributor licence, payout, refund and business-partner policies reviewed for applicable laws.
4. Establish a real, funded revenue source before promising contributor earnings.
5. Add payment provider integration and identity/tax checks where legally required.
6. Use original/licensed content and verify AdSense policy and eligibility before applying.
7. Test performance, accessibility, mobile layouts, backups and security.

## Deploy
GitHub Pages is configured to publish the static site from the `main` branch root. Changes committed to `main` are published automatically after the Pages deployment completes.
