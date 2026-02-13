# Architecture

**Analysis Date:** 2026-02-13

## Pattern Overview

**Overall:** Single-Page Application (SPA) with monolithic architecture and service-based data layer

**Key Characteristics:**
- Vanilla JavaScript (no framework) with class-based application state management
- Client-side rendering with DOM manipulation patterns
- Cloud-first architecture with localStorage fallback for offline support
- Progressive Web App (PWA) with service worker caching
- Event-driven UI updates tied to data state changes

## Layers

**Presentation Layer:**
- Purpose: DOM rendering and user interaction handling
- Location: `index.html`, `styles.css`, and render methods in `app.js`
- Contains: HTML templates, CSS styling, event listeners
- Depends on: Application state (teams, currentGame, etc.)
- Used by: User interactions (clicks, form submissions)

**Application State & Logic Layer:**
- Purpose: Core business logic for soccer team management, game tracking, and authentication
- Location: `SoccerApp` class in `app.js` (lines 74+), `MobileInteractions` class (4549), `PWAInstallManager` class (5201), `AppStartup` class (5051)
- Contains: Team management, game logic, player positioning, formation definitions, game timer, authentication state
- Depends on: Data persistence layer, external services
- Used by: Presentation layer for rendering and user interactions

**Data Persistence Layer:**
- Purpose: Abstract data storage with cloud-first approach and localStorage fallback
- Location: `firebase-service.js` for Firebase operations, methods in `app.js` for localStorage
- Contains: CRUD operations for teams and games, user profile management, real-time authentication
- Depends on: Firebase SDK, localStorage API
- Used by: Application state layer for data load/save operations

**Service Layer:**
- Purpose: Cross-cutting concerns and external integrations
- Location: `firebase-service.js` (Firebase integration), `error-handler.js` (error management), `security-utils.js` (validation/sanitization), `logger.js` (logging)
- Contains: Authentication, data validation, error reporting, security utilities
- Depends on: Firebase SDK, browser APIs
- Used by: Application layer and data persistence layer

**Configuration & Initialization:**
- Purpose: Environment-specific settings, feature flags, and app bootstrap
- Location: `config.js` (environment detection), `production-config.js`, `sw.js` (service worker)
- Contains: Firebase configuration injection, feature flags, PWA caching strategy
- Depends on: Environment detection (hostname)
- Used by: All layers during initialization

## Data Flow

**Team Creation & Display:**

1. User clicks "Create New Team" button
2. Form submission triggers `handleCreateTeam()` in `app.js`
3. Validation via `SecurityUtils.validateInput()` in `security-utils.js`
4. Team object created and added to `this.teams` array
5. `saveData()` persists to Firebase (authenticated) or localStorage (fallback)
6. `renderTeams()` regenerates DOM with updated team list
7. Event listeners reattached via `attachTeamEventListeners()`

**Game Flow:**

1. User selects team and starts game
2. `selectTeam(teamId)` sets `this.currentTeam` and loads current game
3. `switchTab('field')` renders field view via `renderField()`
4. Game timer initialized in `this.gameTimer` state object
5. Player position changes saved to `this.currentGame.lineup`
6. Period changes update `this.currentPeriod`
7. Game completion calls `completeGame()` which archives to history
8. `saveData()` persists game state

**Authentication Flow:**

1. App initialization calls `initializeAuth()` in `SoccerApp`
2. Firebase auth listener set up in `FirebaseService.initializeAuthListener()`
3. User email/Google sign-in triggers `FirebaseService.signInWithEmail()` or `signInWithGoogle()`
4. User profile created automatically via `createUserProfile()`
5. Authentication state change triggers `onUserSignedIn()` callback
6. `loadData()` loads user-specific teams from Firebase
7. Logout clears `this.isAuthenticated` and falls back to localStorage

**State Management:**

- Global state stored in `SoccerApp` instance properties: `this.teams`, `this.currentTeam`, `this.currentGame`, `this.currentPeriod`
- Authentication state tracked in `this.isAuthenticated` with Firebase listener maintaining sync
- UI state (active tab, view mode) in `this.currentView`
- Component state for timer in `this.gameTimer` object
- Mobile/device detection state in `this.isMobile`, `this.isDesktop`, `this.isTouch`
- History viewing state in `this.isViewingHistory`, `this.historicalGame`

## Key Abstractions

**SoccerApp Class:**
- Purpose: Central application orchestrator managing all state and operations
- Examples: `app.js` lines 74-5365
- Pattern: Monolithic state container with methods for each operation type

**FirebaseService Class:**
- Purpose: Firebase SDK abstraction providing unified auth and data access interface
- Examples: `firebase-service.js`
- Pattern: Service wrapper with promise-based async methods

**SecurityUtils Class:**
- Purpose: Input validation, sanitization, and rate limiting
- Examples: `security-utils.js`
- Pattern: Utility class with pure functions for validation rules

