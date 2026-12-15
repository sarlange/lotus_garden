# Lotus Garden — Productivity Companion (CS4 Final Deliverable)

Lotus Garden is a mobile-first productivity Progressive Web App (PWA) built with **TypeScript, React, and Next.js (App Router)**. It turns tasks, deadlines, free-time blocks, and recurring commitments into a realistic daily briefing and weekly schedule—complete with task splitting, infeasibility warnings, customizable planning preferences, lo-fi ambient audio, keyboard shortcuts, smooth Framer Motion interactions, haptic/tactile feedback, and full iPhone Home Screen installation via Vercel.

## Features Included
- **Real Scheduling Engine (`src/lib/scheduler.ts`):** Splits long tasks into configurable focus sessions with breaks, schedules around free-time blocks and busy events (one-time or weekly recurring), supports 7 user-selectable planning preferences (`Balanced`, `Deadline first`, `Importance first`, `Difficulty first`, `Shortest tasks first`, `Longest tasks first`, `Category first`), and surfaces honest `overdue`, `capacity`, and `horizon` warnings.
- **Home ("Today's briefing"):** Quick-add bar, live completion progress ring, built-in timestamp-based Focus Timer, "Work that needs attention" warnings/cards, and "Daily briefing & plan" with Log Session, Skip Session, and Replan actions.
- **To-dos ("Current to-dos"):** Search, `All / Open / Done` filters, animated checkboxes with strikethrough and confetti celebration, expandable subtasks, notes, drag-to-reorder, and full editing.
- **Calendar:** Interactive Monthly calendar (with working previous/next month navigation, today indicator, and dot markers), 7-day Weekly schedule view, Free-time & Busy Event manager, and client-side `.ics` calendar file import.
- **Personalization & Audio:** Light and Dusk modes, 8 high-contrast color palettes (`Lotus`, `Ocean`, `Sunset`, `Forest`, `Rose`, `Midnight`, `Citrus`, `Lavender`), and a built-in Web Audio API procedural lo-fi music toggle with volume control (works offline with zero external API dependencies).
- **Keyboard Shortcuts & Empty States:** Global input-safe shortcuts (`N`, `Q`, `/`, `1`–`4`, `M`, `D`, `?`, `Escape`) plus dedicated empty-state cards with direct action buttons across every view.
- **Progressive Web App (PWA):** Web App Manifest (`src/app/manifest.ts`), 180×180 `src/app/apple-icon.png`, iOS standalone metadata with safe-area insets, and a production-only network-first Service Worker (`public/sw.js`).

## How to Run Locally from Source Code
Prerequisites: **Node.js 20.9+ (LTS)** from [nodejs.org](https://nodejs.org/).

1. Extract `Lange_S_2026_Final.zip` and open a terminal inside the extracted folder.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
4. Open [http://localhost:3000](http://localhost:3000) in your browser.

To test the production build (including the Service Worker):
```bash
npm run build
npm run start
```

## Verification & Automated Tests
Run all four checks from the project root:
```bash
npx tsc --noEmit
npx eslint .
npx vitest run
npm run build
```

## Deploy to Vercel & Install on iPhone
1. Push this project folder to a GitHub repository.
2. Sign in to [vercel.com](https://vercel.com), click **Add New Project**, import your GitHub repo, keep the detected Next.js settings, and click **Deploy**.
3. Open the deployed `https://...vercel.app` URL in **Safari** on your iPhone.
4. Tap the **Share** button → **Add to Home Screen** → **Add**.
5. Launch **Lotus Garden** from your iPhone Home Screen to run it full-screen like a native app.
