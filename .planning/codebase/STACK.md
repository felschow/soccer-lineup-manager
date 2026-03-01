# Technology Stack

**Analysis Date:** 2026-02-28

## Languages

**Primary:**
- JavaScript (Vanilla) - Core application logic, all interactive features
- HTML5 - Page structure and semantic markup
- CSS3 - Styling and responsive design

**Data/Configuration:**
- JSON - Manifest, Firebase configuration, Firestore indexes

**Infrastructure:**
- Firestore Rules - Database security and validation

## Runtime

**Environment:**
- Browser-based (Modern browsers with ES6+ support)
- Service Worker for offline capability

**Package Manager:**
- npm (implied by deploy.sh references, though no package.json exists in root)

## Frameworks

**Core:**
- Firebase SDK v9.23.0 (compat version) - Authentication and real-time database
  - `firebase-app-compat.js` - Core initialization
  - `firebase-auth-compat.js` - User authentication (Email + Google OAuth)
  - `firebase-firestore-compat.js` - Real-time document database
  - `firebase-analytics-compat.js` - Optional analytics

**Build/Dev:**
- Firebase CLI - Deployment to Firebase Hosting
- Service Worker API - Progressive Web App caching

## Key Dependencies

**Critical:**
- Firebase Authentication - User identity and session management
- Cloud Firestore - Persistent data storage with real-time sync
- Firebase Hosting - Static site hosting and deployment

**Infrastructure:**
- Google Firestore Indexes - Query optimization (3 composite indexes defined)
- Google Analytics (optional) - Usage tracking (disabled by default in config)

## Configuration

**Environment:**
- Detected via hostname (localhost, staging, production domains)
- Three environment profiles: `development`, `staging`, `production`
- Feature flags per environment (debug logging, analytics, error reporting)

**Build:**
- `firebase.json` - Hosting rules, cache headers, security headers
- `firestore.indexes.json` - Composite index definitions for teams and games queries
- `firestore.rules` - Field-level security rules with validation
- `.firebaserc` - Firebase project configuration (project: `simplesquad-d2b96`)

**App Configuration:**
- `config.js` - Runtime environment detection and Firebase config loading
- `production-config.js` - Sets production mode flags
- `.env.example` - Documentation for required environment variables

## Platform Requirements

**Development:**
- Modern browser with JavaScript ES6+ support
- Firebase CLI (for deployment): installed via `npm install -g firebase-tools`
- Google account with Firebase project access

**Production:**
- Firebase project (Project ID: `simplesquad-d2b96`)
- Firebase Hosting enabled
- Custom domain setup (optional, defaults to `https://simplesquad-d2b96.web.app`)

## Security Configuration

**Transport:**
- Strict-Transport-Security: 1 year + subdomains
- X-Frame-Options: DENY (prevents clickjacking)
- X-Content-Type-Options: nosniff
- X-XSS-Protection: 1; mode=block
- Referrer-Policy: strict-origin-when-cross-origin

**Caching Strategy:**
- Static assets (js, css, images): 1 year cache (`max-age=31536000`)
- HTML/JSON: No cache (`max-age=0`)
- Service Worker: `no-cache, no-store, must-revalidate`

**Data Validation:**
- Input validation with regex patterns (`security-utils.js`)
- Rate limiting: 60 requests per minute per operation
- HTML entity escaping for all user inputs
- Firestore security rules enforce user ownership and data validation

## Core Services

**`config.js` - Application Configuration:**
- Detects environment (development/staging/production)
- Loads Firebase configuration with fallbacks
- Manages feature flags per environment

**`firebase-service.js` - Firebase Integration Layer:**
- Authentication methods: email/password, Google OAuth
- User profile management
- Team CRUD operations with metadata
- Game CRUD operations with period tracking
- Real-time synchronization listeners
- Auth state event handling

**`security-utils.js` - Client-Side Security:**
- Input validation with type-specific rules
- Rate limiting for operations
- XSS prevention via HTML escaping
- CSRF token generation
- Simple encryption for localStorage (base64)

**`error-handler.js` - Error Management:**
- Global error and promise rejection handling
- Network error monitoring
- Error queue with spam prevention
- Extension error filtering (suppresses browser extension errors)

**`logger.js` - Logging Utility:**
- Environment-aware logging (debug/info suppressed in production)
- Log levels: debug, info, warn, error, success

**Service Worker (`sw.js`) - Offline Support:**
- Caches static assets on install
- Network-first strategy with fallback to cache
- Skips Firebase and Google requests (requires network)
- Dynamic cache for runtime requests

## Data Storage

**Local:**
- localStorage - Session data, user preferences (with simple encryption option)
- Cache API - Static and dynamic assets

**Remote:**
- Firestore (Google Cloud) - Primary database
  - Collections: `users`, `teams`, `games`
  - Composite indexes for team and game queries
  - Server timestamp metadata on all documents

---

*Stack analysis: 2026-02-28*
