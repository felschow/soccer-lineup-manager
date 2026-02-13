# Codebase Structure

**Analysis Date:** 2026-02-13

## Directory Layout

```
soccer-lineup-manager/
├── index.html              # Main HTML entry point with PWA meta tags and initial structure
├── app.js                  # Core application logic (5,365 lines) - state management and UI rendering
├── config.js               # Environment detection and Firebase configuration injection
├── production-config.js    # Production-specific overrides (10 lines)
├── error-handler.js        # Global error handling system with user-friendly reporting
├── firebase-service.js     # Firebase SDK abstraction for auth and Firestore operations
├── security-utils.js       # Input validation, sanitization, rate limiting, CSRF tokens
├── logger.js               # Minimal logging utility with environment-aware output
├── sw.js                   # Service worker for PWA caching and offline support
├── styles.css              # Complete styling with mobile/desktop responsive design
├── manifest.json           # PWA manifest with app metadata and icons
├── firebase.json           # Firebase deployment configuration
├── firestore.indexes.json  # Firestore composite index definitions
├── firestore.rules         # Firestore security rules
├── .firebaserc             # Firebase project configuration
├── deploy.sh               # Automated deployment script
├── _headers                # Netlify/edge headers configuration
├── robots.txt              # SEO robots.txt file
├── .env.example            # Template for environment variables
├── .gitignore              # Git ignore patterns
├── .planning/              # Planning and documentation directory (created during analysis)
│   └── codebase/           # Codebase analysis documents
└── icons/                  # SVG icon assets directory
```

## Directory Purposes

**Root Directory:**
- Purpose: Project root containing all source code, configuration, and deployment files
- Contains: JavaScript source, HTML, CSS, Firebase config, deployment scripts
- Key files: `index.html` (entry point), `app.js` (main logic), `manifest.json` (PWA config)

**.planning/codebase/:**
- Purpose: Generated codebase analysis and planning documents
- Contains: ARCHITECTURE.md, STRUCTURE.md, CONVENTIONS.md, TESTING.md, CONCERNS.md (generated during `/gsd:map-codebase`)
- Generated: Yes
- Committed: Yes

**icons/:**
- Purpose: SVG icon assets for PWA and UI
- Contains: Icon files for various resolutions
- Generated: No
- Committed: Yes

## Key File Locations

**Entry Points:**

- `index.html`: Main HTML file loaded by browser. Initializes early error suppression, loads scripts in order, renders splash screen. Opens `<body>` with app-container and splash-screen divs. References all script files in order: config.js, production-config.js, logger.js, security-utils.js (lines 77-81). External Firebase SDKs loaded after HTML body. SoccerApp instance created and `init()` called on DOM ready.

- `sw.js`: Service worker file for PWA. Registered by browser automatically. Handles cache management and offline support. Caches static files (index.html, app.js, config.js, error-handler.js, firebase-service.js, styles.css, manifest.json) in CACHE_NAME = 'simplesquad-v1.0.0'. Falls back to cached content when offline. Skips Firebase/Google requests to avoid cache conflicts.

**Configuration:**

- `config.js`: Environment detection and feature flags. `Config` class detects development/staging/production based on hostname. Returns appropriate Firebase configuration with fallback defaults (lines 26-56). Feature flags control logging, analytics, error reporting per environment (lines 59-82).

- `production-config.js`: Production overrides (minimal, 10 lines).

- `firebase.json`: Firebase project settings including Firestore emulator config, hosting settings, deploy rules.

- `firestore.rules`: Firestore security rules ensuring users can only access their own data. Rules check `request.auth.uid == resource.data.userId`.

- `firestore.indexes.json`: Composite index definitions for efficient queries on teams by userId and timestamp.

**Core Logic:**

- `app.js`: Main application (5,365 lines). Contains `SoccerApp` class with all business logic:
  - State management: `teams`, `currentTeam`, `currentGame`, `currentPeriod`, `gameTimer`, `isMobile`, `isDesktop`
  - Data operations: `loadData()`, `saveData()`, `loadLocalData()`, `saveLocalData()`, `saveTeamsToFirebase()`
  - Team operations: `selectTeam()`, `deleteTeam()`, `renderTeams()`, `attachTeamEventListeners()`
  - Game operations: `handleGameSubmit()`, `completeGame()`, `updateGameTimer()`
  - Authentication: `initializeAuth()`, `handleGoogleSignIn()`, `handleEmailSignIn()`, `handleEmailSignUp()`, `onUserSignedIn()`
  - UI rendering: `renderTeams()`, `renderField()`, `renderGameHistory()`, `renderGameTable()`
  - Navigation: `switchTab()`, `initializeNavigation()`
  - Helper classes: `MobileInteractions` (line 4549), `PWAInstallManager` (line 5201), `AppStartup` (line 5051)

