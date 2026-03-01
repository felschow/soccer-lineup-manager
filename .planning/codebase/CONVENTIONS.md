# Coding Conventions

**Analysis Date:** 2026-02-28

## Naming Patterns

**Files:**
- Lowercase with hyphens for compound names: `error-handler.js`, `firebase-service.js`, `security-utils.js`
- Single-word files lowercase: `app.js`, `config.js`, `logger.js`, `sw.js`
- HTML file is `index.html`
- CSS file is `styles.css`

**Classes:**
- PascalCase for all class names: `Config`, `FirebaseService`, `ErrorHandler`, `SecurityUtils`, `SoccerApp`
- Classes use constructor-based initialization

**Functions:**
- camelCase for all function names: `initializeAuth()`, `setupEventListeners()`, `detectMobileDevice()`, `handleError()`
- Methods prefixed with action verbs: `get*`, `set*`, `create*`, `delete*`, `is*`, `handle*`, `setup*`, `initialize*`
- Async functions marked with `async` keyword and use `await` for promises
- Arrow functions used in event listeners and callbacks

**Variables:**
- camelCase for all variable names: `currentUser`, `isAuthenticated`, `draggedPlayer`, `gameTimer`, `errorQueue`
- Boolean variables prefixed with `is`, `has`, `can`, `should`: `isDesktop`, `isMobile`, `isAuthenticated`, `isInitializing`
- Constants use camelCase (not SCREAMING_SNAKE_CASE): `maxErrors`, `maxRequestsPerMinute`
- Private variables/methods prefixed with underscore: Not currently used; all properties are public

**DOM Elements:**
- camelCase for element references: `authPage`, `appContainer`, `userMenu`, `signInForm`
- ID attributes in HTML use camelCase: `authPage`, `userMenu`, `loginTabBtn`
- Data attributes use kebab-case: `data-tab="signin"`, `data-position`, `data-team-id`
- Class names use kebab-case: `.auth-modal`, `.mobile-device`, `.desktop-device`, `.touch-device`

**Objects and Data:**
- camelCase for property names: `userId`, `teamId`, `gameId`, `displayName`, `createdAt`, `updatedAt`
- Consistent key naming across all objects: all timestamps use `createdAt` and `updatedAt`

## Code Style

**Formatting:**
- No linter configured (no ESLint, Prettier, or Biome)
- Manual formatting observed:
  - 4 spaces for indentation (consistent in all files)
  - Opening braces on same line: `function() { ... }`
  - Space before opening brace: `if (condition) {`
  - No semicolons at end of lines (some statements omit them)
  - Line length varies, typically 80-120 characters

**Spacing:**
- Single blank line between method definitions
- Double blank lines between major sections (marked with `// ===== SECTION NAME =====`)
- Spaces around operators: `a === b`, `a || b`, `a && b`
- No space after function name in declarations: `function name()`, not `function name ()`
- Space in method calls for clarity: `forEach((item) => ...)`, `filter((x) => ...)`

**Quotes:**
- Single quotes for strings: `'development'`, `'teams'`, `'users'`
- Template literals for interpolation: `` `${variable}` ``
- Backticks used for multi-line strings in HTML generation

## Section Organization

All large files are organized with section headers using format:
```javascript
// ===== SECTION_NAME =====
```

Examples from `app.js`:
- `// ===== AUTHENTICATION =====`
- `// ===== DATA PERSISTENCE =====`
- `// ===== EVENT LISTENERS =====`
- `// ===== GAME TIMER FUNCTIONALITY =====`
- `// ===== HISTORY FUNCTIONALITY =====`

Examples from `firebase-service.js`:
- `// ===== AUTHENTICATION =====`
- `// ===== USER PROFILE =====`
- `// ===== TEAM MANAGEMENT =====`
- `// ===== REAL-TIME SYNC =====`

## Import/Script Organization

**Script Loading Order (from index.html):**
1. Configuration files first (`config.js`, `production-config.js`)
2. Utilities (`logger.js`, `security-utils.js`)
3. Error handler (`error-handler.js`)
4. External services (`firebase-*.js`)
5. Main application (`app.js`)
6. Service worker registration script

**Global Namespace:**
- All modules attach to `window` object: `window.config`, `window.logger`, `window.firebaseService`, `window.errorHandler`, `window.securityUtils`
- Services initialized as singletons: `window.appConfig = new Config()`, `window.errorHandler = new ErrorHandler()`
- No module system (no imports/exports); relies on script loading order

## Error Handling

**Pattern: Try-Catch with Result Objects**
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

**Pattern: Try-Catch with Error Reporting**
```javascript
async saveTeam(teamData) {
    if (!this.currentUser) throw new Error('User not authenticated');

    try {
        // ... operation
    } catch (error) {
        console.error('Error saving team:', error);
        if (window.errorHandler) {
            window.errorHandler.reportCustomError('Data Loss Error',
                'Failed to save team data', { error: error.message });
        }
        throw error;
    }
}
```

