# td-recipe-planner

Recipe & Meal Planner app — React Native (Expo) + Node.js backend.

## Tech Stack

| Layer | Tech |
|---|---|
| Mobile | React Native + Expo SDK 56 |
| Routing | Expo Router v4 |
| State | Zustand |
| HTTP | Axios |
| Auth | JWT + Refresh Token |
| Secure Storage | expo-secure-store |
| Backend | Node.js + Express |
| ORM | Prisma |
| Database | PostgreSQL |
| External API | Spoonacular API |
| Deploy BE | Railway |
| Build APK | Expo EAS |

## Project Structure

```
td-recipe-planner/
├── src/
│   ├── app/                  # Expo Router pages
│   ├── features/
│   │   ├── auth/             # Login, Register
│   │   ├── recipe/           # Recipe browse & detail
│   │   ├── mealplan/         # Meal planner (7-day grid)
│   │   └── shopping/         # Shopping list & pantry
│   ├── components/           # Shared UI components
│   ├── hooks/                # Shared hooks
│   ├── store/                # Zustand stores
│   ├── api/                  # Axios API clients
│   ├── constants/            # Colors, spacing, etc.
│   └── types/                # TypeScript types
├── assets/                   # Icons, splash screen
├── backend/                  # Node.js + Express + Prisma
└── docs/project.md           # Full project spec
```

## Getting Started

### Mobile

```bash
npm install
npm start         # Expo dev server
npm run android   # Android emulator
npm run ios       # iOS simulator
```

### Backend

```bash
cd backend
npm install
npx prisma migrate dev
npm run dev
```

## App Features

- **Home** — Search & browse recipes (Spoonacular API), filter by diet, save favorites
- **Meal Planner** — 7-day × 3-meal grid, daily/weekly calorie totals
- **Shopping List** — Auto-generated from meal plan, pantry management, "What to cook today?"
- **Profile** — Account info, reminders, dark mode, logout
