# External Integrations

**Analysis Date:** 2026-02-13

## APIs & External Services

**Google Firebase (Primary Backend):**
- Firebase Suite - Complete backend-as-a-service
  - SDK: Firebase JavaScript SDK v9.23.0
  - Auth: Environment variables injected at build time (`FIREBASE_API_KEY`, `FIREBASE_PROJECT_ID`, etc.)
  - CDN: https://www.gstatic.com/firebasejs/9.23.0/

**Google OAuth:**
- Google Sign-in Provider - User authentication via Google accounts
  - Configured in Firebase Authentication
  - Uses `firebase.auth.GoogleAuthProvider()`
  - Popup-based OAuth flow
  - Implementation: `firebase-service.js`, method `signInWithGoogle()`

## Data Storage

**Databases:**
- **Firestore (Cloud Firestore)**
  - Type: NoSQL document database
  - Provider: Google Firebase
  - Client: Firebase Firestore SDK
  - Collections structure:
    - `users/{userId}` - User profiles and metadata
    - `teams/{teamId}` - Team data and player rosters
    - `games/{gameId}` - Game lineups and history
  - Security: Rule-based access control via `firestore.rules`
  - Access points: `firebase-service.js` methods for all database operations

**File Storage:**
- Local filesystem only
- Service Worker handles offline caching
- User data cached locally via browser Storage APIs
- No cloud file storage for media/attachments

**Caching:**
- Service Worker caching strategy (cache-first for static assets)
- Dynamic caching for runtime requests
- Cache names: `simplesquad-v1.0.0`, `simplesquad-dynamic-v1.0.0`
- Static assets cached: HTML, CSS, JS, manifest, icons
- Firebase and external requests bypassed from service worker

## Authentication & Identity

**Auth Provider:**
- Firebase Authentication (Google)
- Custom email/password via Firebase

**Implementation:**
- Email/password sign-up and login: `firebase-service.js` methods
  - `signUpWithEmail(email, password)`
  - `signInWithEmail(email, password)`
- Google OAuth: `signInWithGoogle()`
- Sign out: `signOut()`
- Auth state listener: `onAuthStateChanged()` in `firebase-service.js`
- Current user access: `getCurrentUser()` method

**User Profile:**
- Profile creation on signup: `createUserProfile(user)` in `firebase-service.js`
- Fields stored: uid, email, displayName, photoURL, createdAt
- Profile updated in Firestore automatically

**Auth Enforcement:**
- Required before accessing app: `isAuthenticated()` check
- Session persistence via Firebase auth state
- App redirects to login if not authenticated

## Monitoring & Observability

**Error Tracking:**
- Custom error handler in `error-handler.js`
- Centralized global error catcher
- Browser extension error suppression (prevents noise from browser extensions)
- Error reporting can be enabled/disabled via feature flags

**Logs:**
- Console logging via `logger.js`
- Debug logging controlled by environment
- Development: Verbose debug logs enabled
- Production: Debug logs disabled, error reporting enabled
- Extension-related errors filtered out to reduce console noise

**Analytics:**
- Firebase Analytics (feature-flagged)
- Enabled in development/staging only (disabled in production per configuration)
- Analytics ID: `G-Z3DSVQ2E3K` in config

## CI/CD & Deployment

**Hosting:**
- Firebase Hosting (primary)
  - Project: `simplesquad-d2b96`
  - Custom domain support available
  - Automatic HTTPS/TLS via Google
  - CDN edge caching

**CI Pipeline:**
- Manual deployment via Firebase CLI
- Deployment script: `deploy.sh`
- Commands: `firebase deploy`
- No automated CI/CD pipeline detected (manual process)

**Deployment Configuration:**
- Static file serving from root directory
- Single-page application rewrite rule: all routes redirect to `/index.html`
- Asset caching:
  - Static assets (js, css, images): 1 year cache (max-age=31536000)
  - HTML/JSON: No cache (max-age=0) for freshness
  - Service worker: No cache with strict no-store headers

## Environment Configuration

**Required Environment Variables:**
```
FIREBASE_API_KEY=your_firebase_api_key_here
FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
FIREBASE_PROJECT_ID=your_project_id
FIREBASE_STORAGE_BUCKET=your_project.firebasestorage.app
FIREBASE_MESSAGING_SENDER_ID=your_sender_id
FIREBASE_APP_ID=your_app_id
FIREBASE_MEASUREMENT_ID=your_measurement_id
NODE_ENV=production
APP_URL=https://yourdomain.com
```

**Optional Features:**
```
ENABLE_ANALYTICS=false
ENABLE_ERROR_REPORTING=true
ENABLE_DEBUG_LOGGING=false
```

**Configuration Injection:**
- Build-time injection via window globals
- Runtime fallback to embedded development config
- Environment detection via hostname (`localhost`, `staging`, `production`)

**Secrets Location:**
- `.env` file (not committed, use `.env.example` as template)
- Environment variables injected at build/deployment time
- Development defaults embedded in `config.js` for open-source project

## Webhooks & Callbacks

**Incoming:**
- Not applicable - This is a client-side application

**Outgoing:**
- None - No server-to-server webhooks
- All data updates go directly to Firestore via SDK

## Security & Authentication Rules

**Firestore Security Rules** (`firestore.rules`):
- User-scoped access: Users can only access their own data
- Collection rules:
  - `users/{userId}`: Owner can read/write only own profile
  - `teams/{teamId}`: Owner can read/write only own teams
  - `games/{gameId}`: Owner can read/write only own games
- Validation rules enforced:
  - Team name: string, max 50 chars, required
  - Players: list, max 30 players per team
  - Game data: must have createdAt/updatedAt timestamps
  - Immutable fields: userId, teamId cannot be changed after creation

**Client-side Security:**
- Input validation in `security-utils.js`
  - Email format validation
  - Password strength requirements (min 6 chars, optional complexity)
  - Team name validation
  - XSS prevention via input sanitization
- No sensitive data in localStorage
- All API calls authenticated with Firebase session tokens

---

*Integration audit: 2026-02-13*
