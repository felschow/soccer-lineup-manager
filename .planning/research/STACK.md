# Stack Research

**Domain:** Mobile-first iOS App Development (Youth Sports Coaching)
**Researched:** 2026-02-28
**Confidence:** HIGH

## Recommended Stack

### Core Technologies
| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| **React Native (Expo)** | Expo SDK 52+ | Cross-platform mobile framework | Use Expo because it provides managed workflow, native modules out-of-box, and fastest path to App Store. Your team already knows React/JS from existing codebase. Expo's EAS Build handles code signing and App Store submission automatically. |
| **TypeScript** | 5.3+ | Type-safe JavaScript | Use TypeScript because it catches errors at compile time, provides better IDE support, and makes refactoring safer. Essential for mobile apps where debugging is harder than web. |
| **Expo Router** | v3+ | File-based navigation | Use Expo Router because it provides native navigation with file-based routing (like Next.js). Simpler than React Navigation and includes deep linking support for App Store requirements. |
| **Supabase** | Latest | Backend as a Service | Use Supabase instead of Firebase because: (1) PostgreSQL is better for relational data (teams/players/games), (2) real-time subscriptions work better for live game updates, (3) Row Level Security is easier to manage than Firestore rules, (4) cheaper at scale, (5) actual SQL queries vs NoSQL limitations. |
| **Zustand** | 4.5+ | Client state management | Use Zustand because it's lightweight (3kb), doesn't require context providers, and works perfectly with React Native. Simpler than Redux, more performant than Context API for frequent updates during live games. |
| **TanStack Query** | v5+ | Server state/cache | Use TanStack Query (React Query) because it handles API caching, background refetching, and optimistic updates automatically. Critical for offline-first mobile apps where network is unreliable. |

### Supporting Libraries
| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| **Zod** | 3.22+ | Runtime validation | Use for all API boundaries and form validation. TypeScript only validates at compile time; Zod validates runtime data from Supabase. |
| **React Hook Form** | 7.50+ | Form management | Use for roster/team forms. Minimal re-renders, built-in validation, works great with Zod. |
| **date-fns** | 3.0+ | Date manipulation | Use instead of moment.js (too large) or Day.js. Tree-shakeable, TypeScript-native, perfect for game timers and season stats. |
| **@supabase/supabase-js** | 2.39+ | Supabase client | Official client for auth, database, and real-time. |
| **expo-haptics** | Built-in | Haptic feedback | Use for substitution confirmations and timer actions. Makes app feel native. |
| **expo-notifications** | Built-in | Push notifications | Use for play time warnings ("Player X has only 20% play time left"). Requires EAS but critical for live game alerts. |
| **@shopify/flash-list** | 1.6+ | High-performance lists | Use instead of FlatList for player rosters and game history. 10x better performance on long lists. |
| **react-native-gesture-handler** | 2.14+ (via Expo) | Touch gestures | Use for swipe-to-substitute and drag-to-reorder players. Built into Expo. |
| **expo-linear-gradient** | Built-in | Gradients | Use for field visualization and UI polish. Native performance. |

### Development Tools
| Tool | Purpose | Notes |
|------|---------|-------|
| **EAS CLI** | Build and submit to App Store | Replaces Xcode build process. Handles certificates, provisioning profiles, and TestFlight automatically. Required for Expo-managed workflow. |
| **Expo Go** | Development testing | For rapid iteration during dev. Cannot use for App Store — use EAS Build for production. |
| **ESLint** | Code linting | Use @expo/eslint-config preset. Catches React Native-specific issues. |
| **Prettier** | Code formatting | Consistent formatting across team. Use with eslint-config-prettier to avoid conflicts. |
| **TypeScript ESLint** | TypeScript linting | Enforces type safety rules beyond basic TS compiler. |
| **Supabase CLI** | Local database dev | Run Supabase locally via Docker. Test database migrations before production. |
| **Maestro** | E2E mobile testing | Use instead of Detox. Better iOS support, easier setup, works with EAS. |

## Installation

