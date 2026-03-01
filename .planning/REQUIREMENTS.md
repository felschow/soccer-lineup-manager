# Requirements: SimpleSquad

**Defined:** 2026-02-28
**Core Value:** A game-day app that adapts to reality -- pre-plan your lineup, then handle late arrivals, injuries, and substitutions in real-time while ensuring every player hits their 50% minimum play time.

## Stack Decision

**Framework:** React Native (Expo SDK 52+) with TypeScript
**Backend:** Firebase Auth + Firestore (existing investment, keep it)
**Client State:** Zustand + TanStack Query
**Navigation:** Expo Router v3+
**Build/Deploy:** EAS CLI (TestFlight, App Store)

> Note: Research originally recommended Supabase, but user has existing Firebase investment. Firestore with offline persistence enabled satisfies offline-first requirements. Architecture patterns (MVVM-like, repository layer, offline-first sync) remain the same.

## v1 Requirements

Requirements for initial App Store release. Each maps to roadmap phases.

### Authentication

- [ ] **AUTH-01**: User can create account with email and password
- [ ] **AUTH-02**: User can sign in with existing email/password credentials
- [ ] **AUTH-03**: User can sign in with Google OAuth
- [ ] **AUTH-04**: User can sign in with Apple (App Store requirement)
- [ ] **AUTH-05**: User session persists across app restarts without re-authentication
- [ ] **AUTH-06**: User can sign out from any screen

### Team & Roster

- [ ] **TEAM-01**: User can create a new team with name and game format (9v9, 7v7, 4v4)
- [ ] **TEAM-02**: User can edit team name and game format
- [ ] **TEAM-03**: User can delete a team
- [ ] **TEAM-04**: User can add players to a team (name, jersey number, positions they can play)
- [ ] **TEAM-05**: User can edit player details (name, jersey number, positions)
- [ ] **TEAM-06**: User can remove players from a team
- [ ] **TEAM-07**: User can manage multiple teams from a single account
- [ ] **TEAM-08**: User can set up a new team and start first game in under 3 minutes

### Pre-Game Setup

- [ ] **PREG-01**: User can mark player attendance with tap checkboxes before a game
- [ ] **PREG-02**: User can select from pre-built formation templates (4v4, 7v7, 9v9)
- [ ] **PREG-03**: User can assign available players to positions on a visual soccer field
- [ ] **PREG-04**: User can drag-drop or tap-to-assign players to field positions
- [ ] **PREG-05**: Only players marked as present appear as assignable in lineup builder

### Live Game

- [ ] **GAME-01**: User can start, pause, and stop a game timer
- [ ] **GAME-02**: User can track game periods (halves or quarters) with automatic transitions
- [ ] **GAME-03**: User can substitute players in < 2 taps (tap player out, tap player in)
- [ ] **GAME-04**: App tracks real-time play time per player accurate to the second
- [ ] **GAME-05**: App displays visual warning when a player is approaching 50% minimum play time threshold
- [ ] **GAME-06**: App suggests which players to substitute based on play time deficit
- [ ] **GAME-07**: User can add a late-arriving player mid-game and app adjusts rotation suggestions
- [ ] **GAME-08**: User can perform emergency substitution (injury/bathroom) in < 3 seconds
- [ ] **GAME-09**: User can see all players' current play time at a glance during live game

### Game History & Stats

- [ ] **HIST-01**: User can view list of past games with date, opponent, and format
- [ ] **HIST-02**: User can view detailed play time breakdown for any past game
- [ ] **HIST-03**: User can view season-long cumulative play time trends per player
- [ ] **HIST-04**: User can export a game summary as shareable text/email

### Technical

- [ ] **TECH-01**: All core features (roster, lineup, game timer, subs) work without internet connection
- [ ] **TECH-02**: App syncs data to Firestore when connection becomes available
- [ ] **TECH-03**: Touch targets for game-day actions are minimum 60pt
- [ ] **TECH-04**: App provides haptic feedback for substitutions, timer actions, and warnings
- [ ] **TECH-05**: App launches in under 2 seconds from cold start
- [ ] **TECH-06**: App is readable in direct sunlight with high contrast UI

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Enhanced Game Management

