# CLAUDE.md — td-recipe-planner

> **Expo SDK 56** — always read versioned docs before writing Expo code:
> https://docs.expo.dev/versions/v56.0.0/

---

## Project Overview

Recipe & Meal Planner mobile app (React Native + Expo). Users can browse recipes via Spoonacular API, plan meals on a 7-day grid, auto-generate a shopping list, and manage a pantry. The repo contains both the mobile app (root) and a REST API backend (`backend/`).

---

## Tech Stack

| Layer | Tech |
|---|---|
| Mobile | React Native 0.85 + Expo SDK 56 |
| Routing | Expo Router v4 (file-based, `src/app/`) |
| State | Zustand |
| HTTP | Axios (shared client in `src/api/client.ts`) |
| Auth | JWT + Refresh Token via `expo-secure-store` |
| Backend | Node.js + Express + Prisma + PostgreSQL |
| External API | Spoonacular API |
| Deploy | Railway (backend), Expo EAS (APK) |

---

## Project Structure

```
td-recipe-planner/
├── src/
│   ├── app/                     # Expo Router pages (file = route)
│   │   ├── _layout.tsx          # Root layout (ThemeProvider + Stack)
│   │   ├── (auth)/              # Auth screens (unauthenticated)
│   │   └── (tabs)/              # Main tab navigator
│   ├── features/
│   │   ├── auth/                # Login, register, token refresh
│   │   ├── recipe/              # Browse, search, detail, favorites
│   │   ├── mealplan/            # 7-day × 3-meal grid, calorie totals
│   │   └── shopping/            # Shopping list, pantry, suggestions
│   ├── components/              # Shared UI components
│   ├── hooks/                   # Shared hooks (e.g. useDebounce)
│   ├── store/                   # Root Zustand store setup
│   ├── api/                     # Axios client + interceptors
│   ├── constants/               # Colors, spacing, typography
│   └── types/                   # Shared TypeScript types
├── assets/images/               # icon.png, splash-icon.png, android-icon-*.png
├── backend/                     # Express + Prisma backend
│   ├── src/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── middlewares/
│   │   └── services/
│   └── prisma/schema.prisma
├── docs/project.md              # Full product spec — read before adding features
├── app.json                     # Expo config
└── tsconfig.json                # @/ → src/, @/assets/ → assets/
```

---

## Development Commands

### Mobile

```bash
npm install
npm start          # Expo dev server (scan QR with Expo Go)
npm run android    # Android emulator
npm run ios        # iOS simulator
npm run lint       # ESLint via expo lint
```

### Backend

```bash
cd backend
npm install
cp .env.example .env          # fill DATABASE_URL, JWT_SECRET
npx prisma migrate dev        # run migrations
npx prisma studio             # DB GUI (optional)
npm run dev                   # nodemon dev server
```

---

## Feature Development Pattern

Each feature in `src/features/<name>/` owns:

```
src/features/recipe/
├── screens/          # Thin screen components (just layout + hooks)
│   ├── recipe-list.tsx
│   └── recipe-detail.tsx
├── components/       # Feature-specific UI (RecipeCard, FilterChip…)
├── hooks/            # useRecipeSearch, useRecipeDetail…
├── store.ts          # Zustand slice: useRecipeStore
├── api.ts            # Axios calls to backend/Spoonacular
└── types.ts          # Recipe, RecipeDetail, Filter…
```

**Adding a new feature:**
1. Create `src/features/<name>/` with above structure
2. Add route files under `src/app/(tabs)/` or `src/app/(auth)/`
3. Register Zustand store in `src/store/index.ts` if needed
4. Add API base URL constant in `src/api/client.ts`

---

## Architecture Decisions

- **Screens are thin** — all logic lives in hooks or stores, screens only render
- **Zustand over Context** — one store file per feature, no prop drilling
- **expo-secure-store for tokens** — never use AsyncStorage for auth data
- **Optimistic updates** — UI updates immediately, rolls back on API error
- **Offline queue** — use `@react-native-community/netinfo` to queue mutations when offline

---

## Routing (Expo Router v4)

```
src/app/
├── _layout.tsx            # Root: ThemeProvider + Stack
├── (auth)/
│   ├── _layout.tsx        # Stack for auth screens
│   ├── login.tsx
│   └── register.tsx
└── (tabs)/
    ├── _layout.tsx        # Tab navigator (4 tabs)
    ├── index.tsx          # Tab 1: Home / Recipe Browser
    ├── meal-planner.tsx   # Tab 2: Meal Planner
    ├── shopping.tsx       # Tab 3: Shopping List
    └── profile.tsx        # Tab 4: Profile
```

- Use `router.push()` / `router.replace()` from `expo-router` — never `react-navigation` directly
- Auth guard: redirect unauthenticated users to `/(auth)/login` in root `_layout.tsx`

