# External Integrations

**Analysis Date:** 2026-02-28

## APIs & External Services

**Google Firebase Suite:**
- Firebase Authentication API - Email/password and Google OAuth identity
  - SDK: `firebase-auth-compat.js` v9.23.0
  - Auth: Embedded in Firebase project config
  - Methods: `signInWithEmailAndPassword()`, `createUserWithEmailAndPassword()`, `signInWithGoogle()`, `signOut()`

- Cloud Firestore Database API - Real-time document database
  - SDK: `firebase-firestore-compat.js` v9.23.0
  - Auth: Firebase Security Rules enforce user-level access control
  - Collections: `users`, `teams`, `games`

- Firebase Hosting API - Static site deployment
  - SDK: Firebase CLI (via deploy.sh)
  - Auth: Firebase CLI authentication via `firebase login`

- Google Analytics (optional) - Usage tracking
  - SDK: `firebase-analytics-compat.js` v9.23.0
  - Disabled: Default disabled in production config
  - Feature flag: `enableAnalytics` (false in all environments)

**Google Authentication Provider:**
- OAuth 2.0 provider for user login
- Integration point: `signInWithGoogle()` in `firebase-service.js` line 63
- Handled by Firebase Authentication

## Data Storage

**Databases:**
- Cloud Firestore (Firebase)
  - Connection: Embedded config in `config.js` (development) or `window.FIREBASE_*` env vars (production)
  - Client: Firebase SDK `firebase.firestore()` - Native API, no ORM
  - Collections and schema:
    - `users/{userId}` - User profiles
      - Fields: uid, email, displayName, photoURL, createdAt, lastLoginAt
    - `teams/{teamId}` - Team rosters
      - Fields: id, userId, name, players[], createdAt, updatedAt
    - `games/{gameId}` - Game records
      - Fields: id, userId, teamId, lineup, completed, createdAt, updatedAt

**File Storage:**
- Local filesystem only (localStorage for preferences)
- No cloud file storage integrated

**Caching:**
- Service Worker Cache API - Offline static content
- Browser localStorage - User preferences and team data
- Firestore snapshot listeners - Real-time sync cache

## Authentication & Identity

**Auth Provider:**
- Firebase Authentication (Google service)
  - Implementation: Dual method
    - Email/Password: `signInWithEmailAndPassword()` / `createUserWithEmailAndPassword()`
    - Google OAuth: `signInWithGoogle()` via popup

**Session Management:**
- Firebase Session Tokens - Automatic token management
- On-Auth-State-Changed Listener - Real-time session tracking
- Custom events: `userSignedIn` and `userSignedOut` dispatched on auth changes
- Implementation: `firebase-service.js` lines 33-36, 339-353

**User Data Creation:**
- Automatic user profile creation on first signup
- Location: `firebase-service.js` `createUserProfile()` lines 88-115
- Stores: uid, email, displayName, photoURL, timestamps

## Monitoring & Observability

**Error Tracking:**
- Custom error handler (no external service)
- Implementation: `error-handler.js`
- Collects: JavaScript errors, promise rejections, network errors
- Storage: Error queue in memory (max 10 errors, prevents spam)

**Logs:**
- Browser console (environment-aware)
- Implementation: `logger.js`
- Debug/info suppressed in production
- No centralized logging service

**Firebase Console Access:**
- Manual monitoring via Firebase Console
- URL: `https://console.firebase.google.com/project/simplesquad-d2b96`
- Accessible after Firebase deployment

## CI/CD & Deployment

**Hosting:**
- Firebase Hosting
  - Project ID: `simplesquad-d2b96`
  - URLs:
    - `https://simplesquad-d2b96.web.app`
    - `https://simplesquad-d2b96.firebaseapp.com`
  - Custom domain: Supported but not configured

**CI Pipeline:**
- Manual deployment script: `deploy.sh`
- No automated CI/CD pipeline
- Script handles:
  1. Firebase CLI verification
  2. User authentication check
  3. Firestore rules deployment
  4. Firestore index deployment
  5. Static hosting deployment

**Deployment Process:**
```bash
./deploy.sh
```
Deploys all three components in sequence (rules → indexes → hosting)

## Environment Configuration

**Required env vars (for production):**
- `FIREBASE_API_KEY` - Firebase project API key
- `FIREBASE_AUTH_DOMAIN` - Auth domain (projectId.firebaseapp.com)
- `FIREBASE_PROJECT_ID` - Firestore project ID (simplesquad-d2b96)
- `FIREBASE_STORAGE_BUCKET` - Cloud Storage bucket
- `FIREBASE_MESSAGING_SENDER_ID` - FCM sender ID
- `FIREBASE_APP_ID` - Firebase app registration ID
- `FIREBASE_MEASUREMENT_ID` - Google Analytics ID
- `NODE_ENV` - Environment (development/staging/production)
- `APP_URL` - Application root URL
- `ENABLE_ANALYTICS` - Boolean flag for analytics
- `ENABLE_ERROR_REPORTING` - Boolean flag for error collection
- `ENABLE_DEBUG_LOGGING` - Boolean flag for debug output

**Secrets location:**
- Development: Hardcoded in `config.js` (development credentials)
- Production: Environment variables injected at build time
- `.env` files: Not committed (listed in .gitignore)
- Never stored in git: Credentials are injected via Firebase build process or GitHub Actions

**Configuration loading sequence:**
1. `config.js` - Detects environment
2. `production-config.js` - Sets production flags
3. `index.html` - Injects window.FIREBASE_* vars if present
4. Firebase SDK initialization with loaded config

## Webhooks & Callbacks

**Incoming:**
- None configured

**Outgoing:**
- Firebase Auth State Changes - Custom events dispatched
  - Event: `userSignedIn` - Fired when user logs in, includes user object
  - Event: `userSignedOut` - Fired when user logs out
  - Handler: `app.js` listens for these custom events
- Real-time Firestore Listeners - onSnapshot callbacks
  - `onTeamsChange()` - Watches user's team collection
  - Called whenever team data changes in Firestore

## Third-Party Service Dependencies

**Critical Path Dependencies:**
- Google Firebase services (authentication, database, hosting)
  - SLA: Google Cloud standard (99.95%)
  - No fallback if Firebase is down
  - Required for: auth, data persistence, app deployment

**Optional Dependencies:**
- Google Analytics - Can be disabled via feature flag
- Google OAuth - Can use email/password as alternative

## Rate Limiting & Throttling

**Client-Side:**
- Security Utils rate limiter: 60 requests per minute per operation
- Implementation: `security-utils.js` lines 13-39
- Applies to all Firebase operations

**Server-Side (Firestore):**
- Firestore default quotas apply
- Composite indexes defined for query optimization
- No explicit server-side rate limiting configured

---

*Integration audit: 2026-02-28*
