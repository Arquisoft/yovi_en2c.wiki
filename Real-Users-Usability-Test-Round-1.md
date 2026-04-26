 
**Date:** 16 April 2026

**Application:** GameY — Yovi EN2C

**Method:** Moderated informal interview + task-based observation

**Anonymisation:** All participants are referred to by a letter identifier. No personal data is stored.
 
---
 
## Person A
 
### Profile
 
| Field | Detail |
|---|---|
| Age | 20 |
| Technical background | High — Computer Science student |
| Device used | Laptop |
| Interview date | 16 April 2026 |
 
### Issues found
 
**Game configuration screen is misleading**
 
Person A navigated to the game setup screen and felt confused about its purpose. The screen appeared to only be for selecting a bot, while in reality it is the place where the full game session is configured (board size, difficulty, timer, etc.). The label and visual structure of the screen did not communicate its broader scope.
 
The current screen name ("Select Difficulty") and its layout create a mismatch between what the user expects and what the screen actually does. Users with a technical background quickly notice this inconsistency, which would be amplified for less experienced users.
 
**Proposed solutions:**
- Rename the screen to "Game Configuration" or similar, both in the UI text and in the component name.
- Restructure the screen so that game mode selection (PvB / PvP) appears first, making it immediately clear that the screen configures the full session.
- Update all related i18n keys to reflect the new framing.
- Related issue: *Refactor: Replace SelectDifficulty screen with a unified Game Configuration screen*.
---
 
## Person B
 
### Profile
 
| Field | Detail |
|---|---|
| Age | 20 |
| Technical background | High — Computer Science student |
| Device used | Laptop |
| Interview date | 16 April 2026 |
 
### Issues found
 
**Navigation bar is confusing and lacks logical grouping**
 
Person B got lost while navigating the application. They expected the navigation bar to follow a clear grouping logic: user-related actions (profile, login/logout) and language settings grouped together on one side, and game-related actions (new game, etc.) clearly separated on the other. The current navbar mixes these concerns without visual or spatial distinction, making it hard to build a mental model of the interface.
 
The navbar does not follow conventional UX grouping patterns. Even technically experienced users rely on spatial conventions to navigate quickly. The current layout increases cognitive load unnecessarily.
 
**Proposed solutions:**
- Reorganise the navbar into two distinct areas: a **user/account zone** (username display, language toggle, logout) and a **navigation zone** (Home, New Game, Statistics).
- Consider using a visual divider or spacing between the two groups.
- Ensure consistent ordering so that the most frequently used action (New Game) is easy to reach.
---
 
**Missing back button on several pages**
 
Person B also noted the absence of a back button on several pages of the application, specifically the Statistics view and the game configuration screen. Having no way to go back without using the browser's native controls felt disorienting and broke the navigation flow.
 
The lack of explicit back navigation forces users to rely on the browser back button or the navbar, which is not always intuitive, particularly on screens that do not feel like a natural dead end.
 
**Proposed solutions:**
- Add a clearly visible back button on all pages that do not already have one, including the Statistics view and the game configuration screen.
- The button should navigate to the logically previous screen (e.g. back to Home from Statistics, back to Home from game configuration).
- Follow the same pattern already used in `Instructions.tsx`, which includes a back button at the bottom of the page.
---
 
## Person C
 
### Profile
 
| Field | Detail |
|---|---|
| Age | 56 |
| Technical background | None (Nurse) - no prior experience with web applications |
| Device used | Laptop |
| Interview date | 16 April 2026 |
 
### Issues found
 
**Dark colour scheme is hard to read**
 
Person C found the dark colour palette difficult to use. Text and interactive elements were hard to distinguish, causing visual fatigue and reducing readability throughout the session.
 
The interface has not been validated against accessibility standards for colour contrast. The dark theme, while visually appealing for the target audience, presents real barriers for older or less experienced users.
 
**Proposed solutions:**
- Introduce a **light mode** option, or at minimum ensure colour contrast ratios meet WCAG AA standards across all text and interactive elements.
- Pay special attention to muted text (`--muted`) and disabled states, which are most likely to fail contrast requirements.
---
 
**Entry point is unclear on first visit**
 
On opening the application for the first time, Person C was unsure where to start. The login page did not make it immediately obvious what the application was or what action to take first.
 
The onboarding experience lacks sufficient guidance for users who are not already familiar with what GameY is.
 
**Proposed solutions:**
- Add a brief welcome message or short description on the login screen explaining what GameY is and what the user can do.
- Consider an optional onboarding tooltip or short walkthrough for first-time users.
---
 
