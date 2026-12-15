# Lotus Garden — Productivity Companion (CS4 Final Deliverable)

Lotus Garden is a mobile-first productivity Progressive Web App (PWA) built with **TypeScript, React, and Next.js (App Router)**. It turns tasks, deadlines, free-time blocks, and recurring commitments into a realistic daily briefing and weekly schedule—complete with task splitting, infeasibility warnings, customizable planning preferences, lo-fi ambient audio, keyboard shortcuts, smooth Framer Motion interactions, haptic/tactile feedback, and full iPhone Home Screen installation via Vercel.

Take a look on Vercel: https://lotus-garden-app.vercel.app/

## Features Included
- **Real Scheduling Engine (`src/lib/scheduler.ts`):** Splits long tasks into configurable focus sessions with breaks, schedules around free-time blocks and busy events (one-time or weekly recurring), supports 7 user-selectable planning preferences (`Balanced`, `Deadline first`, `Importance first`, `Difficulty first`, `Shortest tasks first`, `Longest tasks first`, `Category first`), and surfaces honest `overdue`, `capacity`, and `horizon` warnings.
- **Home ("Today's briefing"):** Quick-add bar, live completion progress ring, built-in timestamp-based Focus Timer, "Work that needs attention" warnings/cards, and "Daily briefing & plan" with Log Session, Skip Session, and Replan actions.
- **To-dos ("Current to-dos"):** Search, `All / Open / Done` filters, animated checkboxes with strikethrough and confetti celebration, expandable subtasks, notes, drag-to-reorder, and full editing.
- **Calendar:** Interactive Monthly calendar (with working previous/next month navigation, today indicator, and dot markers), 7-day Weekly schedule view, Free-time & Busy Event manager, and client-side `.ics` calendar file import.
- **Personalization & Audio:** Light and Dusk modes, 8 high-contrast color palettes (`Lotus`, `Ocean`, `Sunset`, `Forest`, `Rose`, `Midnight`, `Citrus`, `Lavender`), and a built-in Web Audio API procedural lo-fi music toggle with volume control (works offline with zero external API dependencies).
- **Keyboard Shortcuts & Empty States:** Global input-safe shortcuts (`N`, `Q`, `/`, `1`–`4`, `M`, `D`, `?`, `Escape`) plus dedicated empty-state cards with direct action buttons across every view.
- **Progressive Web App (PWA):** Web App Manifest (`src/app/manifest.ts`), 180×180 `src/app/apple-icon.png`, iOS standalone metadata with safe-area insets, and a production-only network-first Service Worker (`public/sw.js`).

