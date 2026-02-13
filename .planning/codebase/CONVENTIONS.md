# Coding Conventions

**Analysis Date:** 2026-02-13

## Naming Patterns

**Files:**
- Lowercase with hyphens for utility/service files: `error-handler.js`, `firebase-service.js`, `security-utils.js`
- PascalCase for main app file (legacy): `app.js` (contains `SoccerApp` class)
- Descriptive names reflecting content purpose

**Classes:**
- PascalCase: `SoccerApp`, `ErrorHandler`, `FirebaseService`, `SecurityUtils`, `Config`
- Instantiated as global window properties: `window.appConfig`, `window.secureLogger`, `window.firebaseService`

**Methods:**
- camelCase: `detectMobileDevice()`, `setupGlobalErrorHandling()`, `validateInput()`, `handleError()`
- Descriptive prefixes for intent: `setup*` for initialization, `handle*` for event handlers, `get*` for getters, `is*` for boolean checks
- Example: `isExtensionError()`, `checkRateLimit()`, `preventXSS()`

**Variables:**
- camelCase: `isAuthenticated`, `currentTeam`, `draggedPlayer`, `errorQueue`
- Constants as properties on objects or in config maps with descriptive keys
- Example: `this.maxRequestsPerMinute`, `this.maxErrors`, `this.formationDefinitions`

**Functions:**
- Declared as class methods within classes
- Arrow functions used in event handlers and callbacks: `window.addEventListener('error', (event) => { ... })`
- Standalone utility functions rare; prefer class methods
- Example: `function isExtensionError(message) { ... }` - only for shared validation logic

**Properties/Fields:**
- camelCase: `this.teams`, `this.currentGame`, `this.isMobile`, `this.gameTimer`
- Grouped by concern with comment sections: authentication, game state, device detection
- Example grouping:
  ```javascript
  this.gameTimer = {
      isRunning: false,
      startTime: null,
      elapsedTime: 0
  };
  ```

## Code Style

**Formatting:**
- No explicit formatter config found (no .prettierrc, biome.json, etc.)
- 2-space or 4-space indentation observed in different files (inconsistent)
- Semicolons: Generally present at statement ends
- String quotes: Mix of single and double quotes observed
- Template literals used for string interpolation: `${variable}`

**Linting:**
- No ESLint config file (.eslintrc*) found
- No linting framework detected
- Code follows basic JavaScript style conventions by convention rather than automation

**Max Line Length:**
- Lines vary in length, no strict limit observed
- Range from 80 to 150+ characters

**Bracket Style:**
- Opening brace on same line: `if (condition) {`
- Closing brace on own line at block end
- Ternary operators allowed inline: `this.isMobile ? 'mobile-device' : 'desktop-device'`

## Import Organization

**Script Loading Order (in index.html):**
1. Early console suppression (inline in HTML)
2. Configuration: `config.js`
3. Production mode: `production-config.js`
4. Logging: `logger.js`
5. Security: `security-utils.js`
6. Error handling: `error-handler.js`
7. Firebase SDK (external CDN)
8. Firebase initialization (inline script)
9. Service layer: `firebase-service.js`
10. Main app: `app.js`

**Global Namespace:**
- All major services attached to `window` object for global access
- Examples: `window.appConfig`, `window.firebaseService`, `window.errorHandler`, `window.secureLogger`, `window.securityUtils`
- No module system (CommonJS/ES6 modules) used
- Concatenated scripts approach for deployment

**Dependencies:**
- Firebase SDK v9 (compat mode): `firebase-app-compat`, `firebase-auth-compat`, `firebase-firestore-compat`
- No npm packages or build tooling detected
- Vanilla JavaScript with Firebase library only

## Error Handling

**Try-Catch Pattern:**
- Used in service methods for database operations: `firebase-service.js` has 15+ try-catch blocks
- Used in critical initialization paths: `config.js`, `error-handler.js`
- Pattern in `FirebaseService` methods:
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

**Return Objects for Error Information:**
- Async methods return object with `success` boolean and error/data properties
- Pattern: `{ success: true, user: ... }` or `{ success: false, error: error.message }`
- No error throwing across service boundaries; errors returned in response object

**Global Error Handlers:**
- `window.addEventListener('error', ...)` - catches uncaught JavaScript errors
- `window.addEventListener('unhandledrejection', ...)` - catches unhandled promise rejections
- Browser extension error suppression: filters out known extension-related errors
- Console override: `console.error`, `console.warn`, `console.log` wrapped to filter extension messages

**Error Reporting:**
- Centralized in `ErrorHandler` class (`error-handler.js`)
- Errors enriched with context: timestamp, userAgent, URL, environment
- Stored in localStorage (limited to 50 errors) for debugging
- User-friendly messages shown for critical errors (network, auth, data loss)
- Toast notifications for non-critical errors

**Error Prevention:**
- Input validation in `SecurityUtils.validateInput()` before data operations
- Rate limiting with `checkRateLimit()` to prevent abuse
- CSRF token generation and validation available
- XSS prevention with `preventXSS()` method

## Logging

**Framework:** Custom `window.secureLogger` object (minimal implementation)

