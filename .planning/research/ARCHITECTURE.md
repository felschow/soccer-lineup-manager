# Architecture Research

**Domain:** iOS Mobile App with Real-Time Game Tracking
**Researched:** 2026-02-28
**Confidence:** HIGH

## Standard Architecture

### System Overview
```
┌─────────────────────────────────────────────────────────────┐
│                     iOS Application                          │
├─────────────────────────────────────────────────────────────┤
│  SwiftUI Views Layer                                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────┐      │
│  │  Auth    │ │  Team    │ │  Game    │ │  Timer    │      │
│  │  Views   │ │  Views   │ │  Views   │ │  Views    │      │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └─────┬─────┘      │
│       │            │            │              │            │
├───────┴────────────┴────────────┴──────────────┴───────────┤
│  View Models (@Observable)                                   │
│  ┌──────────────┐ ┌─────────────┐ ┌──────────────┐         │
│  │ AuthViewModel│ │ TeamViewModel│ │ GameViewModel│         │
│  │              │ │              │ │              │         │
│  │ • Sign in    │ │ • Roster     │ │ • Timer      │         │
│  │ • Sign out   │ │ • Players    │ │ • Subs       │         │
│  │ • User state │ │ • Stats      │ │ • Play time  │         │
│  └──────┬───────┘ └──────┬──────┘ └──────┬───────┘         │
│         │                │                │                 │
├─────────┴────────────────┴────────────────┴─────────────────┤
│  Domain Layer (Business Logic)                               │
│  ┌────────────┐  ┌────────────┐  ┌─────────────┐           │
│  │ GameEngine │  │ SubManager │  │ PlayTimeCalc│           │
│  │            │  │            │  │             │           │
│  │ • Timer    │  │ • Validate │  │ • 50% rule  │           │
│  │ • Periods  │  │ • Suggest  │  │ • Warnings  │           │
│  │ • State    │  │ • Execute  │  │ • Balance   │           │
│  └─────┬──────┘  └─────┬──────┘  └──────┬──────┘           │
│        │               │                 │                  │
├────────┴───────────────┴─────────────────┴──────────────────┤
│  Repository Layer (Data Coordination)                        │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐       │
│  │ TeamRepo     │  │ GameRepo     │  │ UserRepo    │       │
│  │              │  │              │  │             │       │
│  │ • Sync       │  │ • Sync       │  │ • Profile   │       │
│  │ • Cache      │  │ • Cache      │  │ • Prefs     │       │
│  │ • Offline    │  │ • Offline    │  │ • Auth      │       │
│  └──────┬───────┘  └──────┬───────┘  └──────┬──────┘       │
│         │                 │                  │              │
├─────────┴─────────────────┴──────────────────┴──────────────┤
│  Data Layer (Storage Abstraction)                            │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐       │
│  │ RemoteSource │  │ LocalSource  │  │ SyncManager │       │
│  │              │  │              │  │             │       │
│  │ • Firebase   │  │ • SwiftData  │  │ • Conflicts │       │
│  │ • Firestore  │  │ • Core Data  │  │ • Queue     │       │
│  │ • Auth       │  │ • UserDef    │  │ • Strategy  │       │
│  └──────────────┘  └──────────────┘  └─────────────┘       │
└─────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

| Component | Responsibility | Typical Implementation |
|-----------|----------------|------------------------|
| **Views** | UI rendering, user input | SwiftUI views, pure presentation |
| **ViewModels** | UI state, user actions | @Observable classes, bind to views |
| **Domain** | Business rules, calculations | Pure Swift structs/classes, no dependencies |
| **Repositories** | Data orchestration, caching | Protocol-based, manage local/remote sync |
| **Data Sources** | Raw data access | Firebase SDK, SwiftData, UserDefaults |
| **Sync Manager** | Offline queue, conflict resolution | Background operations, merge strategies |

## Recommended Project Structure

```
SimpleSquad/
├── App/
│   ├── SimpleSquadApp.swift          # App entry point
│   ├── AppDelegate.swift             # Lifecycle, notifications
│   └── Config/
│       ├── Environment.swift         # Dev/prod configs
│       └── FirebaseConfig.plist
│
├── Features/                          # Feature-based modules
│   ├── Authentication/
│   │   ├── Views/
│   │   │   ├── SignInView.swift
│   │   │   └── SignUpView.swift
│   │   ├── ViewModels/
│   │   │   └── AuthViewModel.swift
│   │   └── Models/
│   │       └── User.swift
│   │
│   ├── Teams/
│   │   ├── Views/
│   │   │   ├── TeamListView.swift
│   │   │   ├── TeamDetailView.swift
│   │   │   ├── RosterView.swift
│   │   │   └── PlayerEditView.swift
│   │   ├── ViewModels/
│   │   │   ├── TeamListViewModel.swift
│   │   │   └── TeamDetailViewModel.swift
│   │   └── Models/
│   │       ├── Team.swift
│   │       └── Player.swift
│   │
│   ├── Game/
│   │   ├── Views/
│   │   │   ├── GameSetupView.swift
│   │   │   ├── GameFieldView.swift      # Visual lineup
│   │   │   ├── SubstitutionView.swift   # Quick subs
│   │   │   └── PlayTimeView.swift       # Stats dashboard
│   │   ├── ViewModels/
│   │   │   ├── GameViewModel.swift
│   │   │   └── TimerViewModel.swift
│   │   └── Models/
│   │       ├── Game.swift
│   │       ├── GameState.swift
│   │       └── Period.swift
│   │
│   └── History/
│       ├── Views/
│       │   ├── GameHistoryView.swift
│       │   └── StatsView.swift
│       ├── ViewModels/
│       │   └── HistoryViewModel.swift
│       └── Models/
│           └── GameResult.swift
│
├── Domain/                            # Business logic (framework-agnostic)
│   ├── GameEngine/
│   │   ├── GameTimer.swift           # Timer logic
│   │   ├── PeriodManager.swift       # Period transitions
│   │   └── GameStateManager.swift    # Game state machine
│   ├── Substitutions/
│   │   ├── SubstitutionEngine.swift  # Validation, suggestions
│   │   └── PlayTimeCalculator.swift  # 50% rule, warnings
│   └── Formations/
│       ├── FormationManager.swift    # 4v4, 7v7, 9v9 configs
│       └── PositionValidator.swift
│
├── Data/
│   ├── Repositories/
│   │   ├── Protocols/
│   │   │   ├── TeamRepositoryProtocol.swift
│   │   │   ├── GameRepositoryProtocol.swift
│   │   │   └── UserRepositoryProtocol.swift
│   │   └── Implementations/
│   │       ├── TeamRepository.swift
│   │       ├── GameRepository.swift
│   │       └── UserRepository.swift
│   │
│   ├── Sources/
│   │   ├── Remote/
│   │   │   ├── FirebaseAuthService.swift
│   │   │   ├── FirestoreService.swift
│   │   │   └── NetworkMonitor.swift
│   │   └── Local/
│   │       ├── SwiftDataManager.swift     # Offline storage
│   │       ├── UserDefaultsManager.swift  # Prefs
│   │       └── Models/
│   │           ├── TeamEntity.swift
│   │           ├── GameEntity.swift
│   │           └── PlayerEntity.swift
│   │
│   └── Sync/
│       ├── SyncCoordinator.swift     # Orchestrates sync
│       ├── OfflineQueue.swift        # Pending operations
│       └── ConflictResolver.swift    # Merge strategies
│
├── Core/
│   ├── Extensions/
│   │   ├── View+Extensions.swift
│   │   ├── Color+Theme.swift
│   │   └── Date+Formatting.swift
│   ├── Utilities/
│   │   ├── Logger.swift
│   │   ├── HapticManager.swift       # Touch feedback
│   │   └── NotificationManager.swift # Timer alerts
│   └── Design/
│       ├── Theme.swift
│       ├── Typography.swift
│       └── Components/
│           ├── PrimaryButton.swift
│           ├── PlayerCard.swift
│           └── FieldRenderer.swift   # Soccer field visual
│
└── Tests/
    ├── UnitTests/
    │   ├── DomainTests/
    │   │   ├── GameEngineTests.swift
    │   │   └── PlayTimeCalculatorTests.swift
    │   └── RepositoryTests/
    └── UITests/
        └── GameFlowTests.swift
