# Architecture

**Analysis Date:** 2026-02-28

## Pattern Overview

**Overall:** Monolithic single-page application (SPA) with modular layer separation

**Key Characteristics:**
- Single HTML file (`index.html`) serving the entire application
- Class-based object-oriented architecture with global state management
- Direct DOM manipulation without virtual DOM
- Firebase backend for authentication, data persistence, and real-time sync
- Service-oriented modules for cross-cutting concerns (auth, errors, logging, security)
- Progressive Web App (PWA) architecture with service worker caching

## Layers

**Presentation Layer:**
- Purpose: Render UI and handle user interactions
- Location: `index.html`, `styles.css`, DOM event listeners in `app.js`
- Contains: HTML templates, CSS styling, DOM queries and manipulation, UI state management
- Depends on: Application Logic layer
- Used by: End users via browser

**Application Logic Layer:**
- Purpose: Orchestrate business logic, manage game state, and coordinate features
- Location: `app.js` (main SoccerApp class) and supporting helper classes
- Contains: Team management, game management, lineup management, timer logic, view management
- Depends on: Data Access layer, Error handling, Security, Logger
- Used by: Presentation layer

**Data Access Layer:**
- Purpose: Abstract database operations and provide service interfaces
- Location: `firebase-service.js` (FirebaseService class)
- Contains: Authentication, team CRUD operations, game CRUD operations, data persistence
- Depends on: Firebase SDK, Security utilities
- Used by: Application Logic layer

**Infrastructure/Support Layer:**
- Purpose: Provide cross-cutting concerns and utilities
- Location: `config.js`, `error-handler.js`, `logger.js`, `security-utils.js`, `sw.js`
- Contains: Configuration management, error handling, logging, input validation, rate limiting
- Depends on: Nothing (foundation layer)
- Used by: All layers

## Data Flow

**User Authentication:**

1. User submits email/password or initiates Google OAuth in `index.html` form
2. `SoccerApp.handleLogin()` or `handleGoogleLogin()` receives user credentials
3. Calls `FirebaseService.signInWithEmail()` or `signInWithGoogle()`
4. Firebase SDK authenticates with backend
5. `FirebaseService` fires `onAuthStateChanged()` listener
6. `SoccerApp` updates `isAuthenticated` state and calls `app.init()` to initialize UI
7. `FirebaseService.createUserProfile()` creates or updates user document in Firestore
8. UI transitions to main app view with team list

**Team Management Flow:**

1. User creates team via form in `index.html`
2. `SoccerApp.createTeam()` validates input using `SecurityUtils.validateInput()`
3. Calls `FirebaseService.saveTeam()` with team data
4. FirebaseService adds metadata (userId, timestamps) and stores in Firestore
5. Returns team ID to application logic
6. `SoccerApp` adds team to local `this.teams` array
7. `SoccerApp.renderTeams()` updates UI with new team

**Game Lineups and Field Rendering:**

1. User selects team and starts game via form
2. `SoccerApp.startGame()` creates game object with lineup positions
3. User drags players onto field or selects from modal
4. `SoccerApp.handlePlayerSelection()` or drag handlers update player positions
5. `SoccerApp.renderField()` draws field with player assignments
6. User completes game, calls `SoccerApp.completeGame()`
7. `FirebaseService.saveGame()` persists complete game record with final lineup to Firestore

**Data Persistence Flow:**

1. Game or team is modified in memory
2. User triggers save action (explicit or auto-save)
3. `FirebaseService` checks `SecurityUtils.checkRateLimit()`
4. Validates data with `SecurityUtils.validateInput()`
5. Sends to Firestore with metadata
6. Service worker caches static assets
7. Background sync (IndexedDB) queues offline changes
8. When online, syncs queued data to Firebase

**State Management:**