**Available Methods:**
- `debug(...args)` - logs if not in production
- `info(...args)` - logs if not in production
- `warn(...args)` - always logs
- `error(...args)` - always logs
- `success(message, data)` - logs if not in production

**Logging Patterns:**
- Conditional on production mode: `window.PRODUCTION_MODE` flag
- Console methods wrapped with log level prefix: `[DEBUG]`, `[INFO]`, `[WARN]`, `[ERROR]`, `[SUCCESS]`
- Firebase service logs connection retries: `console.log('Firebase auth not ready, retrying...')`
- Error handler logs captured errors in development: `console.error('Error captured:', enrichedError)`
- Direct console calls also present throughout: `console.error()`, `console.log()`, `console.warn()`

**When to Log:**
- Service initialization (Firebase ready state)
- Authentication state changes (user signed in/out)
- Error capture and reporting
- Non-critical informational events in development only

**No Logging Libraries:**
- No winston, bunyan, or pino
- No structured logging format
- Basic string concatenation for message construction

## Comments

**When to Comment:**
- Section headers with banner format:
  ```javascript
  // ===== DEVICE DETECTION FOR MOBILE VS DESKTOP PROTECTION =====
  // ===== AUTHENTICATION =====
  ```
- Explanation of non-obvious intent or workarounds
- Example: `// Don't show errors during app initialization` before conditional check
- Disable production features with explanatory comments:
  ```javascript
  // Production security hardening - TEMPORARILY DISABLED
  // Will re-enable after app is working properly
  ```

**Comment Style:**
- Single-line comments with `//`
- No multi-line block comments observed
- Comments on own line before code block
- Inline comments used sparingly

**JSDoc/TSDoc:**
- Minimal usage observed
- `firebase-service.js` has single JSDoc block at top:
  ```javascript
  /**
   * Firebase Service Layer
   * Handles authentication, data storage, and real-time sync
   */
  ```
- No method-level JSDoc documentation found
- No TypeScript type annotations (vanilla JavaScript)

## Function Design

**Size Guidelines:**
- Small to medium functions preferred
- `SoccerApp` class contains ~80 methods ranging from 5 to 50+ lines
- Methods under 30 lines most common
- Some UI rendering methods exceed 50 lines

**Parameters:**
- Typically 0-2 parameters per method
- Optional parameters use default values: `addPlayerRow(playerName = '', selectedPositions = [])`
- Event handlers receive `event` as single parameter
- Destructuring not heavily used; simple parameter passing

**Return Values:**
- Service methods return objects for error handling: `{ success: boolean, data?: any, error?: string }`
- Validation methods return detailed objects: `{ valid: boolean, sanitized?: string, error?: string }`
- UI methods often return `null` or undefined
- Callback-based event handlers typically return nothing
- Setter methods don't return values

**Async/Await:**
- Promise-based async operations use `async/await` throughout
- Example from `FirebaseService`:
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
- No `.then().catch()` chains in service code
- Single promise rejection handler for unhandled rejections globally

## Module Design

**Class-Based Architecture:**
- Main app logic: `class SoccerApp` in `app.js`
- Service layer: `class FirebaseService`, `class Config`, `class ErrorHandler`, `class SecurityUtils`
- ~6 classes total across codebase

**Exports:**
- Global window object instantiation pattern
- Example: `window.appConfig = new Config();`
- No module.exports, CommonJS, or ES6 exports
- Direct global assignment for access

**Initialization Order:**
- Classes instantiated immediately on script load when in global scope
- `SoccerApp` instantiated at end of `app.js`, calls `.init()` when DOM ready
- Firebase service subscribes to auth state in constructor
- Error handler sets up listeners in constructor

**Barrel Files:**
- Not used (no module system)
- Scripts loaded directly in `index.html` in dependency order

**Global State Management:**
- Main app state in `SoccerApp` instance: `window.app`
- Service state: `window.firebaseService`, `window.appConfig`, `window.securityUtils`
- Shared data via direct property access: `this.currentTeam`, `this.teams`, `this.gameTimer`
- No state management library (Redux, Vuex, etc.)

## Environment Handling

**Configuration:**
- `Config` class detects environment by hostname
- Development: localhost, 127.0.0.1
- Staging: hostname includes 'staging' or 'test'
- Production: GitHub Pages or custom domain

**Feature Flags:**
- `config.getFeatureFlags()` returns environment-specific settings
- Development: debugLogging=true, errorReporting=true, devTools=true
- Production: debugLogging=false, errorReporting=true, devTools=false

**Build Mode:**
- `window.PRODUCTION_MODE` flag controls logger behavior
- Set via `production-config.js`

## Validation & Sanitization

**Input Validation:**
- `SecurityUtils.validateInput(value, type)` validates by predefined rules
- Rules per type (teamName, playerName, email, gameNote):
  - maxLength check
  - regex pattern validation
  - required field check
- Returns: `{ valid: boolean, sanitized: string, error: string }`

**Sanitization:**
- HTML entity escaping: `replace /&/g, '&amp;'` etc.
- XSS prevention: `SecurityUtils.preventXSS()` uses textContent approach
- Type-specific sanitization (email lowercase, removes dangerous scripts)

---

*Convention analysis: 2026-02-13*