```

## Architectural Patterns

### Pattern 1: MVVM with Clean Architecture
**What:** Views observe ViewModels, which orchestrate Repositories, which coordinate Domain logic and Data sources.

**When to use:** Complex app with multiple data sources (local + remote), need for testability, and clear separation of concerns. Perfect for this app's offline-first + Firebase sync needs.

**Trade-offs:**
- Pro: Clear boundaries, testable business logic, SwiftUI-native with @Observable
- Pro: Domain layer is framework-agnostic (easy to test, reuse, migrate)
- Pro: Repositories abstract sync complexity from ViewModels
- Con: More files/boilerplate than simpler architectures
- Con: Requires discipline to maintain boundaries (easy to leak logic into ViewModels)

### Pattern 2: Offline-First with Sync Queue
**What:** All writes go to local database first, background sync pushes to Firebase when online. Reads prefer local cache.

**When to use:** Apps that must work without internet (soccer fields often have poor signal). Essential for this use case.

**Trade-offs:**
- Pro: App never blocks on network, instant writes
- Pro: Resilient to connection drops during live games
- Pro: Better UX (no loading spinners for writes)
- Con: Sync conflicts must be handled (last-write-wins for game data is acceptable)
- Con: Requires careful state management (local may diverge from remote)

### Pattern 3: Feature-Based Module Organization
**What:** Group by feature (Teams, Game, History) rather than layer (Views, Models).

**When to use:** Medium-to-large apps where features have distinct lifecycles. Enables parallel development and easier navigation.

**Trade-offs:**
- Pro: Related code co-located (easier to find, modify, delete)
- Pro: Reduces merge conflicts across team members
- Pro: Clear feature ownership
- Con: Shared models may need to live in Core or be duplicated
- Con: Can be over-engineering for very small apps (not this one)

### Pattern 4: Observable ViewModels (SwiftUI Native)
**What:** Use `@Observable` macro (iOS 17+) instead of `ObservableObject` for ViewModels. Views automatically re-render on state changes.

**When to use:** Modern SwiftUI apps targeting iOS 17+. Simpler than Combine/ObservableObject.

**Trade-offs:**
- Pro: Less boilerplate than `@Published` properties
- Pro: Better performance (granular observation)
- Pro: Simpler mental model for state management
- Con: Requires iOS 17+ (acceptable for 2026 App Store release)

### Pattern 5: Repository Pattern with Protocol Abstraction
**What:** Repositories implement protocols, inject dependencies. ViewModels depend on protocols, not concrete implementations.

**When to use:** Need to swap implementations (e.g., mock data for tests, migrate from Firebase to alternative backend).

**Trade-offs:**
- Pro: Testable ViewModels (inject mock repositories)
- Pro: Can swap data sources without changing ViewModels
- Pro: Clear contracts between layers
- Con: More upfront abstraction (worth it for this complexity)

## Data Flow

### Request Flow (Offline-First)

```
User Action → View → ViewModel → Repository
                                     ↓
                            ┌────────┴────────┐
                            ↓                 ↓
                       Local Storage      Sync Queue
                       (immediate)       (background)
                            ↓                 ↓
                       Update UI         Firebase
                                        (when online)
