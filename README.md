# CyberPulse

CyberPulse is a responsive cybersecurity intelligence dashboard preview. The current workspace contains **Phase 1 (project setup) and Phase 2 (frontend with sample data)** of the requested staged build.

## Open the preview

Open `index.html` directly in a modern browser. The preview uses plain HTML, CSS, and JavaScript, so it does not require a package manager, build step, or server.

## Current functionality

- Responsive dark dashboard with a light theme option.
- Headline search, category and source filters, sort order, and pagination.
- Browser-local article bookmarks.
- Sample critical vulnerability watch, topic signals, and threat activity cards.
- Sidebar navigation to news, vulnerabilities, ransomware, breaches, research, threat intelligence, and bookmarks.

## Data and security boundary

Every headline, count, CVE record, trend, and status shown in this preview is illustrative sample data. The application does not contact news sites, NVD, CISA, or any threat intelligence API. Article links are intentionally not represented as working external links. No API credentials are used or stored. Bookmarks and the theme preference are stored in the current browser's local storage.

## Architecture and next phases

The UI is split into `index.html`, `styles.css`, and `app.js`. `app.js` holds the clearly labeled preview records and rendering and interaction logic. This keeps the presentation independent of a future data service.

For live collection, the next phase should introduce a server side API and persistent database. Scheduled jobs should fetch RSS and official APIs, normalize and deduplicate records, apply keyword classification, handle rate limits and retries, and expose validated records to the UI. Keep credentials server side; never fetch or visit indicator URLs in the user's browser. Add NVD/CISA integrations and source attribution only after those server side services are configured. A future Next.js/TypeScript frontend and FastAPI or Next.js service can replace the static preview without making the browser responsible for collection.

## Local requirements

Any modern browser. No external runtime dependencies. The font enhancement is loaded from Google Fonts when online; system sans-serif fallbacks are provided.