- `firebase-service.js`: Firebase abstraction (378 lines). `FirebaseService` class:
  - Authentication: `signInWithEmail()`, `signUpWithEmail()`, `signInWithGoogle()`, `signOut()`
  - User profile: `createUserProfile()`
  - Team operations: `saveTeam()`, `getTeams()`, `deleteTeam()`
  - Game operations: `saveGame()`, `getCurrentGame()`, `completeGame()`, `getGameHistory()`
  - Auth listener: `initializeAuthListener()`, `onAuthStateChanged()`

**Error Handling & Validation:**

- `error-handler.js`: Global error system (300 lines). `ErrorHandler` class:
  - Global listeners for `error` and `unhandledrejection` events (lines 15-38)
  - Network error interception via fetch wrapper (lines 41-63)
  - Error queue management with deduplication (lines 66-121)
  - User error display with modals and toasts (lines 123-200+)
  - Environment-aware logging and reporting

- `security-utils.js`: Security layer (211 lines). `SecurityUtils` class:
  - Input validation: `validateInput(value, type)` with rules for teamName, playerName, email, gameNote
  - Input sanitization: HTML entity encoding, type-specific filtering
  - Rate limiting: `checkRateLimit()` tracking per-operation per-user (60 req/min)
  - XSS prevention: `preventXSS()` using textContent
  - CSRF: `generateCSRFToken()`, `validateCSRFToken()`
  - Secure storage: `setSecureItem()`, `getSecureItem()` with simple base64 encryption

**Logging & Utilities:**

- `logger.js`: Minimal logging (17 lines). `secureLogger` object with methods: debug, info, warn, error, success. Prefixes all logs with [DEBUG], [INFO], [WARN], [ERROR], [SUCCESS]. Only logs debug/info in development (checks `window.PRODUCTION_MODE`).

**Views & Styling:**

- `index.html`: HTML structure (37,185 bytes). Contains:
  - PWA meta tags and security headers (lines 1-82)
  - Splash screen (lines 85-101) with loading animation
  - App header with title and user icon (lines 106-123)
  - Main content area with tabs (lines 126+):
    - Teams tab for team management
    - Field tab for game field view
    - Table tab for game statistics
    - History tab for historical games
  - Modals for dialogs (login, team creation, game submission, error messages)
  - Footer with navigation (mobile) and action buttons (desktop)