- Global state lives in `SoccerApp` class instance (`window.app`)
- State includes: `teams`, `currentTeam`, `currentGame`, `currentPeriod`, `currentView`, `gameTimer`, `isAuthenticated`
- Local storage persists team/game IDs for quick recovery
- Firebase Firestore is single source of truth for persistent data
- Real-time listeners (future implementation) would sync state across tabs

## Key Abstractions

**SoccerApp Class:**
- Purpose: Main application controller
- Examples: `app.js` lines 74-4470
- Pattern: Single large class with 100+ methods organized into logical sections via comments
- Responsibilities: UI rendering, state management, event coordination, business logic

**FirebaseService Class:**
- Purpose: Abstract Firebase backend operations
- Examples: `firebase-service.js`
- Pattern: Service class wrapping Firebase SDK with auth state listener
- Provides: Authentication (email, Google), team/game CRUD, user profiles, data querying

**ErrorHandler Class:**
- Purpose: Centralized error capture and reporting
- Examples: `error-handler.js` lines 1-170
- Pattern: Global error handler with queue management to prevent spam
- Captures: JavaScript errors, unhandled promises, network errors; distinguishes critical vs. non-critical

**SecurityUtils Class:**
- Purpose: Input validation and rate limiting
- Examples: `security-utils.js`
- Pattern: Validation rules as configuration objects with regex patterns
- Provides: Input sanitization, rate limiting, pattern validation

**MobileInteractions Class:**
- Purpose: Encapsulate touch and mobile-specific behaviors
- Examples: `app.js` lines 4549-4932
- Pattern: Detected and initialized only on mobile devices
- Provides: Touch ripples, haptic feedback, swipe navigation, long-press gestures

**PerformanceOptimizer Class:**
- Purpose: Optimize rendering and memory usage
- Examples: `app.js` lines 4989-5050
- Pattern: Debouncing, throttling, lazy loading utilities

**AppStartup Class:**
- Purpose: Manage initialization sequence
- Examples: `app.js` lines 5051-5119
- Pattern: Async initialization with dependency ordering

## Entry Points

**HTML Page Load:**
- Location: `index.html`
- Triggers: Browser navigates to page URL
- Responsibilities: Render splash screen, load scripts, establish DOM structure

**Script Loading Sequence:**
1. `config.js` - Environment detection and Firebase config
2. `production-config.js` - Override settings for production
3. `logger.js` - Simple logging utilities
4. `security-utils.js` - Validation and rate limiting setup
5. `error-handler.js` - Global error catching
6. Firebase SDK via CDN - Cloud services
7. `firebase-service.js` - Service layer initialization
8. `app.js` - Main application

**DOMContentLoaded Event:**
- Location: `app.js` lines 4474-4480
- Triggers: When DOM is fully parsed
- Responsibilities: Create `SoccerApp` instance and call `init()`

**SoccerApp.init():**
- Location: `app.js` lines 182-200
- Triggers: Asynchronously called from DOMContentLoaded
- Responsibilities: Initialize authentication, load teams, render initial UI, set up event listeners

**SoccerApp.initializeApp() (in AppStartup class):**
- Location: `app.js` lines 5120-5153
- Purpose: Sequence initialization after Firebase is ready
- Flow: Check auth, create FirebaseService, restore state, hydrate UI

## Error Handling

**Strategy:** Multi-layer error catching with user-friendly reporting and debug logging

**Patterns:**

**Global Error Listeners (error-handler.js):**
```javascript
// Catch uncaught JavaScript errors
window.addEventListener('error', (event) => {
    this.handleError({
        type: 'JavaScript Error',
        message: event.message,
        filename: event.filename,
        line: event.lineno,
        stack: event.error?.stack
    });
});

// Catch unhandled promise rejections
window.addEventListener('unhandledrejection', (event) => {
    this.handleError({
        type: 'Unhandled Promise Rejection',
        message: event.reason?.message || event.reason
    });
});
```

