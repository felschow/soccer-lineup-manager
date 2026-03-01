# Feature Research

**Domain:** Youth Soccer Coaching & Game-Day Management Apps
**Researched:** 2026-02-28
**Confidence:** MEDIUM

## Feature Landscape

### Table Stakes (Users Expect These)

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| **Roster Management** | Every team app has this - add/edit players, jersey numbers, positions | LOW | Already implemented. Need to ensure data portability (season-to-season) |
| **Digital Lineup Card** | Visual representation of who's playing where, replaces paper lineup cards | MEDIUM | Already implemented (field rendering). Critical for coaches to visualize formation |
| **Play Time Tracking** | Leagues mandate equal/minimum time - coaches need to track automatically | MEDIUM | Partially implemented (timer exists). Need real-time per-player calculations |
| **Substitution Management** | Quick in/out swaps during game without losing track of who played when | MEDIUM | Core value prop - needs to be FAST (< 2 taps) during live game |
| **Attendance Tracking** | Know who showed up before starting lineup (late arrivals kill pre-planning) | LOW | Missing - critical for adapting pre-game plan to reality |
| **Multiple Game Formats** | U8 (4v4), U10 (7v7), U11 (9v9), U12+ (11v11) with different formations | MEDIUM | Partially implemented. Need configurable field layouts per age group |
| **Game History** | Review past games, lineups, stats for season patterns | LOW | Already implemented (history functionality) |
| **Mobile-First UI** | Coaches use phones on sideline - must work with gloves, sun glare, one hand | HIGH | Existing codebase is responsive but not truly mobile-optimized for App Store |
| **Offline Support** | Fields often have poor cell reception - app must work offline | MEDIUM | PWA architecture exists. Need robust offline-first sync |
| **User Authentication** | Secure team data, prevent unauthorized access to rosters | LOW | Already implemented (email + Google OAuth) |

### Differentiators (Competitive Advantage)

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| **Adaptive Planning** | Pre-game plan as starting point, not rigid script - handle chaos of real games | HIGH | THIS IS THE CORE INSIGHT. TeamSnap/GameChanger assume plans hold. SimpleSquad embraces reality. |
| **Smart Sub Suggestions** | AI/logic suggests who to sub based on play time deficit, fatigue, position balance | HIGH | Competitor apps lack this. Reduces mental load during high-pressure game moments. |
| **Late Arrival Handling** | Add player mid-game, auto-adjust rotations to still hit play time minimums | MEDIUM | Most apps force you to re-plan manually. This is game-day chaos differentiator. |
| **Real-Time Play Time Alerts** | Haptic/visual warnings when player approaching minimum threshold (e.g., "Sarah needs 8 more minutes") | MEDIUM | Prevents league violations. Competitors show stats but don't alert proactively. |
| **Formation Templates by Age** | Pre-built 4v4, 7v7, 9v9 formations matching common youth soccer standards | LOW | Saves setup time. Most apps are generic sports apps, not soccer-specific. |
| **Position Rotation Equity** | Track not just TIME but also POSITION quality (everyone gets time at forward, not just defense) | HIGH | Parents complain about kids "stuck in goal" - this is equity beyond minutes |
| **One-Tap Emergency Subs** | Injury/bathroom break mid-game - pull player out, suggest replacement in < 3 seconds | MEDIUM | Speed is critical. Competitors have clunky multi-step flows. |
| **Season-Long Play Time Trends** | Visualize cumulative play time distribution across all games to ensure long-term fairness | MEDIUM | Parents notice patterns over season. Coaches need data to defend decisions. |
| **Minimal Setup Friction** | Create team, add players, start first game in under 3 minutes | MEDIUM | Onboarding is critical for App Store conversion. TeamSnap is bloated with features. |
| **Coach-Only Focus** | No parent communication, no practice planning - pure game-day tool | LOW | Scope discipline = better execution. Competitors try to do everything. |

