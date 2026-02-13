# Testing Patterns

**Analysis Date:** 2026-02-13

## Test Framework

**Test Infrastructure Status:**
- **No automated testing framework detected**
- No Jest, Vitest, Mocha, or other test runners configured
- No test configuration files (.jest.config.js, vitest.config.js, karma.conf.js, etc.)
- No test files (*.test.js, *.spec.js) found in codebase
- No testing dependencies in package.json (file not found; project uses vanilla HTML/JS)

**Testing Approach:**
- Manual testing via manual checklist document: `TESTING_CHECKLIST.md`
- Browser-based testing with developer console
- No automated test suites currently in place

## Manual Testing Documentation

**Testing Checklist Location:**
- `TESTING_CHECKLIST.md` - comprehensive manual testing guide

**Checklist Contents:**
- Test cases for user authentication flows
- Team creation and management workflows
- Field lineup and drag-and-drop interactions
- Period management and game timer functionality
- Data persistence and Firebase integration
- Mobile responsiveness validation
- Error handling and edge cases
- Browser compatibility verification

## Browser Testing Environment

**Tested Browsers (per manifest):**
- Chrome/Chromium
- Firefox
- Safari (desktop and iOS)
- Mobile browsers (iOS Safari, Chrome Mobile)

**Device Testing:**
- Desktop (1024px+ width)
- Tablet (768px-1024px width)
- Mobile (under 768px width)

**Responsive Breakpoints:**
- Desktop view: > 1024px
- Mobile view: <= 1024px
- Touch device detection via `ontouchstart` event listener

## Testing Patterns for New Code

### Error Handling Testing

**Location:** `error-handler.js` contains error capture mechanisms

**Pattern for Testing Error Handlers:**
```javascript
// Global error event listener
window.addEventListener('error', (event) => {
    // Test by throwing uncaught error
    // Verify error captured with: console.error('Error captured:', enrichedError);
});

// Unhandled promise rejection listener
window.addEventListener('unhandledrejection', (event) => {
    // Test by: Promise.reject(new Error('test'))
    // Verify captured in errorQueue
});

// Network error interception
const originalFetch = window.fetch;
window.fetch = async (...args) => {
    try {
        const response = await originalFetch(...args);
        if (!response.ok) {
            this.handleError({
                type: 'Network Error',
                message: `HTTP ${response.status}: ${response.statusText}`,
                url: args[0]
            });
        }
        return response;
    } catch (error) {
        this.handleError(...);
    }
};
```

**Manual Testing Approach:**
- Open browser DevTools console
- Verify `window.errorHandler` is initialized
- Throw test errors to verify capture
- Check localStorage for error history: `localStorage.getItem('app_errors')`
- Verify user-friendly error modals appear for critical errors

### Firebase Service Testing

**Pattern for Service Methods:**
- All service methods in `firebase-service.js` wrapped in try-catch
- Return standardized response object: `{ success: boolean, error?: string, data?: any }`
- Test by checking success flag before accessing returned data

**Example Test Pattern:**
```javascript
const result = await firebaseService.signInWithEmail(email, password);
if (result.success) {
    console.log('User:', result.user);
} else {
    console.error('Auth failed:', result.error);
}
```

**Firebase Testing Checklist:**
- Initialize Firebase with valid config: verify `window.firebaseApp`, `window.firebaseAuth`, `window.firebaseDb` exist
- Test auth state listener triggers auth change events
- Test data fetch from Firestore returns teams
- Test data save/update operations with validation
- Test error handling when Firebase is unavailable

### Input Validation Testing

**Pattern from `SecurityUtils`:**
```javascript
const validation = window.securityUtils.validateInput(inputValue, 'teamName');
if (validation.valid) {
    const sanitized = validation.sanitized;
    // Use sanitized value
} else {
    console.error('Validation error:', validation.error);
}
```

**Test Cases for Validation:**
- Required field validation
- Max length enforcement
- Pattern matching (regex)
- Sanitization output verification
- XSS prevention with `preventXSS()` method

### Rate Limiting Testing

**Pattern from `SecurityUtils`:**
```javascript
// Check if operation is rate-limited
const allowed = window.securityUtils.checkRateLimit('team_create', userId);
if (allowed) {
    // Proceed with operation
} else {
    console.warn('Rate limit exceeded');
}
```

**Manual Test:**
- Rapid-fire operations on same resource
- Verify rate limit kicks in after 60 requests per minute
- Check rate limiter state: `window.securityUtils.rateLimiter`

## Manual Testing Procedures

### Authentication Flow Testing

**Sign Up Flow:**
1. Navigate to app
2. Click "Sign Up" tab on auth page
3. Enter valid email and password
4. Submit form
5. Verify success message
6. Check `window.firebaseService.currentUser` is set
7. Verify app container becomes visible

**Sign In Flow:**
1. Existing user navigates to app
2. Enter email and password
3. Submit form
4. Verify user redirected to main app
5. Check user display name appears in header

**Sign Out Flow:**
1. User clicks user menu (avatar in header)
2. Click "Sign Out"
3. Verify auth page appears
4. Check `window.firebaseService.currentUser` is null

