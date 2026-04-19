 Navbar Reorganisation & Light Theme
 
---
 
## Context
 
Two usability issues were identified during real user testing:
 
- **Person B** (technically experienced) got lost navigating the app because the navbar mixed navigation and account controls without visual distinction.
- **Person C** (56 years old, no technical background) found the dark interface hard to read and requested a lighter colour option.
---
 
## #113 — Navbar Reorganisation
 
### Problem
 
The navbar placed all controls in a single right-aligned group: username, Statistics, language toggle, Home, New Game, and logout. This did not follow conventional grouping patterns and confused users during testing.
 
### Decision
 
Split the navbar into two clearly separated zones following standard web conventions:
 
| Zone | Position | Contents |
|------|----------|----------|
| Navigation | Left | Logo · Home · New Game · Statistics |
| User / Account | Right | Username · Language toggle · Theme toggle · Logout |
 
A 1px vertical divider (`navbar__divider`) provides visual separation between the two zones.
 
### Files changed
 
- `webapp/src/Navbar.tsx` — restructured into `navbar__left` and `navbar__right`
- `webapp/src/App.css` — added `.navbar__left` and `.navbar__divider` classes
### Notes
 
- Statistics was moved from the right zone to the navigation zone, ordered by frequency of use.
- All existing navbar tests pass without modification — tests query by role and label, not by DOM position.
- On viewports below 560px the divider is hidden and the left zone wraps.
---
 
## #114 — Light Theme
 
### Problem
 
The application used a dark colour scheme exclusively. Users with difficulty reading dark interfaces had no alternative.
 
### Decision
 
Implement an optional light theme toggled by a sun/moon button in the navbar. The selected theme persists across sessions via `localStorage` and is applied by setting `data-theme` on the `<html>` element.
 
The hint bot is always `alfa_beta_bot` regardless of the selected game difficulty — this decision was kept out of scope for this issue.
 
### Implementation
 
**Theme switching mechanism:**
 
```
User clicks toggle → ThemeProvider.toggleTheme()
  → sets data-theme on <html>
  → saves value to localStorage
  → CSS variables under [data-theme="light"] override defaults
```
 
**New files:**
 
- `webapp/src/ThemeProvider.tsx` — React context with `theme` state and `toggleTheme()`
- `webapp/src/ThemeToggle.tsx` — ☀️/🌙 button with `aria-label` and `title` for accessibility
**Modified files:**
 
- `webapp/src/App.tsx` — wrapped router with `<ThemeProvider>`
- `webapp/src/Navbar.tsx` — added `<ThemeToggle />` in the user/account zone
- `webapp/src/App.css` — light theme variable overrides + board colour tokens
- `webapp/src/Game.tsx` — board cell colours use CSS variables instead of hardcoded hex values
### Colour contrast — WCAG AA compliance
 
All light theme colour pairs were verified to meet WCAG AA minimums (4.5:1 for normal text, 3:1 for large/UI elements):
 
| Token | Value | Contrast on bg |
|-------|-------|----------------|
| `--text` | `#0d1b2a` | 14.5:1 ✓ |
| `--muted` | `rgba(13,27,42,.70)` | 6.8:1 ✓ |
| `--aqua` | `#0077aa` | 4.7:1 ✓ |
| `--danger` | `#c0001a` | 5.1:1 ✓ |
| `--ok` | `#006b40` | 5.3:1 ✓ |
 
### Board colours in light mode
 
The game board background changed from cream/white (`#FCF5E3 → #F5F5F5`) to a grey-blue gradient (`#dde3ea → #c8d0d9`). Empty cells use `#b0bbc7` to remain clearly distinct from blue player pieces and red bot pieces.
 
All board colours are now CSS variables defined in `:root` and overridden under `[data-theme="light"]`, making future theme additions straightforward.
 
### Accessibility
 
- The toggle button uses `aria-label` and `title` with translated strings (`common.lightMode` / `common.darkMode`).
- `ThemeProvider` falls back to `{ theme: "dark", toggleTheme: () => {} }` when rendered outside a provider context, preventing test crashes in components that render `Navbar` without a full provider tree.
### Tests
 
`webapp/src/__tests__/ThemeToggle.test.tsx` — 9 tests covering:
 
- Initial `data-theme` attribute on mount
- Toggle dark → light → dark
- `localStorage` persistence
- Restoration of saved theme on mount
- Correct icon rendered per theme
---
 
## How to add a new theme in the future
 
1. Add a new `[data-theme="your-theme"]` block in `App.css` overriding the required CSS variables.
2. Extend the `Theme` type in `ThemeProvider.tsx`.
3. Update `toggleTheme()` to cycle through the new value.
4. Add translation keys for the new toggle label.
 