# Implementation Plan: Cost Crunch Application

**Branch**: `001-spec-yaml` | **Date**: 2025-09-04 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/Users/shogoisaji/src/flutter/release_app/cost_crunch/cost_crunch/specs/001-spec-yaml/spec.md`

## Execution Flow (/plan command scope)
```
1. Load feature spec from Input path
   → If not found: ERROR "No feature spec at {path}"
2. Fill Technical Context (scan for NEEDS CLARIFICATION)
   → Detect Project Type from context (web=frontend+backend, mobile=app+api)
   → Set Structure Decision based on project type
3. Evaluate Constitution Check section below
   → If violations exist: Document in Complexity Tracking
   → If no justification possible: ERROR "Simplify approach first"
   → Update Progress Tracking: Initial Constitution Check
4. Execute Phase 0 → research.md
   → If NEEDS CLARIFICATION remain: ERROR "Resolve unknowns"
5. Execute Phase 1 → contracts, data-model.md, quickstart.md, agent-specific template file (e.g., `CLAUDE.md` for Claude Code, `.github/copilot-instructions.md` for GitHub Copilot, or `GEMINI.md` for Gemini CLI).
6. Re-evaluate Constitution Check section
   → If new violations: Refactor design, return to Phase 1
   → Update Progress Tracking: Post-Design Constitution Check
7. Plan Phase 2 → Describe task generation approach (DO NOT create tasks.md)
8. STOP - Ready for /tasks command
```

**IMPORTANT**: The /plan command STOPS at step 7. Phases 2-4 are executed by other commands:
- Phase 2: /tasks command creates tasks.md
- Phase 3-4: Implementation execution (manual or via tools)

## Summary
This plan outlines the implementation of the "Cost Crunch" application, a real-time price guessing game. The technical approach is based on a detailed specification provided in `spec.yaml`. The architecture consists of an iOS host application (built with Flutter), a web-based client for players, and a serverless backend on Cloudflare Workers with Durable Objects for real-time coordination.

## Technical Context
**Language/Version**: Flutter (iOS), TypeScript/JavaScript (Cloudflare Workers/Web)
**Primary Dependencies**: Flutter, Cloudflare Workers, Durable Objects, Vite
**Storage**: Durable Object Storage (temporary, for game state), CoreData/SQLite (on-device for host history)
**Testing**: Unit, Integration, and Load testing as specified in `spec.yaml`
**Target Platform**: iOS 16+ (Host), Modern Web Browsers (Players)
**Project Type**: Mobile + API
**Performance Goals**: Low-latency real-time interaction for the host.
**Constraints**: Max 50 players/room, single guess per player, ephemeral server data.
**Scale/Scope**: Single-purpose application for small-group gameplay.

## Constitution Check
*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

**Simplicity**:
- Projects: [#] 3 (api, ios, web)
- Using framework directly? Yes
- Single data model? Yes
- Avoiding patterns? Yes

**Architecture**:
- EVERY feature as library? N/A (This is the main application)
- Libraries listed: N/A
- CLI per library: N/A
- Library docs: N/A

**Testing (NON-NEGOTIABLE)**:
- RED-GREEN-Refactor cycle enforced? Yes
- Git commits show tests before implementation? Yes
- Order: Contract→Integration→E2E→Unit strictly followed? Yes
- Real dependencies used? Yes
- Integration tests for: new libraries, contract changes, shared schemas? Yes
- FORBIDDEN: Implementation before test, skipping RED phase. Yes

**Observability**:
- Structured logging included? Yes
- Frontend logs → backend? No (Separate concerns)
- Error context sufficient? Yes

**Versioning**:
- Version number assigned? 1.1.0
- BUILD increments on every change? Yes
- Breaking changes handled? Yes

## Project Structure

### Documentation (this feature)
```
specs/001-spec-yaml/
├── plan.md              # This file (/plan command output)
├── research.md          # Phase 0 output (/plan command)
├── data-model.md        # Phase 1 output (/plan command)
├── quickstart.md        # Phase 1 output (/plan command)
├── contracts/           # Phase 1 output (/plan command)
└── tasks.md             # Phase 2 output (/tasks command - NOT created by /plan)
```

### Source Code (repository root)
```
# Option 3: Mobile + API (when "iOS/Android" detected)
api/
└── [same as backend above]