### Anti-Features (Commonly Requested, Often Problematic)

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|-----------------|-------------|
| **Stat Tracking (Goals/Assists)** | Parents want to track kid accomplishments | Turns recreational youth soccer into competitive stat-chasing. Distracts from play time equity mission. | Refer users to GameChanger if they want stats. Stay focused on fair play time. |
| **Parent Portal/Communication** | Coaches want to notify parents about games, snack schedule, etc. | Massive scope creep. GroupMe, email, TeamSnap already do this. Notification management is a regulatory nightmare (COPPA for kids). | Integrate with existing communication tools (export roster with emails). Don't build messaging. |
| **Practice Planning** | Coaches want drill libraries, practice session builders | Different use case (practice vs. game day). Dilutes core value. Adds complexity coaches won't use on game day. | Focus on game day. Point coaches to dedicated practice planning tools. |
| **Multi-Coach Collaboration** | Assistant coaches want to edit lineup together | Real-time collaboration is hard (conflicts, permissions, offline sync). 95% of youth teams = single coach makes final calls. | Single owner per team (v1). Export/share lineup as read-only for assistants. |
| **Automated Rotations** | "Just auto-rotate players every 5 minutes" | Real games don't work this way (momentum shifts, injuries, late arrivals break patterns). Removes coach agency. | Suggest rotations, but coach always confirms. Human in the loop. |
| **Gamification for Players** | Kids earn badges for attendance, effort, etc. | Parents will misinterpret as performance tracking. Creates comparison/competition pressure. Liability risk if badges tied to playing time. | Keep it coach-facing only. Game day is stressful enough without managing player engagement features. |
| **Video Recording Integration** | Record game, annotate with lineup data | Massive storage costs, privacy concerns (recording other people's kids), technical complexity (video sync). | Users can use iPhone camera separately. Don't build video features. |
| **Referee/Score Tracking** | Track referee decisions, game score, cards | Turns app adversarial (coaches arguing with refs using app data). Score tracking adds emotional weight (parents checking app during game). | Stay neutral. Focus on internal team management, not game outcomes. |
| **Custom Fields/Metadata** | Let coaches add custom player attributes (speed rating, skill level, etc.) | Leads to over-engineering. Coaches will rate kids, parents will demand to see ratings, creates conflict. Scope creep. | Stick to objective data: positions they can play, jersey number, attendance. |

## Feature Dependencies

```
Authentication
  └─> User Profile
        └─> Team Management
              ├─> Roster Management
              │     ├─> Player Positions (can play)
              │     └─> Jersey Numbers
              └─> Game Creation
                    ├─> Attendance Check-In
                    │     └─> Available Players (who showed up)
                    │           └─> Lineup Builder
                    │                 ├─> Formation Templates (4v4, 7v7, 9v9)
                    │                 └─> Field Visualization
                    │                       └─> Live Game Mode
                    │                             ├─> Game Timer
                    │                             ├─> Play Time Tracking (per player)
                    │                             │     ├─> Real-Time Alerts (minimum time warnings)
                    │                             │     └─> Smart Sub Suggestions
                    │                             ├─> Substitution Management
                    │                             │     ├─> Quick Swaps (< 2 taps)
                    │                             │     └─> Late Arrival Handling
                    │                             └─> Position Rotation Tracking
                    └─> Game History
                          └─> Season Stats
                                └─> Play Time Trends (equity visualization)

Offline Support
  └─> All Features (must work without network)
```

## MVP Definition

### Launch With (v1.0 - App Store Submission)

**Must Have (Core Value):**
- Team and roster management (name, jersey, positions)
- Pre-game attendance check-in
- Formation selection for 9v9, 7v7, 4v4
- Visual field/lineup builder
- Live game timer with period tracking
- Real-time play time tracking per player
- Quick substitution (drag-drop or 2-tap swap)
- Play time minimum warnings (50% threshold alerts)
- Game history (view past lineups and stats)
- Offline-first architecture
- User authentication (email + Google)
- iOS-optimized mobile UI (large touch targets, haptics, clear typography)

**Nice to Have (Polish):**
- Smart substitution suggestions (basic: who needs more time)
- Export game summary as text/email
- Dark mode support
- Haptic feedback for key interactions

### Add After Validation (v1.1 - v1.5)

- Late arrival mid-game handling (add player to active game, recalculate rotations)
- Position rotation equity tracking (not just time, but quality positions)
- Season-long play time trends (cumulative fairness visualization)
- Formation templates library (common 4-3-2, 3-2-3, etc.)
- Advanced smart suggestions (fatigue tracking, position-aware subs)
- Undo/redo for substitutions (accidental swaps)
- Game notes (injury, behavioral issues, weather)
- Multiple seasons per team
- Roster import from CSV
- Parent-friendly game summary export (who played where, how long)

### Future Consideration (v2.0+)

- Multi-coach read-only sharing (assistants can view, not edit)
- Apple Watch companion app (quick substitutions from wrist)
- iPad optimized layout (bigger screen for field view)
- Custom formations (beyond templates)
- Integration with league scheduling platforms
- Android version (only after iOS proves product-market fit)

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority | Notes |
|---------|------------|---------------------|----------|-------|
| Attendance Check-In | HIGH | LOW | P0 | Blocks lineup creation. Critical for adapting pre-game plan. |
| Real-Time Play Time Tracking | CRITICAL | MEDIUM | P0 | Core value prop. Must be accurate to second, visible at glance. |
| Quick Substitution (< 2 taps) | CRITICAL | MEDIUM | P0 | Speed determines if coaches use app during game vs. paper. |
| Play Time Alerts (50% minimum) | HIGH | LOW | P0 | Prevents league violations. Simple threshold calculation. |
| Formation Templates (9v9, 7v7, 4v4) | HIGH | LOW | P0 | Reduces setup friction. Can hardcode common formations. |
| Visual Field Builder | HIGH | MEDIUM | P0 | Already exists. Needs mobile optimization (larger touch targets). |
| Game Timer | HIGH | LOW | P0 | Already exists. Ensure period transitions work smoothly. |
| Smart Sub Suggestions (Basic) | MEDIUM | MEDIUM | P1 | Differentiator but can ship without. Algorithm: sort by play time deficit. |
| Late Arrival Handling | MEDIUM | MEDIUM | P1 | Common scenario. Complex edge cases (recalculating rotations mid-game). |
| Position Rotation Equity | MEDIUM | HIGH | P2 | Great for fairness but complex to track. |
| Season Play Time Trends | MEDIUM | MEDIUM | P2 | Nice to have for coach accountability but not game-day critical. |
| Export Game Summary | LOW | LOW | P2 | Nice for record keeping. Simple text/CSV export. |
| Undo/Redo Substitutions | LOW | MEDIUM | P3 | Edge case (accidental swaps). Can workaround by manual re-swap. |
| Dark Mode | LOW | LOW | P3 | Polish. OS-level preference detection is trivial. |

**Priority Key:**
- **P0:** Must ship for v1.0 (blocks core value)
- **P1:** Add in v1.1-1.2 (meaningful improvement, moderate effort)
- **P2:** Add in v1.3-1.5 (nice to have, driven by user feedback)
- **P3:** Add in v2.0+ (polish or unproven demand)

## Competitor Feature Analysis

| Feature | TeamSnap | GameChanger | SoccerSubs | SubTime | SimpleSquad Approach |
|---------|----------|-------------|------------|---------|----------------------|
| **Roster Management** | Full CRM (parents, contacts) | Player profiles with photos | Basic player list | Basic player list | Minimal (name, jersey, positions) - coach-focused |
| **Lineup Builder** | Visual field with drag-drop | List-based with field view | Visual field (soccer-specific) | Generic grid | Visual soccer field with mobile-optimized touch |
| **Play Time Tracking** | Manual only | Auto-tracked during game | Auto-tracked with equal time | Auto-tracked with alerts | Real-time auto-track + proactive alerts |
| **Substitution Mgmt** | No live game mode | Live scorekeeper includes subs | Quick sub interface | Rotation planner | < 2-tap swaps, emergency sub mode |
| **Smart Suggestions** | None | None | Auto-rotation (rigid) | Equal time algorithm (rigid) | Context-aware suggestions (play time, position, fatigue) |
| **Late Arrivals** | No live adjustment | Manual workaround | Manual re-plan | Breaks rotation plan | Add mid-game, auto-adjust rotations |
| **Offline Support** | Limited | Limited (scorekeeper only) | Requires network | Requires network | Full offline-first |
| **Communication** | Team chat, email, SMS | Team messaging | None | None | Explicitly out of scope |
| **Stats Tracking** | Goals, assists, custom | Full scorekeeping | None | None | Explicitly out of scope |
| **Target User** | Team manager (broad) | Scorekeeper/stats enthusiast | Soccer coach (game-day) | Coach (any sport) | Youth soccer coach (game-day only) |

### SimpleSquad Positioning

> "The only game-day app that adapts to reality. Pre-plan your lineup, then handle late arrivals, injuries, and substitutions in real-time while ensuring every player hits their 50% minimum. Built for youth soccer coaches who need speed and fairness on the sideline, not a CRM."

## Sources

- TeamSnap: https://www.teamsnap.com
- GameChanger: https://gc.com
- SoccerSubs: Apple App Store
- SubTime: https://subtimesports.com
- Youth soccer coaching forums and Reddit communities (r/bootroom)

---
*Feature research for: Youth Soccer Coaching Mobile App*
*Researched: 2026-02-28*
