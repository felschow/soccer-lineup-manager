# Phase 1: Project Foundation - Context

**Gathered:** 2026-02-28
**Status:** Ready for planning

<domain>
## Phase Boundary

A working Expo app skeleton with tab navigation, Firebase connected, and a design system (colors, spacing, typography, touch targets) that enforces game-day usability from the start. No feature screens — just the scaffold and design tokens that all subsequent phases build on.

</domain>

<decisions>
## Implementation Decisions

### Visual tone & colors
- Component aesthetic: shadcn/ui style — clean, minimal, neutral base with purposeful accents
- Primary accent: Navy blue (inspired by NCFC crest palette)
- Secondary accent: Red
- Tertiary accent: Gold — used for highlights, badges, or premium touches
- Light mode only — no dark mode
- High contrast for outdoor/sunlight readability
- Researcher should investigate React Native approaches to achieve shadcn-style components

### Navigation & screens
- 4 bottom tabs: Home, Teams, Game, History
- Home tab shows team overview — current team roster summary, next game info, quick actions
- Icons: outlined when inactive, filled when selected (clear active state)
- Tab labels: Claude's Discretion (text vs icon-only)

### Touch target philosophy
- Game-day action buttons: 60pt minimum height
- Non-game screens (team management, history): Claude's Discretion on sizing (balance density vs tap-friendliness)
- Game-day button width: Claude's Discretion (full-width vs content-sized per context)
- Spacing between tappable elements: generous (16px+ gaps) to reduce accidental taps on the sideline
- Haptic feedback: deferred to Phase 8 (Polish) — not in the design system yet

### App identity
- Splash screen: icon/logo mark only on navy background, no text
- Logo mark: shield/crest shape with soccer ball element — inspired by NCFC palette but distinctly SimpleSquad (not a copy)
- Typography: system fonts (SF Pro) — fast, native feel, readable outdoors
- App name "SimpleSquad" appears in header/nav bar but kept small — save real estate for content
- Screen headers show contextual titles ("Teams", "Game") alongside compact branding

### Claude's Discretion
- Tab label visibility (text + icons vs icons only)
- Touch target sizing for non-game screens
- Game-day button width strategy (full-width vs content-sized per context)
- Loading skeleton design
- Error state handling
- Exact spacing and typography scale

</decisions>

<specifics>
## Specific Ideas

- shadcn/ui as the visual reference — clean components, subtle borders, neutral backgrounds with purposeful color accents
- NCFC crest as color palette inspiration: navy blue primary, red secondary, gold tertiary — but the app's own logo/crest must be an original design, not a copy
- "Save real estate for the meat of the app" — header branding should be compact, not dominant

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope

</deferred>

---

*Phase: 01-project-foundation*
*Context gathered: 2026-02-28*
