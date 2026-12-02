# Clicker Game — Tasks

Legend: `[x]` done, `[ ]` todo. Commit and push after each completed task. Run `cargo test` and `npm run types:check` before marking a task done.

## Phase 0 — Plan and baseline

- [x] Review architecture: one composable, dumb components, server owns state.
- [x] Write AGENTS.md with Vue/Inertia/SQLite game rules.
- [x] Fix CI: use SQLite (no postgres driver is compiled) instead of a Postgres service.
- [x] Write tasks.md — this file.

## Phase 1 — Frontend toolchain: React → Vue + Inertia Vue

- [ ] Add `vue`, `@inertiajs/vue3`, `@vitejs/plugin-vue`, `vue-tsc`; remove React deps; `npm install`.
- [ ] Update `vite.config.ts`: swap `react()` for `vue()`, keep WGSL plugin; update `tsconfig.json` for `.vue` + `vue-tsc`.
- [ ] Replace `resources/js/app.tsx` with `resources/js/app.ts` using `createInertiaApp` from `@inertiajs/vue3`.
- [ ] Update `resources/views/app.html`: Vue page `.vue` paths, drop `vite_react_refresh()`.
- [ ] Port `Welcome.tsx` (including the WebGPU terrain) and `Error.tsx` to `.vue`; delete old `.tsx` pages.
- [ ] Validate: `npm run types:check`, `npm run check`, `npm run build`, `cargo test`; commit + push.

## Phase 2 — Backend: model, migration, actions, routes

- [ ] Add forward-only migration `create_game_states_table` (singleton row: id, score).
- [ ] Add `GameState` model (`#[model]`) in `src/models/`, export from `mod.rs`.
- [ ] Add `src/actions/game.rs`: `UPGRADES` catalog (cursor, grandma, farm), `cost`, `state`, `click`, `tick`, `buy` using atomic `update!`; no client trust.
- [ ] Add `src/http/handlers/game/mod.rs` (`show` renders `ClickerGame` with `state`) + `clicks.rs`, `ticks.rs`, `purchases.rs` sub-resource handlers returning redirects.
- [ ] Wire routes in `src/routes/web.rs`: `GET /` → game show, `POST /game/click`, `POST /game/tick`, `POST /game/upgrades/{upgrade}/purchase`.
- [ ] Add feature tests: page props, click +1, purchase cost/owned, auto-tick by CPS, insufficient funds, invalid upgrade id.
- [ ] Validate: `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test`; commit + push.

## Phase 3 — Frontend game

- [ ] Add `resources/js/types/game.ts` with `Upgrade`, `GameState` interfaces.
- [ ] Add `resources/js/composables/useGameState.ts`: `ref`/`computed` state, Inertia posts, `setInterval` + `onUnmounted` cleanup.
- [ ] Add dumb components: `GameButton.vue`, `ScoreDisplay.vue`, `UpgradeItem.vue`, `UpgradeShop.vue`.
- [ ] Add `components/ClickerGame.vue` orchestrating props down / events up.
- [ ] Add `pages/ClickerGame.vue` Inertia page that passes server `state` into the main component; style with CSS/Tailwind.
- [ ] Validate: `npm run types:check`, `npm run check`, `npm run build`, `cargo test`; commit + push.

## Phase 4 — Finish

- [ ] Manual smoke test via `cargo run -- serve` + `npm run dev`: click, buy, wait for auto points, refresh to confirm SQLite persistence.
- [ ] Confirm CI green on GitHub after the final push.
- [ ] Update AGENTS.md/tasks.md with any patterns learned; final commit + push.
