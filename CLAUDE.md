# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A "pantry-first" family dinner planner in .NET 10: it picks a week of dinners that use what is already on hand, then lists what to buy. The product spec lives at https://claude.ai/artifact/PJFbBHxfXN5WfdMBdHLdtD. Work is organized by milestones from that spec: 1 = planner core library (done), 2 = Blazor WebAssembly app with pantry and recipe screens (done), 4 = move storage to Supabase so two phones share data. A MAUI app is planned to reuse the core library later.

## Commands

There is no `.sln`; build and test each project directly. Requires the .NET 10 SDK.

```
dotnet test tests/MealPlanner.Core.Tests                                         # all tests (xUnit)
dotnet test tests/MealPlanner.Core.Tests --filter "FullyQualifiedName~Expiring"   # single test by name fragment
dotnet run --project samples/PlannerConsole                                      # print a sample week
dotnet run --project src/MealPlanner.App                                         # Blazor app dev server (or `dotnet watch`)
dotnet build src/MealPlanner.App -c Release
```

CI (`.github/workflows/build.yml`) runs exactly the test, Release app build, and console sample above on every push and PR. `deploy.yml` publishes the app to GitHub Pages on push to `main`.

## Architecture

- `src/MealPlanner.Core` is a dependency-free library holding all planning logic. The app and the sample only call into it; keep planning rules here so the future MAUI app can reuse them.
  - `IngredientCatalog` is the single source of truth for ingredient identity. Every name from the pantry, recipes, or user input goes through `Resolve` (case/whitespace cleanup, aliases, naive singularization), and comparisons are case-insensitive. Unknown names become their own canonical entry in section `Other`.
  - `Planner.Plan` is greedy: locked meals are placed and reserved first, then each remaining night (in date order, skipping leftovers nights) scores every unused recipe, picks the best (ties broken by title), and `Reserve` drops each required on-hand ingredient one `StockLevel`. Recipes over a night's prep cap are excluded unless none fit. The grocery list is built from each meal's missing ingredients, grouped by `StoreSection`.
  - Score = `ScoreWeights` (Coverage 3, Expiry 2, Fit 1, Missing 1.5, Repetition 2); the formula and term definitions are in `README.md` and `Planner.Score`. Staples are assumed on hand unless the pantry tracks them as `Out`; optional ingredients never count as missing.
  - `StarterData` holds the family's real starting ingredients and 14 recipes; they seed both the app and the tests' expectations, so changing them can change planner output.
- `src/MealPlanner.App` is a Blazor WebAssembly PWA (mobile-first, bottom tab bar in `Layout/MainLayout.razor`).
  - `Services/AppStore` (scoped) holds all household data as one `AppData` JSON document in `localStorage` under key `meal-planner/v1`, and rebuilds the `IngredientCatalog` from `AppData.Ingredients` on load/save. Pages call `await Store.EnsureLoadedAsync()` before rendering, mutate `Store.Data`, then `SaveAsync()`. Pages should not touch storage directly; that is what lets milestone 4 swap in Supabase without page changes.
  - Serialization uses the source-generated `AppJsonContext` (string enums, nulls omitted). Changing the shape of `AppData` or the Core records it contains affects data already saved on users' phones; bump `AppData.Version`/the storage key deliberately.
  - Recipes are addressed by their index in `Store.Data.Recipes` (`/recipes/{Index}`), not by an id.
  - `Services/Labels` holds display text for enums. Its "use soon" window (4 days) mirrors `PlanOptions.ExpiringWithinDays`.
- `samples/PlannerConsole` builds a hard-coded pantry and options and prints a plan; it is the quickest way to sanity-check scoring changes.

## Gotchas

- GitHub Pages serves the app under `/<repo-name>/`: the deploy job rewrites `<base href>` and copies `index.html` to `404.html`. Keep in-app links relative (`href="recipes"`, not `href="/recipes"`) or they break in production.
- `wwwroot/index.html` uses .NET 10 asset placeholders (`OverrideHtmlAssetPlaceholders`, the `#[.{fingerprint}]` script name, empty importmap); don't replace them with literal paths.
