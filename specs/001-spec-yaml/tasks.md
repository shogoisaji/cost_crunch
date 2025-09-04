# Tasks: Cost Crunch Application

**Input**: Design documents from `/specs/001-spec-yaml/`
**Prerequisites**: plan.md, research.md, data-model.md, contracts/

## Format: `[ID] [P?] Description`
- **[P]**: Can run in parallel (different files, no dependencies)

## Path Conventions
- **API**: `api/src/`, `api/tests/`
- **iOS**: `ios/`
- **Web**: `web/`

## Phase 3.1: Setup
- [ ] T001 Create project structure: `api/`, `ios/`, `web/` directories.
- [ ] T002 [P] Initialize Cloudflare Workers project in `api/` with `wrangler`.
- [ ] T003 [P] Initialize Flutter project in `ios/`.
- [ ] T004 [P] Initialize Vite project (e.g., with React) in `web/`.
- [ ] T005 [P] Configure linting and formatting for all three projects.

## Phase 3.2: Tests First (TDD) ⚠️ MUST COMPLETE BEFORE 3.3
**CRITICAL: These tests MUST be written and MUST FAIL before ANY implementation**

### Backend (API)
- [ ] T006 [P] Contract test for REST API in `api/tests/contract/rest.test.ts` based on `contracts/rest-api.yaml`.
- [ ] T007 [P] Contract test for WebSocket API in `api/tests/contract/ws.test.ts` based on `contracts/ws-api.yaml`.
- [ ] T008 [P] Integration test for Host Flow in `api/tests/integration/host-flow.test.ts`.
- [ ] T009 [P] Integration test for Player Flow in `api/tests/integration/player-flow.test.ts`.

## Phase 3.3: Core Implementation (ONLY after tests are failing)

### Backend (API)
- [ ] T010 [P] Implement data models from `data-model.md` in `api/src/models.ts`.
- [ ] T011 Implement Durable Object `Room` in `api/src/room.ts`.
- [ ] T012 Implement REST endpoint `POST /rooms` in `api/src/index.ts`.
- [ ] T013 Implement REST endpoint `POST /rooms/{roomId}/guesses` in `api/src/index.ts`.
- [ ] T014 Implement REST endpoint `POST /rooms/{roomId}/lock` in `api/src/index.ts`.
- [ ] T015 Implement WebSocket endpoint `/rooms/{roomId}/host/ws` in `api/src/index.ts`.
- [ ] T016 Implement game logic (winner calculation, tie-breaking) in `api/src/game.ts`.

### Frontend (iOS - Host)
- [ ] T017 [P] Implement UI for Home screen (New/History) in `ios/lib/screens/home_screen.dart`.
- [ ] T018 [P] Implement UI for Price Input screen in `ios/lib/screens/price_input_screen.dart`.
- [ ] T019 [P] Implement UI for Lobby screen (QR/PIN) in `ios/lib/screens/lobby_screen.dart`.
- [ ] T020 [P] Implement UI for Game Progress screen in `ios/lib/screens/progress_screen.dart`.
- [ ] T021 [P] Implement UI for Results screen in `ios/lib/screens/results_screen.dart`.
- [ ] T022 Implement WebSocket client and state management for host flow in `ios/lib/services/game_service.dart`.
- [ ] T023 Implement local storage for game history in `ios/lib/services/history_service.dart`.

### Frontend (Web - Player)
- [ ] T024 [P] Implement UI for Join screen (Nickname/PIN) in `web/src/pages/Join.tsx`.
- [ ] T025 [P] Implement UI for Guess Input screen in `web/src/pages/Guess.tsx`.
- [ ] T026 [P] Implement UI for Confirmation screen in `web/src/pages/Confirmation.tsx`.
- [ ] T027 Implement API client for submitting guess in `web/src/services/api.ts`.

## Phase 3.4: Integration
- [ ] T028 Integrate iOS app with backend API and WebSocket.
- [ ] T029 Integrate web app with backend API.
- [ ] T030 Configure Cloudflare Turnstile for web app.

## Phase 3.5: Polish
- [ ] T031 [P] Add unit tests for game logic in `api/tests/unit/game.test.ts`.
- [ ] T032 [P] Add unit tests for Flutter UI components.
- [ ] T033 [P] Add unit tests for React components.
- [ ] T034 [P] Update documentation (`README.md` for each project).

## Dependencies
- Setup (T001-T005) must be done first.
- Tests (T006-T009) must be done before Core Implementation (T010-T027).
- Backend models (T010) block other backend tasks.
- Backend API (T011-T016) blocks frontend integration (T028-T029).

## Parallel Example
```
# The following setup and test tasks can be run in parallel:
Task: "T002 [P] Initialize Cloudflare Workers project in api/ with wrangler."
Task: "T003 [P] Initialize Flutter project in ios/."
Task: "T004 [P] Initialize Vite project (e.g., with React) in web/."
Task: "T006 [P] Contract test for REST API in api/tests/contract/rest.test.ts"
Task: "T007 [P] Contract test for WebSocket API in api/tests/contract/ws.test.ts"
```
