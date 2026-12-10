# World Explorer

A first public static prototype for a worldwide place-discovery website.

## Current features
- Responsive landing page and navigation
- Interactive Leaflet map
- OpenStreetMap map tiles with attribution
- User-submitted place-name search via the public Nominatim geocoder (no autocomplete)
- Featured destination shortcuts

## Run and deploy
This is a static website. Open `index.html` locally, or enable GitHub Pages in the repository settings and select the `main` branch and `/(root)` folder.

## Important service and launch limitations
- This is an early prototype, not a scalable production map service.
- OpenStreetMap data is open, but the community tile servers are capacity-limited and governed by a usage policy: https://operations.osmfoundation.org/policies/tiles/
- The public Nominatim service has a strict usage policy, including a maximum of one request per second and no autocomplete or bulk geocoding: https://operations.osmfoundation.org/policies/nominatim/
- Demo photographs are loaded from Unsplash URLs; verify image licensing and use original/licensed images before commercial launch.
- No user accounts, database, uploads, moderation, creator payments, or AdSense integration exist yet.
- Do not add ads until the site has substantial original content and complies with AdSense policies.

## Planned next stages
1. Add secure authentication and a database.
2. Build moderated original photo and story submissions.
3. Add destination detail pages and search-engine metadata.
4. Replace prototype map/geocoding services with providers suitable for expected traffic.
5. Build creator/partner features with a separate, reliable funding source.
6. Apply for AdSense only after content and policy readiness.
