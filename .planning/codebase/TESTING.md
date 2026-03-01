# Testing Patterns

**Analysis Date:** 2026-02-28

## Test Framework

**Status:** Not detected

**Testing Infrastructure:**
- No test framework installed (no Jest, Vitest, Mocha, Jasmine, or other testing frameworks detected)
- No test files found (no `.test.js`, `.spec.js`, `.test.ts`, `.spec.ts` files)
- No test configuration files (`jest.config.js`, `vitest.config.js`, `.mocharc.json`, etc.)
- No package.json with test dependencies
- No test scripts in any configuration

**Current Testing Approach:**
- Manual testing only
- No automated unit tests
- No integration tests
- No end-to-end tests

## Testing Gaps

**Critical Areas Lacking Tests:**

### 1. Authentication (`firebase-service.js`)
- No tests for email/password sign-in flow
- No tests for Google sign-in flow
- No tests for user profile creation
- No tests for sign-out flow
- No tests for auth state persistence
- Real Firebase dependency makes testing difficult

**Testable Code:**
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

### 2. Data Operations (`firebase-service.js`)
- No tests for team save/update/delete
- No tests for game save/update/delete
- No tests for query filtering
- No tests for pagination
- Firebase real-time listeners untested

**Critical Methods:**
- `saveTeam()` - Core data persistence
- `getTeams()` - Core data retrieval
- `saveGame()` - Game creation
- `getCurrentGame()` - Current game query

### 3. Error Handling (`error-handler.js`)
- No tests for error detection
- No tests for error categorization
- No tests for error reporting
- No tests for error UI display
- No tests for error deduplication

**Untested Functionality:**
```javascript
handleError(errorInfo) {
    // Multiple logic paths untested:
    // 1. Error suppression during initialization
    // 2. Error spam prevention
    // 3. Error enrichment with context
    // 4. Error severity classification
    // 5. User-friendly message mapping
}
```

### 4. Input Validation (`security-utils.js`)
- No tests for validation rules
- No tests for input sanitization
- No tests for HTML escaping
- No tests for rate limiting
- No tests for XSS prevention

**Validation Logic Untested:**
```javascript
validateInput(value, type) {
    // No tests for:
    // - Required field validation
    // - Length validation
    // - Pattern matching
    // - Type-specific rules
}
```

### 5. Main Application (`app.js`)
- No tests for team management
- No tests for game management
- No tests for player positioning
- No tests for lineup management
- No tests for view switching
- No tests for UI state management
- Massive test file (~5000+ lines) would require extensive breaking down

**Critical Untested Paths:**
- Mobile vs. desktop device detection
- Authentication state recovery
- Orientation change handling
- Data persistence/loading
- Timer functionality
- Player drag-and-drop logic
- Formation changes

### 6. Configuration (`config.js`)
- No tests for environment detection
- No tests for feature flag logic
- No tests for Firebase config injection

### 7. Logger (`logger.js`)
- No tests for conditional logging levels
- No tests for production mode behavior

## How Testing Should Be Implemented

### Recommended Framework & Setup

**Framework Choice:**
- **Vitest** recommended (lightweight, modern, ESM-first)
- **Jest** alternative (if ecosystem compatibility needed)
- Rationale: Browser-compatible with headless browser support via Playwright/Puppeteer for DOM testing

**Test File Structure:**
Should mirror source structure:
```
src/
├── services/
│   ├── firebase-service.js
│   └── __tests__/
│       └── firebase-service.test.js
├── utils/
│   ├── security-utils.js
│   └── __tests__/
│       └── security-utils.test.js
├── error-handler.js
└── __tests__/
    └── error-handler.test.js
```

### Test Organization Pattern

**Unit Test Structure (current codebase would need):**
```javascript
describe('FirebaseService', () => {
    let service;
    let mockAuth;
    let mockDb;

    beforeEach(() => {
        // Setup mocks
        mockAuth = {
            signInWithEmailAndPassword: vi.fn(),
            signOut: vi.fn(),
            onAuthStateChanged: vi.fn()
        };

        // Create service with mocked Firebase
        service = new FirebaseService();
        window.firebaseAuth = mockAuth;
        window.firebaseDb = mockDb;
    });

    afterEach(() => {
        vi.clearAllMocks();
    });

    describe('signInWithEmail', () => {
        it('should return success with user on valid credentials', async () => {
            mockAuth.signInWithEmailAndPassword.mockResolvedValue({
                user: { uid: '123', email: 'test@example.com' }
            });

            const result = await service.signInWithEmail('test@example.com', 'password');

            expect(result.success).toBe(true);
            expect(result.user.uid).toBe('123');
        });

        it('should return error object on invalid credentials', async () => {
            mockAuth.signInWithEmailAndPassword.mockRejectedValue(
                new Error('Invalid credentials')
            );

            const result = await service.signInWithEmail('test@example.com', 'wrong');

            expect(result.success).toBe(false);
            expect(result.error).toContain('Invalid');
        });
    });
});
```

