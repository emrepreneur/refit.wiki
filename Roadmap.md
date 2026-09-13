# Roadmap

## Phase 1 — MVP (current)

Built first for personal use (private repo).

- [x] Project skeleton (Reflex app, repo, tooling)
- [x] AI recipe generation prototype: ingredients + optional nutrition goal → tailored recipe with nutrition estimate
- [ ] Persistent data model (Neon + SQLModel): `User`, `Recipe`, `MealLog`
- [ ] Auth (Firebase Authentication)
- [ ] Recipe search/discovery across saved + AI-generated recipes
- [ ] Deploy to Reflex Cloud

## Phase 2 — Open source & public launch

- [ ] Clean up for public repo, open-source it
- [ ] Launch (e.g. Product Hunt)
- [ ] External recipe source integration (Spoonacular, Edamam, or similar) to broaden the recipe pool beyond AI-generated + manually added recipes — deferred out of MVP because free-tier limits on these APIs were unclear/restrictive and conflicted with the zero-budget MVP goal
- [ ] Mobile app — no tech decision made yet (Python has no strong mobile story, so this will be decided fresh when this phase starts)

See [Architecture](Architecture) for the technical decisions behind Phase 1.