---

## State Management (Zustand)

```ts
// src/features/recipe/store.ts
import { create } from 'zustand';

interface RecipeStore {
  favorites: Recipe[];
  addFavorite: (recipe: Recipe) => void;
}

export const useRecipeStore = create<RecipeStore>((set) => ({
  favorites: [],
  addFavorite: (recipe) =>
    set((state) => ({ favorites: [...state.favorites, recipe] })),
}));
```

---

## HTTP & Auth

- Shared Axios instance: `src/api/client.ts`
- Attach `Authorization: Bearer <token>` via request interceptor
- On 401: use refresh token to get new access token, retry original request
- On refresh failure: clear tokens, redirect to login
- Tokens stored with `expo-secure-store` keys: `access_token`, `refresh_token`

---

## Environment Variables

```bash
# .env (root — mobile)
EXPO_PUBLIC_SPOONACULAR_KEY=your_key_here
EXPO_PUBLIC_API_BASE_URL=https://your-backend.railway.app

# backend/.env
DATABASE_URL=postgresql://...
JWT_SECRET=your_secret
JWT_REFRESH_SECRET=your_refresh_secret
PORT=3000
```

Access in mobile code: `process.env.EXPO_PUBLIC_*` (prefix required for Expo).

---

## Database Schema

```
User
  id, email, passwordHash, createdAt

MealPlan
  id, userId, date (YYYY-MM-DD), mealType (BREAKFAST|LUNCH|DINNER)
  recipeId (Spoonacular), recipeName, calories

Favorite
  id, userId, recipeId, recipeName, imageUrl

PantryItem
  id, userId, name
```

---

## Spoonacular API

Base URL: `https://api.spoonacular.com`

| Purpose | Endpoint |
|---|---|
| Search recipes | `GET /recipes/complexSearch` |
| Recipe detail + ingredients | `GET /recipes/{id}/information` |
| Find by ingredients (pantry) | `GET /recipes/findByIngredients` |
| Nutrition info | `GET /recipes/{id}/nutritionWidget.json` |

Pass `?apiKey=` on every request. Rate limit: 150 req/day on free tier.

---

## Coding Conventions

- **TypeScript strict** — no `any`, no `@ts-ignore`
- **No inline styles** — always `StyleSheet.create()`
- **No hardcoded strings** — colors/spacing in `src/constants/`, copy in feature `types.ts`
- Functional components only, no class components
- File names: `kebab-case.tsx` for components, `use-something.ts` for hooks

### Naming

| Thing | Convention | Example |
|---|---|---|
| Component | PascalCase | `RecipeCard` |
| Hook | `useCamelCase` | `useRecipeSearch` |
| Zustand store | `usePascalStore` | `useRecipeStore` |
| API function | camelCase | `fetchRecipeById` |
| Route/screen file | kebab-case | `recipe-detail.tsx` |
| Constant | UPPER_SNAKE | `BASE_URL` |

---

## Git Workflow

```
main          — production-ready
dev           — integration branch
feature/*     — new features (branch from dev)
fix/*         — bug fixes
```

Commit format: `type(scope): message`
Types: `feat`, `fix`, `refactor`, `chore`, `docs`
Example: `feat(auth): add refresh token interceptor`

---

## Testing

- Unit tests with **Jest** + **React Native Testing Library**
- Test files colocated: `src/features/auth/hooks/use-auth.test.ts`
- Run: `npx jest` (not yet configured — set up when first test is needed)
- Mock `expo-secure-store` and `expo-router` in tests

---

## Security Rules

1. Never commit `.env`, API keys, or JWT secrets
2. Use `expo-secure-store` for tokens — never `AsyncStorage`
3. Sanitize all user input before sending to backend
4. Backend validates JWT on every protected route
5. Never expose `SPOONACULAR_KEY` in backend routes — proxy calls from backend if needed

---

## Known Gotchas

- `expo-symbols` requires iOS 16+ — avoid for core UI, use fallback icons for Android
- Expo Router v4 uses `src/app/` as root when `src/` directory exists (auto-detected)
- `react-native-reanimated` requires Babel plugin — already in Expo config via `reactCompiler: true`
- Spoonacular free tier: 150 requests/day — cache responses in Zustand, avoid redundant calls
- Windows dev: use `npm start` not `yarn start` to avoid Metro cache issues

---

## Current Status

- [x] Expo project setup, boilerplate cleaned
- [x] Feature folder structure created
- [ ] Install deps: `zustand axios expo-secure-store @react-native-community/netinfo`
- [ ] Auth feature (login, register, JWT interceptor)
- [ ] Recipe browse + detail (Spoonacular integration)
- [ ] Meal planner grid
- [ ] Shopping list + pantry
- [ ] Backend (Express + Prisma)
- [ ] Deploy Railway + EAS build