**Firebase Error Handling (firebase-service.js):**
```javascript
async signInWithEmail(email, password) {
    try {
        const userCredential = await this.auth.signInWithEmailAndPassword(email, password);
        return { success: true, user: userCredential.user };
    } catch (error) {
        return { success: false, error: error.message };
    }
}
```

**Error Suppression for Extensions (app.js):**
- Filters browser extension errors that don't affect app functionality
- Uses pattern matching to identify extension-related messages
- Prevents false error reports during initialization

**Initialization Grace Period:**
- ErrorHandler suppresses all errors for first 3 seconds during app startup
- Prevents spam from slow Firebase initialization

**Error Reporting:**
- Critical errors (Network, Authentication, Data Loss) show modal popups
- Non-critical errors show brief toast notifications
- All errors logged locally to localStorage for debugging (max 50 entries)
- Production mode disables debug logging but enables error reporting

## Cross-Cutting Concerns

**Logging:**
- Implementation: `logger.js` provides `window.secureLogger` with methods: debug, info, warn, error, success
- Usage: `window.secureLogger.debug('message', data)` throughout codebase
- Behavior: Debug/info logs suppressed in production; warn/error always logged

**Validation:**
- Implementation: `SecurityUtils.validateInput()` with rule objects for each input type
- Patterns: Email, team name, player name, game note with max length and regex patterns
- Sanitization: Trims whitespace, removes invalid characters
- Example: `securityUtils.validateInput('Team Name', 'teamName')` returns `{ valid, sanitized, error }`

**Authentication:**
- Implementation: Firebase Authentication with email/password and Google OAuth
- Enforcement: `SoccerApp.isAuthenticated` checked at init; redirects to login if not authenticated
- State Management: `FirebaseService.onAuthStateChanged()` listener updates app state
- Persistence: Firebase tokens managed by SDK; user profile stored in Firestore

**Rate Limiting:**
- Implementation: `SecurityUtils.checkRateLimit()` maintains sliding window per operation
- Threshold: 60 requests per minute per operation per user
- Usage: Called before Firebase operations to prevent abuse
- Returns: Boolean indicating if operation should proceed

**Device Detection:**
- Implementation: `SoccerApp.detectMobileDevice()` checks user agent and touch capability
- Usage: Routes to mobile-specific UI/interactions or desktop experience
- Storage: `this.isMobile`, `this.isTouch`, `this.isDesktop` boolean flags
- Mobile Features: Touch ripples, haptic feedback, swipe navigation via `MobileInteractions` class

## Architecture Decisions

**Monolithic vs. Modular:**
- Single `app.js` file (5365 lines) contains all game logic and UI rendering
- Organized into logical sections via comment headers but not separate modules
- Pro: Simple deployment, no build step needed
- Con: Difficult to navigate, maintain, and test individual features

**Object-Oriented Classes:**
- All major abstractions are ES6 classes: `SoccerApp`, `FirebaseService`, `ErrorHandler`, `SecurityUtils`, `MobileInteractions`
- Global instances created: `window.app`, `window.appConfig`, `window.secureLogger`, `window.errorHandler`, `window.firebaseService`
- Pro: Clear separation of concerns, reusable logic
- Con: Heavy reliance on global state

**Firebase Compat SDK:**
- Uses `firebase-compat` (Firebase SDK v9 compatibility layer)
- Chosen for simplicity: Can use `firebase.initializeApp()` and access via global objects
- Alternative would be modular SDK requiring more setup

**Client-Side Rendering:**
- No server-side rendering or frameworks
- DOM manipulation via native JavaScript: `document.getElementById()`, `innerHTML`, `appendChild()`
- Pro: No dependency on build tools
- Con: Manual DOM updates error-prone, no reactivity

**Progressive Web App (PWA):**
- Service worker caches static assets for offline use
- Uses `Cache-First` strategy for static content, `Network-First` for Firebase
- Manifest.json provides app metadata for install prompts
- Allows installation as native app on mobile

---

*Architecture analysis: 2026-02-28*