```

**Example: User makes a substitution during game**
1. `GameView` receives tap on player card
2. `GameViewModel.makeSubstitution(out: player1, in: player2)`
3. `GameRepository.updateGameState(newState)`
4. **Local:** SwiftData saves immediately → UI updates
5. **Background:** SyncQueue.enqueue(operation: .updateGame)
6. **When online:** SyncCoordinator pushes to Firestore

### State Management

**Three-Layer State:**
```
┌─────────────────────────────────────┐
│ View State (SwiftUI @State)         │  ← Transient UI state
│ • Selected tab                      │     (sheet shown, animation)
│ • Alert visibility                  │
│ • Animation triggers                │
└─────────────────────────────────────┘
             ↑
┌─────────────────────────────────────┐
│ ViewModel State (@Observable)       │  ← App/feature state
│ • Current game                      │     (persisted in domain)
│ • Timer running                     │
│ • Player list                       │
└─────────────────────────────────────┘
             ↑
┌─────────────────────────────────────┐
│ Domain State (Models)               │  ← Source of truth
│ • Game entity in SwiftData          │     (survives app restarts)
│ • Firestore documents               │
└─────────────────────────────────────┘
```

**State Flow for Game Timer:**
```
Timer Tick (Domain)
   ↓
GameEngine.updateElapsedTime()
   ↓
Repository saves to SwiftData
   ↓
ViewModel observes change
   ↓
SwiftUI View re-renders
```

### Key Data Flows

**1. App Launch (Offline → Online Sync)**
```
App Start
   ↓
Load from SwiftData (always available)
   ↓
Display UI (instant, may be stale)
   ↓
[Background] Check network
   ↓
If online: Sync with Firestore
   ↓
Merge remote changes
   ↓
Update UI if data changed
```

**2. Create Team (Optimistic UI)**
```
User taps "Create Team"
   ↓
ViewModel.createTeam(name, players)
   ↓
Repository.save(team) → SwiftData (immediate)
   ↓
UI shows new team instantly
   ↓
[Background] SyncQueue.enqueue(.createTeam)
   ↓
When online: Firestore.addDocument()
   ↓
Update local entity with Firestore ID
```

**3. Live Game Updates (High-Frequency Writes)**
```
Timer tick every second
   ↓
GameEngine updates elapsed time
   ↓