ios/ or android/
└── [platform-specific structure]
```

**Structure Decision**: Option 3: Mobile + API

## Phase 0: Outline & Research
The `spec.yaml` provided is extremely detailed, serving as the primary source of truth for technical decisions. No major unknowns require extensive research. The `research.md` file will therefore summarize the key technology choices and their implications as defined in the specification.

**Output**: `research.md` summarizing the architecture from `spec.yaml`.

## Phase 1: Design & Contracts
*Prerequisites: research.md complete*

1.  **Extract entities from `spec.yaml`** → `data-model.md`: The `data_models` section of the spec will be formalized into a markdown document.
2.  **Generate API contracts** from `spec.yaml`: The `rest_api` and `host_websocket_contracts` sections will be used to create an OpenAPI specification for the REST API and an AsyncAPI specification for the WebSocket API. These will be placed in the `contracts/` directory.
3.  **Generate contract tests**: Failing contract tests will be generated based on the API specifications.
4.  **Extract test scenarios**: The `host_flow` and `player_flow` will be used to create integration test scenarios and a `quickstart.md` guide.
5.  **Update agent file incrementally**: A `GEMINI.md` file will be created in the repository root to provide context for the AI assistant.

**Output**: `data-model.md`, `contracts/rest-api.yaml`, `contracts/ws-api.yaml`, failing tests, `quickstart.md`, `GEMINI.md`.

## Phase 2: Task Planning Approach
*This section describes what the /tasks command will do - DO NOT execute during /plan*

**Task Generation Strategy**:
- Load `/templates/tasks-template.md` as base.
- Generate tasks from the Phase 1 design artifacts:
    - Create tasks for setting up the project structure (api, ios, web).
    - For each endpoint in the OpenAPI spec, create a contract test task and an implementation task.
    - For each message in the AsyncAPI spec, create a contract test task and an implementation task.
    - For each entity in `data-model.md`, create a model creation task.
    - For each flow in `quickstart.md`, create an integration test task.

**Ordering Strategy**:
- TDD order: Tests before implementation.
- Dependency order: Backend models and APIs before frontend components.
- Mark [P] for parallel execution (e.g., backend and frontend development can happen in parallel after contracts are defined).

**Estimated Output**: A detailed `tasks.md` file with 30-40 ordered tasks.

**IMPORTANT**: This phase is executed by the /tasks command, NOT by /plan

## Phase 3+: Future Implementation
*These phases are beyond the scope of the /plan command*

**Phase 3**: Task execution (/tasks command creates tasks.md)
**Phase 4**: Implementation (execute tasks.md following constitutional principles)
**Phase 5**: Validation (run tests, execute quickstart.md, performance validation)

## Complexity Tracking
*Fill ONLY if Constitution Check has violations that must be justified*

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| N/A       | N/A        | N/A                                 |


## Progress Tracking
*This checklist is updated during execution flow*

**Phase Status**:
- [x] Phase 0: Research complete (/plan command)
- [x] Phase 1: Design complete (/plan command)
- [x] Phase 2: Task planning complete (/plan command - describe approach only)
- [ ] Phase 3: Tasks generated (/tasks command)
- [ ] Phase 4: Implementation complete
- [ ] Phase 5: Validation passed

**Gate Status**:
- [x] Initial Constitution Check: PASS
- [x] Post-Design Constitution Check: PASS
- [x] All NEEDS CLARIFICATION resolved
- [x] Complexity deviations documented

---
*Based on Constitution v2.1.1 - See `/memory/constitution.md`*