- **GAME-10**: User can undo/redo substitutions (accidental swaps)
- **GAME-11**: User can add game notes (injury, weather, behavioral issues)
- **GAME-12**: User can handle overtime/extra time periods

### Position Equity

- **EQTY-01**: App tracks position quality per player (not just time, but position variety)
- **EQTY-02**: User can view which positions each player has played across season

### Data Management

- **DATA-01**: User can import roster from CSV
- **DATA-02**: User can manage multiple seasons per team
- **DATA-03**: User can export parent-friendly game summary (who played where, how long)

### Platform

- **PLAT-01**: Multi-coach read-only sharing (assistants can view lineup)
- **PLAT-02**: iPad optimized layout (larger screen for field view)
- **PLAT-03**: Dark mode support
- **PLAT-04**: Apple Watch companion (quick subs from wrist)

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| Stat tracking (goals/assists) | Turns recreational youth soccer competitive. Refer users to GameChanger. |
| Parent communication portal | Massive scope creep. Use GroupMe/email for team communication. |
| Practice planning | Different use case entirely. Game-day only tool. |
| Multi-coach real-time editing | Single owner per team for v1. Too complex for sync. |
| Fully automated rotations | Suggest only -- coach always confirms. Human in the loop. |
| Gamification/badges for players | Not appropriate for youth sports context. Creates comparison pressure. |
| Video recording integration | Privacy concerns (recording other people's kids), storage costs. |
| Referee/score tracking | Stay neutral. Focus on internal team management, not game outcomes. |
| Custom player metadata (skill ratings) | Leads to over-engineering. Parents will demand to see ratings. |
| Android version | iOS-first. Android only after product-market fit proven on iOS. |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| AUTH-01 | Phase 2 | Pending |
| AUTH-02 | Phase 2 | Pending |
| AUTH-03 | Phase 2 | Pending |
| AUTH-04 | Phase 2 | Pending |
| AUTH-05 | Phase 2 | Pending |
| AUTH-06 | Phase 2 | Pending |
| TEAM-01 | Phase 3 | Pending |
| TEAM-02 | Phase 3 | Pending |
| TEAM-03 | Phase 3 | Pending |
| TEAM-04 | Phase 3 | Pending |
| TEAM-05 | Phase 3 | Pending |
| TEAM-06 | Phase 3 | Pending |
| TEAM-07 | Phase 3 | Pending |
| TEAM-08 | Phase 3 | Pending |
| PREG-01 | Phase 4 | Pending |
| PREG-02 | Phase 4 | Pending |
| PREG-03 | Phase 4 | Pending |
| PREG-04 | Phase 4 | Pending |
| PREG-05 | Phase 4 | Pending |
| GAME-01 | Phase 5 | Pending |
| GAME-02 | Phase 5 | Pending |
| GAME-03 | Phase 5 | Pending |
| GAME-04 | Phase 5 | Pending |
| GAME-05 | Phase 6 | Pending |
| GAME-06 | Phase 6 | Pending |
| GAME-07 | Phase 6 | Pending |
| GAME-08 | Phase 6 | Pending |
| GAME-09 | Phase 5 | Pending |
| HIST-01 | Phase 7 | Pending |
| HIST-02 | Phase 7 | Pending |
| HIST-03 | Phase 7 | Pending |
| HIST-04 | Phase 7 | Pending |
| TECH-01 | Phase 8 | Pending |
| TECH-02 | Phase 8 | Pending |
| TECH-03 | Phase 8 | Pending |
| TECH-04 | Phase 8 | Pending |
| TECH-05 | Phase 8 | Pending |
| TECH-06 | Phase 8 | Pending |

**Coverage:**
- v1 requirements: 38 total
- Mapped to phases: 38
- Unmapped: 0

---
*Requirements defined: 2026-02-28*
*Last updated: 2026-02-28 after roadmap creation*