**Pattern: Silent Failures with Fallback**
```javascript
async getTeams() {
    if (!this.currentUser) return [];

    try {
        // ... query
        return teams;
    } catch (error) {
        console.error('Error getting teams:', error);
        return [];  // Silent fallback to empty array
    }
}
```

**Error Handler Class**: Comprehensive error handling via `window.errorHandler`:
- Catches unhandled JavaScript errors
- Catches unhandled promise rejections
- Catches network errors (fetch interception)
- Distinguishes between critical and non-critical errors
- Shows error toasts or modals based on error type
- Reports errors to localStorage for debugging
- Suppresses errors during app initialization

## Logging

**Framework:** Uses custom logger object `window.secureLogger`

**Levels:**
- `.debug()` - Only logs in development
- `.info()` - Only logs in development
- `.warn()` - Always logs
- `.error()` - Always logs
- `.success()` - Only logs in development

**Usage:** Logging prefixed with level markers:
```javascript
console.log('[DEBUG]', ...args);
console.warn('[WARN]', ...args);
```

**Production Behavior:**
- Debug and info calls suppressed when `window.PRODUCTION_MODE` is true
- Warnings and errors always visible
- Most console.log calls filtered through custom wrapper to suppress extension errors

## Comments

**Section Markers:**
Comments used to divide code into logical sections:
```javascript
// ===== AUTHENTICATION =====
// ===== DATA PERSISTENCE =====
// ===== EVENT LISTENERS =====
```

**Inline Comments:**
- Comment explains non-obvious logic: `// Match CSS breakpoint`, `// YYYY-MM-DD format`, `// Prevent error spam`
- Comments placed above the code they describe, not to the right

**JSDoc:**
Minimal JSDoc usage observed:
```javascript
/**
 * Firebase Service Layer
 * Handles authentication, data storage, and real-time sync
 */
class FirebaseService { ... }

/**
 * Security Utilities for Production
 * Input validation, sanitization, and rate limiting
 */
class SecurityUtils { ... }
```

Only used for file-level documentation, not for individual functions.

**No Function JSDoc:**
Individual functions generally lack JSDoc. Pattern:
```javascript
async signInWithEmail(email, password) {
    // No JSDoc - purpose is clear from name
    try { ... }
}
```

## Function Design

**Size:**
- Methods typically 5-40 lines
- Some larger methods: `init()` ~50 lines, `handleError()` ~40 lines
- Large methods (>100 lines) reserved for single-responsibility operations

**Parameters:**
- Async functions prefer parameter objects for configuration: `async saveTeam(teamData)`
- Simple getters take no parameters: `getCurrentUser()`, `isAuthenticated()`
- Event handlers passed as callbacks: `addEventListener('click', (e) => { ... })`

**Return Values:**
- Async functions return result objects: `{ success: true, user: ... }` or `{ success: false, error: ... }`
- Query functions return arrays or null: `getTeams()` returns array, `getCurrentGame()` returns object or null
- Falsy returns on error: many functions return `[]` or `null` on failure (silent failures)
- Boolean checks: `isAuthenticated()` returns boolean, `isDevelopment()` returns boolean

## Module Design

**Exports:**
All modules export via window assignment:
```javascript
window.appConfig = new Config();
window.errorHandler = new ErrorHandler();
window.securityUtils = new SecurityUtils();
window.firebaseService = new FirebaseService();
```

**Instance Pattern:**
Each service creates exactly one global instance. No factory functions or class factories used.

**Dependencies:**
Services access other services via window globals:
```javascript
if (window.errorHandler) {
    window.errorHandler.reportCustomError(...);
}
```

Defensive checks used since service may not be initialized yet.

**Initialization Order:**
Scripts loaded in sequence in HTML; each service depends only on services loaded before it.

## Defensive Programming

**Null Checks:**
Extensive use of optional chaining and defensive checks:
```javascript
const user = event.detail || window.firebaseService?.getCurrentUser();
const currentUser = window.firebaseService?.isAuthenticated() ? ... : null;
```

**Guard Clauses:**
Methods validate preconditions early:
```javascript
async saveTeam(teamData) {
    if (!this.currentUser) throw new Error('User not authenticated');
    // ... rest of implementation
}
```

**Delayed Initialization:**
Services check readiness before use:
```javascript
if (!window.firebaseService || !window.firebaseAuth || !window.firebaseDb) {
    setTimeout(() => this.initializeAuth(), 200);
    return;
}
```

## Browser Compatibility

**Extension Error Suppression:**
Custom console override filters out browser extension errors:
```javascript
function isExtensionError(message) {
    const extensionPatterns = [
        'chrome-extension://',
        'net::ERR_FILE_NOT_FOUND',
        'completion_list.html',
        // ... more patterns
    ];
    return extensionPatterns.some(pattern => message.includes(pattern));
}
```

**Mobile Detection:**
Device capability detection rather than user agent sniffing:
```javascript
const isTouchDevice = 'ontouchstart' in window || navigator.maxTouchPoints > 0;
const smallerDimension = Math.min(window.innerWidth, window.innerHeight);
const isSmallScreen = smallerDimension <= 1024;
```

---

*Convention analysis: 2026-02-28*
