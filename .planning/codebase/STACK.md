# Technology Stack

**Analysis Date:** 2026-02-13

## Languages

**Primary:**
- JavaScript (ES6+) - All application logic, service workers, and utilities
- HTML5 - Page structure and markup
- CSS3 - Styling and responsive design

## Runtime

**Environment:**
- Web Browser (modern, ES2015+ support)
- Service Worker (offline capability)

**Package Manager:**
- None - Zero npm dependencies (standalone application)
- Lockfile: Not applicable

## Frameworks

**Core:**
- Vanilla JavaScript - No frontend framework (React, Vue, Angular)
- HTML5 APIs - Geolocation, Local Storage, Service Workers, Web Manifest

**Client Libraries:**
- Firebase SDK 9.23.0 (Compat mode) - Real-time database and authentication
  - `firebase-app-compat.js` - Core Firebase functionality
  - `firebase-auth-compat.js` - Email/password and Google OAuth
  - `firebase-firestore-compat.js` - Document database
  - `firebase-analytics-compat.js` - Usage analytics

**PWA Support:**
- Service Worker API (`sw.js`) - Offline support and caching
- Web App Manifest (`manifest.json`) - Installable PWA
- Push Notifications capability (configured, feature-flagged)

**Build/Dev:**
- None - No build process, served as-is from CDN or file system
- Firebase Hosting - Primary deployment platform
- GitHub Pages - Alternative deployment option

## Key Dependencies

**Critical:**
- Firebase JavaScript SDK 9.23.0 - Authentication, Firestore database, analytics
- Google Firebase - Backend infrastructure

**Infrastructure:**
- Cloud Firestore - NoSQL document database
- Firebase Authentication - User identity and access
- Firebase Hosting - Static file hosting with CDN

## Configuration

**Environment:**
- Configuration detected at runtime via hostname detection
- Three environments: development, staging, production
- Feature flags per environment (analytics, debug logging, error reporting)
- Configuration file: `config.js`

**Build:**
- No build configuration required
- Firebase deployment: `firebase.json`
- Firestore security rules: `firestore.rules`
- Firestore indexes: `firestore.indexes.json`
- Static asset caching configured in `firebase.json`

## Platform Requirements

**Development:**
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Text editor for code editing
- Firebase CLI for deployment
- Python 3 or Node.js for local development server (optional)

**Production:**
- Google Firebase infrastructure
- Firebase project with Firestore database and Authentication enabled
- Custom domain support via Firebase Hosting

## Code Organization

**Core Application:**
- `app.js` (203KB) - Main application class with all UI and game logic
- `config.js` - Environment detection and Firebase configuration
- `firebase-service.js` - Firebase authentication and data operations
- `error-handler.js` - Global error handling and reporting
- `logger.js` - Centralized logging utilities
- `security-utils.js` - Input validation and XSS prevention

**Styling:**
- `styles.css` (125KB) - All application styling, responsive design, animations

**Web Standards:**
- `index.html` - Single-page application entry point
- `manifest.json` - PWA manifest with app metadata and shortcuts
- `sw.js` - Service worker for offline functionality

**Deployment:**
- `firebase.json` - Firebase Hosting configuration with rewrite rules, headers, caching
- `firestore.rules` - Firestore security rules
- `firestore.indexes.json` - Database index definitions
- `_headers` - Custom HTTP headers for Netlify (if using alternative host)
- `robots.txt` - SEO directives

## Security

**HTTPS/TLS:**
- Enforced via Firebase Hosting (automatic)
- Strict-Transport-Security header configured for HSTS preload

**Content Security:**
- X-Frame-Options: DENY
- X-Content-Type-Options: nosniff
- X-XSS-Protection: 1; mode=block
- Referrer-Policy: strict-origin-when-cross-origin

**Local Storage:**
- Firestore handles data persistence
- Local caching via Service Worker
- No sensitive data stored in LocalStorage

---

*Stack analysis: 2026-02-13*
