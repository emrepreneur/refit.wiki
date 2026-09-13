# Architecture

## Tech stack

| Layer | Choice | Notes |
|---|---|---|
| Language | Python | Whole project, front and back |
| Web framework | [Reflex](https://reflex.dev) | Full-stack Python, compiles to React — no JS written by hand |
| AI | OpenAI API (`gpt-5.6-terra`) | Recipe generation + nutrition estimation, prompted as a nutritionist |
| Database | [Neon](https://neon.tech) (serverless Postgres) | Planned — via SQLModel |
| Auth | Firebase Authentication | Planned — auth only, no Firestore; app data stays in Neon |
| Hosting | [Reflex Cloud](https://reflex.dev/hosting/) free tier | Chosen for zero-friction deploy (`reflex deploy`) and free-forever hobby plan |

Mobile is a later phase; no framework decision has been made for it yet.

## Core flow: AI recipe generation

`refit/services/nutrition_ai.py` calls the OpenAI Responses API with a system prompt that instructs the model to act like a real nutritionist, not a recipe search engine:

- Given a clear goal (e.g. "high-protein lunch"), it tailors the recipe tightly to that goal and explains why.
- Given no goal, it doesn't default to something generic — it proactively picks a sensible direction from the available ingredients and says what it optimized for.

The response is constrained with OpenAI's Structured Outputs (`json_schema`, `strict: true`) so the app always gets a well-formed recipe object (title, ingredients, steps, nutrition estimate, notes) instead of having to parse loose text.

## Data model (planned, not yet built)

- `User` — Firebase UID reference
- `Recipe` — title, ingredients, steps, estimated nutrition, source (`ai_generated` / `manual`), owning user
- `MealLog` — user, recipe, timestamp, portion
- `NutritionGoal` (maybe) — a user's general daily targets, for future use

## Why not an external recipe API in MVP

Spoonacular/Edamam etc. were considered but deferred — see [Roadmap](Roadmap). Their free tiers are unclear/limited, which conflicted with the zero-budget goal for the MVP, and the OpenAI API already covers both recipe generation and nutrition estimation on its own.
