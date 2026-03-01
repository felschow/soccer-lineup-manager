# Research Summary

**Project:** SimpleSquad - Youth Soccer Game-Day Management App
**Date:** 2026-02-28
**Research Sources:** STACK.md, FEATURES.md, ARCHITECTURE.md, PITFALLS.md

## Key Findings

### 1. Technology Decision: React Native (Expo) vs Native Swift/SwiftUI

**STACK.md recommends:** React Native with Expo SDK 52+, Supabase, Zustand, TanStack Query
**ARCHITECTURE.md recommends:** Native SwiftUI with SwiftData, Firebase/Firestore, @Observable

**Resolution — Recommend React Native (Expo) for v1.0:**
- User's existing codebase is JavaScript — team knows JS/React, not Swift
- Expo provides fastest path to App Store (EAS Build handles code signing)
- User wants to "build quickly" — React Native + Expo has lower learning curve
- Future Android support becomes trivial with React Native
- Performance for this app (roster lists, timers, field rendering) is well within RN capabilities
- If native performance becomes an issue post-MVP, can use native modules for specific features

**However, apply ARCHITECTURE.md patterns conceptually:**
- MVVM-like separation (ViewModels = Zustand stores + custom hooks)
- Feature-based file organization (not layer-based)
- Offline-first with sync queue pattern
- Repository pattern for data abstraction
- Domain logic separated from UI (pure functions for play time calculations)

### 2. Backend Decision: Supabase over Firebase

**Recommendation:** Migrate from Firebase to Supabase
- Relational data model (teams → players → games → substitutions) fits PostgreSQL better
- Row Level Security simpler than Firestore rules
- Real-time subscriptions for live game updates
- SQL queries for season analytics (aggregate play time across games)
- Cheaper at scale
- **Note:** Requires data migration plan from existing Firebase/Firestore

### 3. Core Value Proposition

> "The only game-day app that adapts to reality."

Pre-plan your lineup, then handle late arrivals, injuries, and substitutions in real-time while ensuring every player hits their 50% minimum. Built for youth soccer coaches who need speed and fairness on the sideline.

**Key differentiators vs competitors (TeamSnap, GameChanger, SoccerSubs, SubTime):**
- Adaptive planning (plans as starting points, not rigid scripts)
- Smart substitution suggestions (who needs more time)
- Late arrival handling (add player mid-game, auto-adjust)
- Real-time play time alerts (proactive 50% warnings)
- Coach-only focus (no parent portal bloat)
- Offline-first (works on fields with no signal)

### 4. MVP Feature Set (P0 — Must Ship)

| Feature | Complexity | Notes |
|---------|------------|-------|
| Team & roster management | LOW | Name, jersey, positions |
| Pre-game attendance check-in | LOW | Who showed up today |
| Formation selection (9v9, 7v7, 4v4) | LOW | Hardcode common formations |
| Visual field/lineup builder | MEDIUM | Already exists, needs mobile optimization |
| Game timer with periods | LOW | Already exists, ensure accuracy |
| Real-time play time per player | MEDIUM | Core value — accurate to the second |
| Quick substitution (< 2 taps) | MEDIUM | Speed determines adoption |
| 50% play time warnings | LOW | Threshold calculation + alert |
| Game history | LOW | View past lineups and stats |
| Offline-first architecture | MEDIUM | Critical for soccer fields |
| Authentication (email + Google + Apple) | LOW | Sign in with Apple required for App Store |
| iOS-optimized mobile UI | HIGH | 60pt+ touch targets, haptics |

### 5. Critical Pitfalls to Avoid

1. **Complex UI during games** — One-tap actions, 60pt+ touch targets, no text input during live play
2. **Over-engineered rotation algorithms** — Manual control + simple warnings first, AI suggestions later
3. **Network dependency** — Offline-first from day one, not retrofitted
4. **Battery drain** — Proper timer APIs, no polling, screen sleep allowed
5. **Feature bloat** — Coach-only, game-day only, no parent portal, no stats tracking
6. **App Store rejection** — Privacy policy, Sign in with Apple, proper permissions
7. **State management chaos** — Single source of truth, state machine for game phases
8. **Poor onboarding** — < 5 minutes to first game, quick-start mode

### 6. Architecture Summary

**Pattern:** MVVM-like with Clean Architecture (adapted for React Native)
```
Views (React Native components)
   ↓
Hooks/Stores (Zustand + custom hooks = "ViewModels")
   ↓
Repositories (data coordination, sync)
   ↓
Domain (pure business logic — play time calc, sub validation)
   ↓
Data Sources (Supabase client + local storage)
```

**Key architectural decisions:**
- **State:** Zustand for game/app state, TanStack Query for server state, local useState for UI
- **Offline:** Local-first writes, background sync queue to Supabase
- **Navigation:** Expo Router (file-based, native navigation)
- **Performance:** @shopify/flash-list for lists, debounced writes during games
- **Testing:** Domain logic as pure functions (easy to test), Maestro for E2E

### 7. Recommended Stack Summary

| Layer | Technology |
|-------|-----------|
| **Framework** | React Native (Expo SDK 52+) |
| **Language** | TypeScript 5.3+ |
| **Navigation** | Expo Router v3+ |
| **Backend** | Supabase (PostgreSQL) |
| **Client State** | Zustand 4.5+ |
| **Server State** | TanStack Query v5+ |
| **Forms** | React Hook Form + Zod |
| **Lists** | @shopify/flash-list |
| **Haptics** | expo-haptics |
| **Notifications** | expo-notifications |
| **Build/Deploy** | EAS CLI (builds, TestFlight, App Store) |
| **Testing** | Maestro (E2E), Vitest (unit) |

### 8. Anti-Features (Explicitly Out of Scope)

- Stat tracking (goals/assists) — refer users to GameChanger
- Parent communication portal — use GroupMe/email
- Practice planning — different use case
- Multi-coach real-time editing — single owner per team (v1)
- Automated rotations — suggest only, coach confirms
- Gamification — not appropriate for youth sports
- Video recording — privacy concerns, storage costs
- Referee/score tracking — stay neutral, focus on internal management

## Research Confidence

| Area | Confidence | Notes |
|------|-----------|-------|
| Stack choice (Expo/RN) | HIGH | Industry standard for JS teams targeting iOS |
| Backend choice (Supabase) | HIGH | Better fit than Firebase for relational data |
| Feature priorities | HIGH | Based on competitor analysis + domain research |
| Architecture patterns | HIGH | Proven patterns adapted for React Native |
| Pitfalls | HIGH | Based on real-world mobile app development patterns |
| Monetization | MEDIUM | Freemium viable but pricing needs user validation |

## Open Questions for Requirements Phase

1. **Data migration:** How to handle existing Firebase data? Clean break or migration tool?
2. **Minimum iOS version:** iOS 17+ (acceptable for 2026 launch)?
3. **Monetization details:** Free tier limits (1 team? 2 teams?), subscription pricing
4. **Apple Developer account:** Already enrolled? ($99/year required)
5. **Design system:** Custom design or use a component library (e.g., Tamagui)?

---
*Research synthesis for: SimpleSquad - Youth Soccer Game-Day Management App*
*Synthesized: 2026-02-28*
