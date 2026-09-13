# Roadmap

## Phase 1 — MVP (current)

Built first for personal use (private repo).

- [x] Project skeleton (Reflex app, repo, tooling)
- [x] AI recipe generation: ingredients, and/or a free-form open request, and/or a nutrition goal → tailored recipe with nutrition estimate, prep time, and servings
- [x] Preferences: nutrition goal, servings (scales quantities), cuisine
- [x] Persistent data model (Neon + SQLModel): `User`, `Recipe`, `MealLog`
- [x] Log this meal / Save this recipe / New recipe actions (no duplicate rows when a recipe is both logged and saved)
- [x] Follow-up refinement — revise the current recipe in place (e.g. "no paprika, what else can I use?") instead of starting over, via OpenAI conversation chaining
- [x] Branding pass: re-fit name, Fraunces/Inter fonts, warm theme, softened dark mode
- [ ] Auth (Firebase Authentication) — everything currently runs under one hardcoded default user
- [ ] Recipe search/discovery across saved + AI-generated recipes
- [ ] Deploy to Reflex Cloud

## Phase 2 — Open source & public launch

- [ ] Clean up for public repo, open-source it
- [ ] Launch (e.g. Product Hunt)
- [ ] External recipe source integration (Spoonacular, Edamam, or similar) to broaden the recipe pool beyond AI-generated + manually added recipes — deferred out of MVP because free-tier limits on these APIs were unclear/restrictive and conflicted with the zero-budget MVP goal
- [ ] Mobile app — no tech decision made yet (Python has no strong mobile story, so this will be decided fresh when this phase starts)

## Future / Social

Not scheduled yet. The design philosophy below is already decided and **should not be relitigated without both Emre and Revna** — capturing it now so it isn't lost, and so any future recipe/social feature gets checked against the anti-flex constraint before being built.

### "re-fit Community"

- **Structure:** two clearly separated areas in the app — (1) the user's private space (own goals, own recipes, own logs) and (2) a separate tab, tentatively "re-fit Community," an Instagram/Facebook-style feed where people browse recipes and follow each other. These must stay visually and functionally separate — private tracking data should never bleed into the social feed.
- **In Community:** users can optionally publish their own recipes, follow other users, and recipes are organized into shared categories (a shared, blog-like area). No open editing of someone else's published recipe (not wiki-style) — but "collaborative recipes" (multiple contributors by design/invitation) are a separate, allowed concept, distinct from open editing.
- **Hard constraint:** the Community must exist *only* to help people give each other advice and recipe tips. It must never become a platform for flexing/bragging — e.g. "look how few calories I ate today," "look how fit I am," showing off a meal. The design has to actively prevent this dynamic, not just discourage it.
- **Concrete rules that follow from that constraint:**
  - **No photos at all** — rules out meal photos entirely, even though that's a normal recipe-app staple.
  - **No comments on recipes** — comment tone/content can't be controlled or predicted; this avoids a moderation burden and toxic comparison threads.

See [Architecture](Architecture) for the technical decisions behind Phase 1.