```bash
# Install Expo CLI and EAS CLI globally
npm install -g expo-cli eas-cli

# Create new Expo app with TypeScript
npx create-expo-app@latest SimpleSquad --template expo-template-blank-typescript

cd SimpleSquad

# Install core dependencies
npx expo install expo-router react-native-safe-area-context react-native-screens expo-linking expo-constants expo-status-bar

# Install state management
npm install zustand @tanstack/react-query

# Install Supabase
npm install @supabase/supabase-js

# Install form handling
npm install react-hook-form zod @hookform/resolvers

# Install utilities
npm install date-fns

# Install UI/UX
npm install @shopify/flash-list
npx expo install expo-haptics expo-notifications expo-linear-gradient react-native-gesture-handler

# Install dev tools
npm install -D eslint prettier eslint-config-prettier @typescript-eslint/eslint-plugin @typescript-eslint/parser

# Initialize EAS (for App Store builds)
eas init

# Configure EAS Build for iOS
eas build:configure
```

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| **React Native (Expo)** | Flutter | Use Flutter if you have zero JavaScript experience and strong Dart developers. Flutter has better performance but steeper learning curve and smaller ecosystem. Not recommended here since existing codebase is JS. |
| **React Native (Expo)** | Native Swift/SwiftUI | Use native Swift if you need absolute maximum performance, deep iOS platform integration, or custom hardware access. Overkill for this app. Development is 3-4x slower and you lose code reuse if you add Android later. |
| **Expo Router** | React Navigation | Use React Navigation if you need extremely custom navigation flows. Expo Router is built on React Navigation but simpler for 95% of use cases. |
| **Supabase** | Firebase | Keep Firebase if migration cost is too high OR if you need Firebase's ML Kit / Analytics. Otherwise migrate — Supabase is better for relational data and real-time features. |
| **Zustand** | Redux Toolkit | Use Redux if you have existing Redux expertise or need time-travel debugging. Otherwise Zustand is simpler and faster. |
| **TanStack Query** | SWR | Use SWR if you want a lighter library. TanStack Query has more features (mutations, infinite queries) needed for game management. |
| **@shopify/flash-list** | FlatList | Use FlatList only if you have very short lists (<20 items). Flash List is drop-in replacement with better performance. |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| **Expo Go for Production** | Cannot submit to App Store. Limited to Expo's predefined native modules. | EAS Build for production builds |
| **Firebase Realtime Database** | Old, superseded by Firestore. Limited querying. | Supabase (PostgreSQL) or Firestore if staying with Firebase |
| **React Context API for global state** | Causes unnecessary re-renders on state changes. Poor performance during live game updates. | Zustand for global state |
| **Moment.js** | Huge bundle size (67kb). No longer maintained. | date-fns (tree-shakeable) |
| **Axios** | Unnecessary dependency. Fetch API works fine in React Native. | Built-in fetch + TanStack Query |
| **Styled Components / Emotion** | Runtime CSS-in-JS is slow on mobile. Adds overhead. | StyleSheet.create (built-in) or NativeWind |
| **MobX** | Observable pattern is harder to debug. Not as popular in RN ecosystem. | Zustand or Redux Toolkit |
| **Class Components** | Deprecated pattern. Hooks are the standard. | Functional components with hooks |
| **Bare React Native workflow** | Requires manual Xcode configuration, certificate management, native module linking. Time sink. | Expo managed workflow with EAS |
| **AsyncStorage** | Being deprecated. Limited functionality. | expo-secure-store for sensitive data, MMKV for performance-critical storage |

## Data Modeling (Supabase PostgreSQL)

```sql
-- Teams: one-to-many with players
teams (id, coach_id, name, season, created_at)

-- Players: belongs to team, tracks cumulative stats
players (id, team_id, name, jersey_number, positions[], created_at)

-- Games: belongs to team, tracks game metadata
games (id, team_id, format, opponent, date, status)

-- Periods: belongs to game, tracks time segments
periods (id, game_id, period_number, duration_seconds, started_at, ended_at)

-- Assignments: joins players to games with position and play time
assignments (id, game_id, player_id, position, total_seconds_played, present)

-- Substitutions: log of all subs for audit trail
substitutions (id, game_id, period_id, player_in, player_out, timestamp)
```

## State Management Strategy

- **Supabase data** → TanStack Query (server state, cached)
- **Game timer state** → Zustand (client-only, needs frequent updates)
- **UI state** (modals, tabs) → Local component state (useState)
- **Form state** → React Hook Form (isolated, doesn't need global store)

## Monetization Recommendation

**Freemium with optional subscription** — free for one team, unlock unlimited teams + season analytics for $19.99/year. Use expo-in-app-purchases with RevenueCat for subscription management.

## Sources

**Confidence Level:**
- Framework choice (Expo): HIGH — industry standard for JS teams building iOS apps
- Backend choice (Supabase): HIGH — better fit for relational data than Firebase
- State management (Zustand + TanStack Query): HIGH — proven pattern for mobile apps
- Supporting libraries: HIGH — all production-tested, actively maintained, Expo-compatible

**Caveats:**
- Versions should be verified against current releases (research based on Jan 2025 knowledge)
- Flutter viable alternative if team had Dart experience (doesn't apply here)

---
*Stack research for: Youth Soccer Coaching Mobile App*
*Researched: 2026-02-28*