**Testing Error Cases:**
1. Invalid email format - should show validation error
2. Incorrect password - Firebase returns "wrong-password" error
3. Non-existent user - Firebase returns "user-not-found" error
4. All errors display user-friendly messages from `ErrorHandler`

### Game Functionality Testing

**Team Creation:**
1. Click "Create Team" button
2. Enter team name, players, formation
3. Submit form
4. Verify team appears in teams list
5. Check localStorage via `window.app.loadLocalData()`
6. Verify Firebase save with `window.firebaseService.saveTeam(team)`

**Game Setup:**
1. Select team from list
2. Click "Start Game"
3. Enter opponent name, game date, num periods
4. Select formation from dropdown
5. Verify field renders with correct positions
6. Verify players organized in sections

**Field Interactions (Desktop):**
1. Drag player from "Available Players" to field position
2. Verify player moves to position
3. Check bench updates
4. Drag player out of position to return to available
5. Verify period changes update lineup correctly

**Field Interactions (Mobile):**
1. Tap position on field
2. Modal appears with available players
3. Select player
4. Verify player assigned to position
5. Field re-renders correctly

**Game Timer:**
1. Navigate to Timer tab
2. Click Play button
3. Timer counts up (test with short duration)
4. Check period indicator updates
5. Test Next/Previous period buttons
6. Verify notifications for upcoming subs

**Table View:**
1. Navigate to Table tab
2. Verify lineups shown by period
3. Check player sitting count calculation
4. Mobile view shows accordion format
5. Desktop view shows standard table

### Data Persistence Testing

**Local Storage:**
- Verify `loadLocalData()` retrieves teams and games
- Check `saveLocalData()` persists current state
- Clear localStorage and verify app recovers
- Inspect with: `localStorage.getItem('teams')`, `localStorage.getItem('currentGame')`

**Firebase Sync:**
- Verify `onTeamsChange()` listener triggers on data updates
- Check real-time updates across browser tabs
- Test offline detection via error callbacks
- Verify sync on reconnection

### Error Scenario Testing

**Network Errors:**
1. Use DevTools network throttling to simulate offline
2. Trigger Firebase operation
3. Verify error handler catches fetch error
4. Check user sees error toast/modal
5. Verify error logged to errorQueue

**Extension Interference:**
1. With browser extensions enabled
2. Verify console doesn't show extension-related errors
3. Check `isExtensionError()` filter works
4. Verify app functionality unaffected

**Invalid State Recovery:**
1. Clear Firebase auth state while app open
2. Verify `checkAndRecoverAuthState()` re-authenticates
3. Check UI updates appropriately
4. Verify user prompted to sign in again

## Code Coverage Gaps

**Currently Untested Code Sections:**
- All service methods in `FirebaseService` (no unit tests)
- Complex UI rendering methods (`renderField()`, `renderAvailablePlayers()`)
- Drag-and-drop event handlers
- Game timer calculations
- Formation selection logic
- Mobile/desktop responsive behavior
- Error recovery paths
- Rate limiting beyond theoretical testing

## Performance Testing Approach

**Manual Performance Checks:**
1. Monitor DevTools Performance tab during startup
2. Check localStorage read/write times
3. Firebase latency via network tab
4. DOM rendering performance with large player lists
5. Memory usage over extended sessions

**No Automated Performance Testing:**
- No lighthouse CI
- No performance budgets
- No automated monitoring

## Browser Console Testing

**For Debugging and Manual Testing:**
- Access app state: `window.app`, `window.firebaseService`, `window.appConfig`
- Check error history: `window.errorHandler.getErrorHistory()`
- View error queue: `window.errorHandler.errorQueue`
- Test logger: `window.secureLogger.debug('test message')`
- Test validation: `window.securityUtils.validateInput('TeamName', 'teamName')`
- Check rate limiter: `window.securityUtils.rateLimiter`
- Firebase state: `window.firebaseAuth.currentUser`, `window.firebaseDb.collection('teams')`

## Recommended Testing Additions

**For Future Implementation:**
- Unit test framework (Jest or Vitest)
- Test files for critical services:
  - `firebase-service.test.js` - auth flows, CRUD operations
  - `security-utils.test.js` - validation, sanitization, rate limiting
  - `error-handler.test.js` - error capture and reporting
- Integration tests:
  - Auth + data flow
  - Team creation to game start workflow
  - Period progression and timer
- E2E tests with Playwright or Cypress:
  - Full user sign-up and game creation
  - Multi-device/browser compatibility
  - Error recovery scenarios
- Automated browser testing on CI/CD

## Testing Checklist Document

**File:** `TESTING_CHECKLIST.md`

**Purpose:** Step-by-step manual testing guide for quality assurance

**Covers:**
- Authentication workflows
- CRUD operations for teams and games
- Field interactions and drag-drop
- Data persistence
- Error handling
- Mobile responsiveness
- Cross-browser compatibility

**Usage:** Run through checklist before each release or major feature addition

---

*Testing analysis: 2026-02-13*
