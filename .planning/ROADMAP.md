# Roadmap: SimpleSquad

## Overview

SimpleSquad ships in 8 phases, moving from project foundation through the core game-day experience to polish. The critical path runs through Phases 1-6: once a coach can run a live game with smart substitution suggestions, the app delivers its core value. History (Phase 7) and offline/polish (Phase 8) round out the App Store-ready product.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Project Foundation** - Expo project, navigation, Firebase config, design system
- [ ] **Phase 2: Authentication** - Users can create accounts and sign in securely
- [ ] **Phase 3: Team & Roster** - Coaches can manage teams and players
- [ ] **Phase 4: Pre-Game Setup** - Coaches can take attendance and build lineups visually
- [ ] **Phase 5: Live Game Engine** - Coaches can run a game with timer, subs, and play time tracking
- [ ] **Phase 6: Smart Substitutions** - App warns about play time and suggests fair rotations
- [ ] **Phase 7: Game History & Stats** - Coaches can review past games and track season trends
- [ ] **Phase 8: Offline Sync & Polish** - App works without internet, launches fast, and shines in sunlight

## Phase Details

### Phase 1: Project Foundation
**Goal**: A working Expo app skeleton with navigation, Firebase connected, and a design system that enforces game-day usability from the start
**Depends on**: Nothing (first phase)
**Requirements**: None directly (enables all subsequent phases)
**Success Criteria** (what must be TRUE):
  1. Running `npx expo start` launches the app in iOS Simulator with tab navigation between placeholder screens (Home, Teams, Game, History)
  2. Firebase SDK is initialized and can read/write a test document to Firestore
  3. Design tokens exist for colors (high contrast), spacing, and typography with a minimum 60pt component size for action buttons
  4. TypeScript compiles with strict mode, ESLint and Prettier are configured
**Plans:** 2 plans

Plans:
- [ ] 01-01-PLAN.md — Expo project scaffold with TypeScript, navigation, and dev tooling
- [ ] 01-02-PLAN.md — Firebase SDK integration and design system tokens

### Phase 2: Authentication
**Goal**: Users can securely create accounts, sign in with multiple providers, and stay signed in across app restarts
**Depends on**: Phase 1
**Requirements**: AUTH-01, AUTH-02, AUTH-03, AUTH-04, AUTH-05, AUTH-06
**Success Criteria** (what must be TRUE):
  1. User can create a new account with email/password and land on the home screen
  2. User can sign in with Google OAuth or Apple and land on the home screen
  3. User can force-quit the app, reopen it, and be automatically signed in without re-entering credentials
  4. User can tap "Sign Out" from any screen and be returned to the sign-in screen
**Plans**: TBD

Plans:
- [ ] 02-01: Email/password auth with Firebase Auth and protected route setup
- [ ] 02-02: Google OAuth and Apple Sign In providers

### Phase 3: Team & Roster
**Goal**: Coaches can create teams, manage rosters, and switch between multiple teams -- fast enough to set up a new team and start a game in under 3 minutes
**Depends on**: Phase 2
**Requirements**: TEAM-01, TEAM-02, TEAM-03, TEAM-04, TEAM-05, TEAM-06, TEAM-07, TEAM-08
**Success Criteria** (what must be TRUE):
  1. User can create a team with a name and format (4v4, 7v7, 9v9), see it in the teams list, and edit or delete it
  2. User can add players to a team with name, jersey number, and preferred positions, then edit or remove them
  3. User can switch between multiple teams from the teams list without signing out
  4. User can create a new team, add a roster of 12 players, and reach the pre-game screen in under 3 minutes
**Plans**: TBD

Plans:
- [ ] 03-01: Team CRUD with Firestore persistence and Zustand store
- [ ] 03-02: Player roster management within teams

### Phase 4: Pre-Game Setup
**Goal**: Coaches can take attendance, pick a formation, and assign available players to field positions visually before a game starts
**Depends on**: Phase 3
**Requirements**: PREG-01, PREG-02, PREG-03, PREG-04, PREG-05
**Success Criteria** (what must be TRUE):
  1. User can see full roster with tap checkboxes and mark which players are present for today's game
  2. User can select a formation template matching their game format and see position markers on a visual soccer field
  3. User can assign players to positions via drag-drop or tap-to-assign, and only players marked present appear as options
  4. User can see a complete starting lineup on the field with all positions filled and unassigned players listed as substitutes
**Plans**: TBD