### Mocking Strategy (for this codebase)

**Firebase Mocking:**
```javascript
const mockFirebaseAuth = {
    signInWithEmailAndPassword: vi.fn(),
    createUserWithEmailAndPassword: vi.fn(),
    signOut: vi.fn(),
    onAuthStateChanged: vi.fn(),
    signInWithPopup: vi.fn()
};

const mockFirebaseDb = {
    collection: vi.fn(() => ({
        doc: vi.fn(() => ({
            set: vi.fn(),
            get: vi.fn(),
            update: vi.fn(),
            delete: vi.fn()
        })),
        add: vi.fn(),
        where: vi.fn(() => ({
            where: vi.fn(() => ({
                orderBy: vi.fn(() => ({
                    limit: vi.fn(() => ({
                        get: vi.fn()
                    })),
                    get: vi.fn()
                }))
            }))
        }))
    }))
};

window.firebaseAuth = mockFirebaseAuth;
window.firebaseDb = mockFirebaseDb;
```

**Global Window Mocks:**
```javascript
beforeEach(() => {
    // Mock window globals
    window.errorHandler = {
        reportCustomError: vi.fn()
    };
    window.secureLogger = {
        debug: vi.fn(),
        info: vi.fn(),
        warn: vi.fn(),
        error: vi.fn()
    };
    window.securityUtils = {
        validateInput: vi.fn((val, type) => ({ valid: true, sanitized: val }))
    };
});
```

### Testing Priority (if starting now)

**High Priority (test first):**
1. `FirebaseService` - All auth and data methods
2. `SecurityUtils.validateInput()` - Input validation
3. `ErrorHandler.handleError()` - Error classification and reporting
4. Error handler categorization logic

**Medium Priority (test next):**
1. Device detection in `SoccerApp`
2. Configuration environment detection
3. Auth state recovery logic
4. Formation selection logic

**Low Priority (test later):**
1. UI rendering logic (requires DOM testing framework)
2. Player drag-and-drop mechanics
3. Mobile-specific interactions
4. Timer functionality

## Test Characteristics (if implemented)

### What to Test:
- Input validation boundaries
- Error case handling
- State transitions in auth flow
- Data transformation and formatting
- Edge cases (empty arrays, null values, missing properties)

### What NOT to Test:
- Firebase library behavior (assume it works)
- Browser DOM APIs (use real DOM or jsdom, not mocking)
- Third-party library internals
- CSS/styling

### Test Data (Fixtures):

**Sample User:**
```javascript
const mockUser = {
    uid: 'user-123',
    email: 'coach@example.com',
    displayName: 'Coach John',
    photoURL: null,
    createdAt: '2024-01-01T00:00:00Z',
    lastLoginAt: '2024-01-15T10:30:00Z'
};
```

**Sample Team:**
```javascript
const mockTeam = {
    id: 'team-456',
    userId: 'user-123',
    name: 'Eagles',
    players: ['Player1', 'Player2', ...],
    formation: '1-4-4-2',
    createdAt: '2024-01-01T00:00:00Z',
    updatedAt: '2024-01-15T10:30:00Z'
};
```

**Sample Game:**
```javascript
const mockGame = {
    id: 'game-789',
    userId: 'user-123',
    teamId: 'team-456',
    opponent: 'Tigers',
    date: '2024-01-20',
    lineup: { /* player positions */ },
    completed: null,  // null = active, timestamp = completed
    createdAt: '2024-01-15T00:00:00Z',
    updatedAt: '2024-01-15T10:30:00Z'
};
```

## Code Coverage Goals

**If Testing Framework Installed:**

**Target Coverage (realistic for this codebase):**
- Statements: 50% (focus on critical paths)
- Branches: 40% (focus on error handling)
- Functions: 60% (focus on service methods)
- Lines: 50%

**High Coverage Areas:**
- `firebase-service.js` - 80%+ (critical for data)
- `security-utils.js` - 85%+ (critical for security)
- `error-handler.js` - 70%+ (critical for UX)

**Lower Coverage Areas (OK to leave untested):**
- `app.js` - 20-30% (massive file, UI-heavy)
- DOM manipulation code - tested via manual testing

---

*Testing analysis: 2026-02-28*