Repository throttles writes (batch every 5s)
   ↓
SwiftData batch update
   ↓
[Background] Debounced sync to Firestore
   (prevents 60+ writes/minute during game)
```

**4. Conflict Resolution (Rare Edge Case)**
```
User edits team offline
   ↓
Different device edits same team
   ↓
Both sync when online
   ↓
ConflictResolver detects timestamp mismatch
   ↓
Strategy: Last-write-wins (acceptable for coaching app)
   ↓
Overwrite local with newer remote data
   ↓
Notify user if major conflict
```

## Scaling Considerations

### Current Scale (MVP)
- Single coach per team
- 10-15 teams per coach
- 20-30 games per season
- 8-12 players per team
- **Data size:** <1MB per coach per season

### Bottlenecks to Monitor

**1. Real-Time Game Updates**
- **Risk:** Timer ticking every second → excessive Firestore writes
- **Solution:** Batch writes, debounce sync to every 5-10 seconds during live game
- **Implementation:** `SyncCoordinator` with configurable throttle

**2. Offline Queue Growth**
- **Risk:** Poor connection + long game = large pending operation queue
- **Solution:** Compression, operation coalescing (merge sequential updates)
- **Implementation:** `OfflineQueue` deduplicates game state updates

**3. SwiftData Performance**
- **Risk:** Fetching all games/teams on every view
- **Solution:** Use SwiftData predicates, lazy loading, pagination for history
- **Implementation:** `@Query` with filters, limit to current season by default

**4. Firebase Pricing**
- **Risk:** High read/write counts during active games
- **Solution:** Offline-first architecture reduces reads, batched writes reduce costs
- **Monitoring:** Firebase usage dashboard, alert at 80% of free tier

### Future Growth (v2+)

**Multi-Coach Teams (Not MVP)**
- **Challenge:** Real-time collaboration, conflict resolution
- **Approach:** Firestore real-time listeners, operational transforms (CRDT-like)
- **Complexity:** 5x increase in sync logic

**Season Analytics**
- **Challenge:** Aggregating 50+ games per team
- **Approach:** Pre-computed stats in Firestore, Cloud Functions for aggregation
- **Storage:** Separate analytics collection, updated on game completion

**Export/Backup**
- **Approach:** iCloud sync via SwiftData, or manual JSON export
- **Complexity:** Low, serialize models to JSON

## Anti-Patterns

### Anti-Pattern 1: ViewModels Directly Call Firebase
**What people do:** Put `Firestore.collection().addDocument()` in ViewModel

**Why it's wrong:**
- Violates separation of concerns
- Impossible to test without Firebase SDK
- Can't swap to different backend
- No offline support

**Do this instead:** ViewModel calls Repository protocol, Repository handles Firebase + SwiftData coordination

### Anti-Pattern 2: Massive God ViewModels
**What people do:** Single `GameViewModel` handles timer, substitutions, play time, UI state, networking

**Why it's wrong:**
- 1000+ line files
- Impossible to test specific logic
- Violates Single Responsibility Principle

**Do this instead:**
- `GameViewModel` orchestrates, delegates to:
  - `GameEngine` (domain logic)
  - `SubstitutionEngine` (business rules)
  - `PlayTimeCalculator` (calculations)
- Keep ViewModels thin (< 200 lines)

### Anti-Pattern 3: Synchronous Network Calls on Main Thread
**What people do:** Block UI while waiting for Firebase response

**Why it's wrong:**
- Freezes app during network delay
- Terrible UX on soccer fields with spotty signal
- App Store rejection risk (ANR - App Not Responding)

**Do this instead:** All network calls via `async/await`, optimistic UI updates from local cache

### Anti-Pattern 4: No Local Persistence
**What people do:** Fetch from Firebase on every app launch, show loading spinner

**Why it's wrong:**
- App unusable without internet (defeats purpose on soccer fields)
- Slow startup, poor UX
- Wastes Firebase reads

**Do this instead:** SwiftData as single source of truth for UI, background sync to Firebase

### Anti-Pattern 5: Over-Engineering Sync Logic
**What people do:** Implement complex operational transforms, CRDTs, vector clocks

**Why it's wrong:**
- Single coach per team = no real-time collaboration conflicts
- Last-write-wins is acceptable for this domain
- Weeks of dev time for marginal benefit

**Do this instead:** Simple timestamp-based conflict resolution, notify user on rare conflicts

### Anti-Pattern 6: Global Mutable State
**What people do:** Singleton `AppState` class with all game/team data

**Why it's wrong:**
- Unpredictable state changes
- Hard to debug race conditions
- Breaks SwiftUI's unidirectional data flow

**Do this instead:** SwiftUI `@Environment` for dependency injection, `@Observable` ViewModels for feature state

### Anti-Pattern 7: Premature Optimization
**What people do:** Build complex caching layer, custom sync protocol before validating MVP

**Why it's wrong:**
- 90% of optimization work is wasted before user feedback
- Over-engineered for actual scale (10-20 teams)

**Do this instead:** Use Firebase/SwiftData defaults, profile with Instruments after MVP, optimize proven bottlenecks

## Integration Points

### External Services

**1. Firebase/Firestore**
- **Purpose:** Remote data persistence, user authentication
- **Integration:** FirebaseAuth for auth, Firestore SDK for data
- **Offline:** Use `enablePersistence()` for Firestore cache, but **don't rely on it** (SwiftData is source of truth)
- **Error Handling:** Network errors → queue in local sync, retry with exponential backoff

**2. Apple Services**
- **Sign in with Apple:** Required for App Store (offer alongside email/password)
- **Push Notifications:** Timer alerts, substitution reminders (future feature)
- **Haptics:** Substitution feedback, timer warnings (use `UIImpactFeedbackGenerator`)
- **StoreKit:** In-app purchases for premium features (future monetization)

**3. Analytics (Optional for MVP)**
- **Firebase Analytics:** User behavior, feature usage
- **Crashlytics:** Crash reporting
- **Privacy:** Ensure compliance with App Store privacy requirements

### Internal Module Boundaries

**Clear Contracts:**
```swift
// Repository Protocol (boundary between ViewModel and Data layers)
protocol GameRepositoryProtocol {
    func getCurrentGame() async throws -> Game?
    func saveGame(_ game: Game) async throws
    func updateGameState(_ state: GameState) async throws
}