Plans:
- [ ] 04-01: Attendance check-in and formation template selection
- [ ] 04-02: Visual field lineup builder with drag-drop and tap-to-assign

### Phase 5: Live Game Engine
**Goal**: Coaches can run a live game with a timer, make substitutions in under 2 taps, and see every player's real-time play time at a glance
**Depends on**: Phase 4
**Requirements**: GAME-01, GAME-02, GAME-03, GAME-04, GAME-09
**Success Criteria** (what must be TRUE):
  1. User can start, pause, and stop a game timer that displays elapsed time, and transition between game periods (halves/quarters) with a single tap
  2. User can substitute a bench player for a field player in 2 taps or fewer (tap out, tap in)
  3. App displays each player's accumulated play time in real time, accurate to the second, updating while the timer runs
  4. User can see all players (on field and on bench) with their current play time in a single glance without scrolling
**Plans**: TBD

Plans:
- [ ] 05-01: Game timer with period management and state machine
- [ ] 05-02: Substitution engine and real-time play time tracking
- [ ] 05-03: Live game dashboard UI with play time display

### Phase 6: Smart Substitutions
**Goal**: The app proactively helps coaches ensure fair play time by warning about 50% thresholds, suggesting who to sub, handling late arrivals, and enabling emergency swaps
**Depends on**: Phase 5
**Requirements**: GAME-05, GAME-06, GAME-07, GAME-08
**Success Criteria** (what must be TRUE):
  1. App displays a visual warning (color change, icon) when a player is approaching the 50% minimum play time threshold and may not reach it if left on the bench
  2. When the coach initiates a substitution, the app suggests which bench players should go in based on who has the least play time
  3. User can add a late-arriving player mid-game, and the app immediately includes them in substitution suggestions with adjusted play time calculations
  4. User can perform an emergency substitution (injury/bathroom) in under 3 seconds via a dedicated quick-action
**Plans**: TBD

Plans:
- [ ] 06-01: Play time threshold warnings and substitution suggestions
- [ ] 06-02: Late arrival handling and emergency substitution flow

### Phase 7: Game History & Stats
**Goal**: Coaches can look back at past games, review play time breakdowns, track season trends, and share game summaries
**Depends on**: Phase 5 (needs completed game data)
**Requirements**: HIST-01, HIST-02, HIST-03, HIST-04
**Success Criteria** (what must be TRUE):
  1. User can view a list of past games showing date, opponent, and format, and tap into any game to see a detailed play time breakdown per player
  2. User can view a season-level screen showing cumulative play time per player across all games, with visual trends (bar chart or similar)
  3. User can export a game summary as shareable text or email from the game detail screen
**Plans**: TBD

Plans:
- [ ] 07-01: Game history list and individual game detail view
- [ ] 07-02: Season trends and game summary export

### Phase 8: Offline Sync & Polish
**Goal**: The app works fully offline on soccer fields with no signal, syncs when reconnected, launches fast, and is usable in bright sunlight with haptic feedback for critical actions
**Depends on**: Phase 6 (all features must exist to make offline)
**Requirements**: TECH-01, TECH-02, TECH-03, TECH-04, TECH-05, TECH-06
**Success Criteria** (what must be TRUE):
  1. User can create a team, build a lineup, run an entire game with substitutions, and view history -- all with airplane mode enabled
  2. User can turn off airplane mode after a game and see data sync to Firestore without manual intervention
  3. All game-day action buttons (subs, timer, attendance) have touch targets of at least 60pt and provide haptic feedback on tap
  4. App launches to the home screen in under 2 seconds from a cold start
  5. App UI is readable in direct sunlight with high contrast text and backgrounds
**Plans**: TBD

Plans:
- [ ] 08-01: Offline-first data layer with local persistence and sync queue
- [ ] 08-02: Performance optimization (cold start, bundle size)
- [ ] 08-03: Game-day UX polish (haptics, touch targets, sunlight readability)

## Progress

**Execution Order:**
Phases execute in numeric order: 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> 8

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Project Foundation | 0/2 | Not started | - |
| 2. Authentication | 0/2 | Not started | - |
| 3. Team & Roster | 0/2 | Not started | - |
| 4. Pre-Game Setup | 0/2 | Not started | - |
| 5. Live Game Engine | 0/3 | Not started | - |
| 6. Smart Substitutions | 0/2 | Not started | - |
| 7. Game History & Stats | 0/2 | Not started | - |
| 8. Offline Sync & Polish | 0/3 | Not started | - |
