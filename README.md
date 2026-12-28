# Brain Buddy — Recovery & Habit Tracker

A Next.js application designed around habit building and personal progress. It provides onboarding, daily check-ins, streak tracking, achievements, educational activities, and tools for managing online triggers.

## Features
- Signup, login, and onboarding flow.
- Dashboard with daily check-ins and streak goals.
- Progress statistics, history, and achievement milestones.
- Community-style encouragement and routine cards.
- Website and keyword filtering tools.
- Educational modules, mindfulness activities, and a transformation timeline.
- Responsive interface for mobile and desktop.

## Tech stack
- Next.js App Router
- TypeScript and React
- Supabase Auth and PostgreSQL
- Row Level Security (RLS)
- Tailwind CSS and reusable UI components

## Getting started
Requires Node.js and npm or pnpm. Install dependencies using the lockfile included in the repository.

```bash
git clone https://github.com/TejasLogic/Addiction-app.git
cd Addiction-app
pnpm install
pnpm dev
```

Open http://localhost:3000.

## Configuration
Create and configure a Supabase project, then provide the environment variables referenced by the application. Apply the database schema and verify RLS policies before using real accounts. Keep private keys and credentials out of source control.

## Useful project notes
See [FEATURES.md](FEATURES.md) for the repository's feature checklist and implementation notes.

---
Created by [TejasLogic](https://github.com/TejasLogic).
