# SimpleSquad

## What This Is

A mobile-first app for youth soccer coaches to manage rosters, plan lineups, and run games in real time. Unlike rigid rotation planners, SimpleSquad treats the pre-game plan as a starting point and gives coaches the tools to adapt on the fly — quick subs, play time tracking, and smart suggestions — all while ensuring every kid meets their 50% minimum play time. Built for the Apple App Store.

## Core Value

Coaches can manage substitutions and track play time in real time during a game, adapting to the chaos (late arrivals, injuries, fatigue) while ensuring fair play time for every kid.

## Requirements

### Validated

<!-- Inferred from existing codebase -->

- ✓ User authentication (email/password, Google OAuth) — existing
- ✓ Team creation and management — existing
- ✓ Player roster management per team — existing
- ✓ Game creation with lineup positions — existing
- ✓ Visual field rendering with player placement — existing
- ✓ Period-based game structure — existing
- ✓ Game timer functionality — existing
- ✓ Data persistence via Firebase/Firestore — existing
- ✓ PWA with offline support — existing
- ✓ Mobile touch interactions (swipe, haptic, long-press) — existing

### Active

- [ ] Mobile-first redesign optimized for App Store distribution
- [ ] Flexible game formats (9v9, 4v4, and other configurations)
- [ ] Pre-game attendance check-in (mark who showed up)
- [ ] Live substitution management (quick tap to swap players in/out)
- [ ] Real-time play time tracking per player
- [ ] 50% minimum play time enforcement with warnings
- [ ] Smart substitution suggestions based on play time, fatigue, and position
- [ ] Adaptive lineup planning (plan as starting point, not rigid script)
- [ ] Season-level play time stats and trends across games
- [ ] Roster management (jersey numbers, positions they can play)

### Out of Scope

- Practice planning — not core to game day value
- Parent communication features — use existing tools (GroupMe, email)
- Live score tracking / stat keeping (goals, assists) — not the core problem being solved
- Multi-coach collaboration — single coach per team for v1
- Android version — iOS App Store first

## Context

This is a redesign of an existing web-based soccer lineup manager. The current app is a vanilla JS SPA deployed on Firebase Hosting. It works for pre-planned rotations but breaks down during real games because:

- Players show up late, throwing off the plan from the start
- Players get hurt or tired and need unplanned breaks
- Coaches want to stack stronger players at the end for a win
- The rigid period structure doesn't match how games actually flow

The existing codebase has authentication, team/game CRUD, field visualization, and a timer — but the architecture (5000+ line monolithic app.js, global state, direct DOM manipulation) isn't suited for a polished App Store product.

Target users: Youth soccer coaches managing U8 (4v4) through U11 (9v9) teams with league-mandated 50% minimum play time rules.

## Constraints

- **Platform**: iOS App Store distribution required — needs native or cross-platform framework (research will inform choice)
- **Game formats**: Must support variable team sizes (4v4 through 9v9 at minimum)
- **Play time rules**: 50% minimum play time per player is a hard constraint from league rules
- **Monetization**: App must be designed for paid distribution or in-app purchases
- **Existing backend**: Firebase/Firestore is currently used — may keep or migrate based on research

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Mobile framework (React Native vs Flutter vs Native) | Need App Store distribution with good performance | — Pending (research) |
| Keep Firebase or migrate backend | Existing infrastructure vs. better alternatives | — Pending (research) |
| Fresh codebase vs. port existing code | Current architecture may not suit mobile framework | — Pending (research) |
| Monetization model (paid app vs freemium vs subscription) | Need sustainable revenue | — Pending |

---
*Last updated: 2026-02-28 after initialization*