// Domain Service (pure business logic, no iOS dependencies)
protocol PlayTimeCalculatorProtocol {
    func calculatePlayTime(for player: Player, in game: Game) -> TimeInterval
    func needsSubstitution(player: Player, minimumPlayTime: Double) -> Bool
    func suggestSubstitutions(game: Game) -> [SubstitutionRecommendation]
}
```

**Dependency Flow:** Views → ViewModels → Repositories → Domain ← Data Sources
- Arrows point **inward** (Dependency Inversion)
- Domain layer has **zero** iOS/Firebase dependencies
- Can test business logic without UIKit/SwiftUI

## Build Order Recommendation

**Phase 1: Foundation (Week 1)**
1. Project setup (Xcode, Firebase, SwiftData schema)
2. Authentication (sign in, sign up, Sign in with Apple)
3. Team CRUD (create, list, edit, delete teams)
4. Player roster management

**Phase 2: Game Core (Week 2)**
5. Game setup (formation selection, player assignment)
6. Field visualization (SwiftUI canvas, drag-drop)
7. Game timer (start/stop, period transitions)
8. Basic substitution (tap to swap)

**Phase 3: Smart Features (Week 3)**
9. Play time tracking (calculate per player)
10. 50% rule enforcement (warnings, suggestions)
11. Substitution suggestions (algorithm)
12. Offline sync (SwiftData + Firebase coordination)

**Phase 4: Polish (Week 4)**
13. Game history (completed games, stats)
14. Season analytics (play time trends)
15. Settings (preferences, export data)
16. App Store submission (screenshots, metadata)

**Critical Path:** Auth → Teams → Game Timer → Offline Sync
**Parallelizable:** UI polish, analytics, settings

## Sources

**Architecture Patterns:**
- Apple SwiftUI Documentation (2024-2025): @Observable, SwiftData
- Clean Architecture (Robert Martin): Dependency inversion, separation of concerns
- Firebase iOS SDK Documentation: Offline persistence, authentication

**Existing Codebase Analysis:**
- `/Users/ianfelschow/soccer-lineup-manager/app.js` (5365 lines, monolithic vanilla JS)
- `/Users/ianfelschow/soccer-lineup-manager/firebase-service.js` (379 lines, service layer pattern)
- `/Users/ianfelschow/soccer-lineup-manager/sw.js` (233 lines, PWA offline support)
- Current architecture: Global state, direct DOM manipulation, event-driven
- Pain points: No clear separation of concerns, hard to test, desktop/mobile modes mixed

**Domain Knowledge:**
- Youth soccer coaching requirements (50% play time rule, 4v4-9v9 formats)
- Real-time constraints (timer accuracy, quick substitutions during live games)
- Offline-first necessity (soccer fields often lack reliable connectivity)

---
*Architecture research for: Youth Soccer Coaching Mobile App*
*Researched: 2026-02-28*