- `styles.css`: Complete styling (large file). Contains:
  - Base reset and utility styles
  - PWA mobile optimization (safe areas for notch, iOS status bar)
  - Device experience protection (desktop-only, mobile-only, responsive breakpoints at 1024px)
  - Component styles: headers, cards, buttons, modals, forms
  - Responsive grid layouts with flexbox/CSS grid
  - Animation keyframes for loading, transitions
  - Color scheme: primary blue (#667eea), purple (#764ba2), with light/dark variants
  - Mobile-first approach with media queries for larger screens

**PWA & Manifest:**

- `manifest.json`: PWA manifest defining:
  - App name, short name, description
  - Start URL, display mode, orientation
  - Theme colors and background colors
  - Icons array with multiple resolutions
  - Categories: sports, productivity
  - Screenshots for install prompts

**Deployment:**

- `deploy.sh`: Deployment automation script. Builds and deploys to Firebase Hosting via `firebase deploy` command with specific project and token.

- `.firebaserc`: Firebase project configuration specifying project ID and aliases.

- `_headers`: Edge headers configuration (Netlify format). Sets security headers: X-Content-Type-Options, X-Frame-Options, X-XSS-Protection, CSP directives.

## Naming Conventions

**Files:**

- Kebab-case for most files: `error-handler.js`, `firebase-service.js`, `security-utils.js`
- Descriptive names indicating purpose/layer: `firebase-service.js` (Firebase operations), `error-handler.js` (error management)
- HTML entry point: lowercase `index.html`
- CSS: single `styles.css` file (monolithic styling)
- Service worker: `sw.js` (convention for service workers)
- Configuration: `config.js`, `production-config.js`, `.firebaserc`, `firebase.json`
- Deployment: `deploy.sh`, `_headers`

**Directories:**

- Lowercase snake_case: `.planning`, `icons/`
- Flat structure with no nested subdirectories (monolithic app layout)
- Hidden directories start with dot: `.planning`, `.git`, `.gitignore`

**Identifiers in JavaScript:**

- Class names: PascalCase (`SoccerApp`, `FirebaseService`, `ErrorHandler`, `SecurityUtils`, `MobileInteractions`, `PWAInstallManager`, `AppStartup`, `PerformanceOptimizer`, `ScrollBehaviorManager`)
- Method names: camelCase (`loadData`, `saveData`, `renderTeams`, `selectTeam`, `handleGameSubmit`, `initializeAuth`)
- Property names: camelCase (`currentTeam`, `currentGame`, `currentPeriod`, `isAuthenticated`, `isMobile`)
- Constants: ALL_CAPS for immutable values (`CACHE_NAME`, `STATIC_CACHE_URLS`, `DYNAMIC_CACHE_NAME`)
- Event handlers: camelCase starting with "on" or "handle" (`onAuthStateChanged`, `handleCreateTeam`, `handleGoogleSignIn`)
- DOM element IDs: kebab-case (`team-card`, `field-view`, `game-timer`, `user-icon`, `createTeamBtn`)

**HTML Attributes:**

- Data attributes: lowercase kebab-case (`data-team-id`, `data-player-id`, `data-position`)
- Classes: lowercase kebab-case (`.team-card`, `.active-team`, `.desktop-only`, `.mobile-only`, `.btn-primary`)
- IDs: kebab-case (`#teamsList`, `#fieldTab`, `#gameTimer`)

## Where to Add New Code

**New Feature (e.g., player statistics tracking):**

- Primary code: Add methods to `SoccerApp` class in `app.js` (e.g., `calculatePlayerStats()`, `renderPlayerStats()`)
- Data storage: Add fields to team/game objects and persist via `saveData()` (existing path)
- Validation: Add validation rules to `SecurityUtils.inputValidationRules` in `security-utils.js`
- Firebase: Add Firestore collection/methods to `FirebaseService` in `firebase-service.js` if cloud sync needed
- UI: Add HTML sections to `index.html` and corresponding CSS to `styles.css`
- Error handling: Use existing `ErrorHandler` via `window.errorHandler.handleError()`

**New Component/Module (e.g., team roster editor):**

- Implementation: Create new class in `app.js` or as helper object (pattern: avoid separate files to maintain monolithic structure)
- Example: `RosterEditor` class would live in `app.js` with methods like `initializeRosterEditor()`, `renderRoster()`, `attachRosterListeners()`
- Integration: Instantiate in `SoccerApp.init()` or on-demand when feature is accessed
- State: Store roster state in `SoccerApp` instance (e.g., `this.currentRoster = null`)
- Events: Register event listeners in `setupEventListeners()` method

**Utilities/Helpers (e.g., player position validator):**

- Shared helpers: Add to `SecurityUtils` in `security-utils.js` for validation/security-related
- Add to `SoccerApp` as static/instance methods for application logic
- Avoid creating separate utility files to maintain minimal file structure
- Example: Add `validatePlayerPosition(position)` method to `SecurityUtils` class

**New View/Tab:**

- HTML: Add new `<div class="tab-content" id="newTab">` to `index.html` after existing tabs
- Styling: Add CSS rules to `styles.css` prefixed with relevant class names
- Rendering: Add `renderNewTab()` method to `SoccerApp` class
- Navigation: Register tab in `initializeNavigation()` and `switchTab()` methods
- Event listeners: Add in `setupEventListeners()` method

**Mobile-specific Feature:**

- Detection: Use `this.isMobile`, `this.isDesktop`, `this.isTouch` properties in `SoccerApp`
- CSS: Use `@media (max-width: 1024px)` for mobile, `@media (min-width: 1025px)` for desktop
- Interaction: Add to `MobileInteractions` class for touch/gesture handling
- Fallback: Always provide desktop equivalent to avoid "desktop-only features" breaking on mobile

**Authentication/User-specific:**

- Add methods to `FirebaseService` in `firebase-service.js`
- Ensure user check: `if (window.firebaseService && window.firebaseService.isAuthenticated())`
- Always provide localStorage fallback in `SoccerApp` methods
- Store in Firestore under `users/{userId}` collections

**State Management Decision:**

- Small feature state: Store in `SoccerApp` instance properties (pattern used throughout)
- Large complex state: Could add separate state object as property, but avoid if possible
- Temporary UI state (modal open, loading): Store in component-local variables or data attributes
- Persistent state: Always go through `saveData()` which handles Firebase + localStorage

## Special Directories

**.git/:**
- Purpose: Git version control metadata
- Generated: Yes (by git)
- Committed: N/A (metadata)

**.planning/:**
- Purpose: Planning and analysis documents generated by `/gsd:map-codebase` and `/gsd:plan-phase`
- Contains: ARCHITECTURE.md, STRUCTURE.md, CONVENTIONS.md, TESTING.md, CONCERNS.md
- Generated: Yes (by GSD orchestrator)
- Committed: Yes (for team collaboration)

**icons/:**
- Purpose: SVG icon assets for PWA and UI
- Contains: Icon SVG files for different resolutions
- Generated: No
- Committed: Yes (source icons)

**node_modules/ (if present):**
- Purpose: NPM dependencies (if any)
- Generated: Yes (by npm install)
- Committed: No (.gitignore excludes)

---

*Structure analysis: 2026-02-13*
