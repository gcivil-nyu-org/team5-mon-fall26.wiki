# Sprint 5.4 Retrospective: Team 5, TaxiScope NYC

**Sprint goal:** Start coding: working app, real data, first map features.

**Outcome:** The Django application is scaffolded and the data pipeline works end to end. It loads real NYC TLC trip data (March to May 2026) into PostgreSQL: **265 zones, 37,949 zone-by-hour cells and 1,306,474 route-by-hour cells**, after cleaning out about 5.3% of invalid records. **US1 (demand map), US2 (select trip zones), US3 (demand heatmap) and US4 (time filters) are merged into `develop`.** The demo runs from a local instance, so under the course rule the sprint goal is only partly met.

## What went well, keep doing

- **Data pipeline:** the import runs in about 100 seconds and replaces the statistics in a single transaction. The cleaning and aggregation decisions are recorded in `docs/decisions.md`.
- **Pull requests with real review:** every merge into `develop` went through a reviewed PR, and `develop` stayed stable.
- **Docs in the repo:** story files, the High Level Design and `CLAUDE.md` kept everyone, and each person's AI-assisted coding session, working from the same context.
- **Parallel work:** stories were split so teammates could build in parallel without blocking each other.
- **High Level Design:** updated to match the real stack (Django, PostgreSQL, Leaflet) and the US4 design.

## What didn't go well, change

- **Production was not stood up in this sprint.** We chose the hosting design (Elastic Beanstalk plus RDS PostgreSQL on AWS) and drafted a step-by-step deployment runbook, including the release and tagging process. We prioritized finishing the application and data pipeline first, so the Production instance was not ready and this sprint's demo runs locally. Deploying Production is our first priority next sprint.
- **Branch targeting:** two PRs were opened against `main` instead of `develop`. We will set the GitHub default branch to `develop`.
- **Setup friction:** wrong Python version, Docker not running and port conflicts slowed onboarding. We will keep the setup guide current and test it on a fresh machine.
- **Story scope:** selecting a drop-off zone doesn't yet change the fare range. It is planned for later stories but should have been clearer in the scope of US2 and US4.
- **Estimation:** we kept planning poker as is for this sprint and will revisit the numbering next epic.

## To-Do next sprint

1. **Deploy Production (first priority)** from `main` with a release tag matching the ZenHub milestone, then set up Integration from `develop`.
2. Confirm the minimum trip count (proposed: 5) before the fare, duration and best/worst stories.
3. Update US5 and US6 to reflect what US4 already delivers.
4. Reduce the roughly 2.5 MB `/api/zones` payload (gzip, shape splitting).
5. Check the OpenStreetMap tile usage policy before the next demo.
6. Add CI so tests run on every PR.