**ErrorHandler Class:**
- Purpose: Global error capture and user-friendly error reporting
- Examples: `error-handler.js`
- Pattern: Singleton error interceptor with queuing and deduplication

**MobileInteractions Class:**
- Purpose: Mobile-specific gesture handling (pull-to-refresh, swipe navigation)
- Examples: `app.js` lines 4549+
- Pattern: Touch event abstraction for native mobile UX

**PWAInstallManager Class:**
- Purpose: PWA installation prompts and app lifecycle management
- Examples: `app.js` lines 5201+
- Pattern: Browser API wrapper for install events

**AppStartup Class:**
- Purpose: Orchestrate app initialization sequence with proper timing
- Examples: `app.js` lines 5051+
- Pattern: Initialization sequencer ensuring dependencies load in order

**Config Class:**
- Purpose: Environment detection and configuration injection
- Examples: `config.js`
- Pattern: Singleton configuration with feature flags

## Entry Points

**Web Application:**
- Location: `index.html` and `app.js`
- Triggers: Page load via browser
- Responsibilities: Load static assets, initialize services, render initial UI

**Service Worker:**
- Location: `sw.js`
- Triggers: App installation or update
- Responsibilities: Cache management, offline support, network interception

**Firebase Integration:**
- Location: `firebase-service.js`
- Triggers: Authentication state changes, data persistence requests
- Responsibilities: Sync with Firestore, manage auth state, handle real-time updates

**Initialization Sequence:**
1. DOM loaded, inline error suppression attached (`index.html` lines 44-75)
2. Config loaded to detect environment (`config.js`)
3. Security utilities initialized (`security-utils.js`)
4. Logger initialized (`logger.js`)
5. Error handler created (`error-handler.js`)
6. Firebase SDK scripts loaded (external CDN)
7. `AppStartup.initializeApp()` called on DOM ready
8. Critical resources loaded in parallel
9. Splash screen shown during loading
10. `SoccerApp.init()` bootstrap application state
11. Data loaded from Firebase or localStorage
12. UI rendered and event listeners attached

## Error Handling

**Strategy:** Layered error handling with global interception, user-friendly messages, and environment-aware logging

**Patterns:**

- **Global Errors:** Caught via `window.addEventListener('error')` and `window.addEventListener('unhandledrejection')` in `error-handler.js`
- **Network Errors:** Intercepted fetch wrapper monitors HTTP responses
- **Validation Errors:** Input validation returns `{valid: false, error: 'message'}` tuples
- **Async Errors:** Try-catch in `FirebaseService` methods with fallback to localStorage
- **User-Friendly Messages:** `ErrorHandler.showUserError()` shows modals for critical errors, toasts for warnings
- **Error Suppression:** Browser extension errors suppressed globally in `app.js` lines 5-72 to prevent spam
- **Error Queue:** `ErrorHandler` queues errors with deduplication (max 10 stored) to prevent spam
- **Environment-Specific:** Development shows stack traces, production suppresses sensitive details

## Cross-Cutting Concerns

**Logging:**
- Framework: `secureLogger` object in `logger.js` with methods: debug, info, warn, error, success
- Disabled in production to reduce noise
- Called via `window.secureLogger.method()`

**Validation:**
- Framework: `SecurityUtils` class with `validateInput(value, type)` method
- Validation rules defined in `inputValidationRules` object with maxLength, pattern, required
- Applied before saving teams, players, and emails
- Returns `{valid: boolean, sanitized?: string, error?: string}`

**Authentication:**
- Framework: Firebase Authentication with email/password and Google OAuth
- State tracked in `this.isAuthenticated` in `SoccerApp`
- Listener in `FirebaseService.initializeAuthListener()` maintains sync
- User profile auto-created on first login via `createUserProfile()`

**Security:**
- Input sanitization via HTML entity encoding in `SecurityUtils.sanitizeInput()`
- XSS prevention via `preventXSS()` method using textContent
- Rate limiting per operation via `checkRateLimit()` (60 requests/minute)
- CSRF token generation via `generateCSRFToken()` (currently not enforced in UI)

**Data Sync:**
- Cloud-first: Firebase Firestore for authenticated users
- Fallback: localStorage for offline/guest users
- Dual-write pattern in `saveData()` - tries Firebase first, falls back to localStorage
- Dual-read pattern in `loadData()` - tries Firebase first, falls back to localStorage

**Device Experience:**
- Mobile detection via `detectMobileDevice()` - checks user agent, touch capability, screen size
- CSS classes added to body: `mobile-device`, `desktop-device`, `touch-device`
- Responsive breakpoint at 1024px (max-width for mobile)
- Desktop-only and mobile-only UI sections controlled via CSS media queries
- Touch interaction handling via `MobileInteractions` class for swipe, pull-to-refresh

---

*Architecture analysis: 2026-02-13*
