# RecipeBox — Expo Go App

A React Native & Expo mobile application for discovering, saving, and sharing recipes with **Expo Router**, **TheMealDB API**, **AsyncStorage**, and **Firebase Firestore**.

## Features

- **Home — Firebase Recipe Submission (`src/app/index.tsx`)**:
  - Interactive **Share a Recipe** form (Recipe Name, Chef / Origin, Category chips, and optional Key Ingredients / Notes) that validates input and stores entries directly in **Firebase Firestore** (`recipes` collection) with an inline confirmation banner and Document ID.
- **Explore — TheMealDB Live Search (`src/app/explore.tsx`)**:
  - Searches recipes live from the [TheMealDB API](https://www.themealdb.com/api.php) via `axios`.
  - Tappable category cards (*Chicken*, *Dessert*, *Vegetarian*, *Seafood*), loading/error/retry states, and **Save to My Recipes** with duplicate protection.
- **My Recipes — Local CRUD Library (`src/app/recipes.tsx`)**:
  - Full Create, Read, Update, and Delete (CRUD) recipe management backed by `AsyncStorage` (`@recipebox_recipes_v1`).
  - Automatically syncs on tab focus so recipes saved from **Explore** appear right away, plus live search and horizontal category filter pills (`ALL`, `CHICKEN`, `DESSERT`, `VEGETARIAN`, `SEAFOOD`).
- **Custom Floating Tab Bar & Adaptive Theme**:
  - Custom bottom navigation bar (`src/components/app-tabs.tsx`) and automatic light/dark mode support (`src/constants/theme.ts`).

## Getting Started

```bash
npm install
npx expo start
```

Scan the QR code with **Expo Go** on Android or iOS, or run `npm run web` for browser preview.
