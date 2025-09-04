# Feature Specification: Application Specification from spec.yaml

**Feature Branch**: `001-spec-yaml`  
**Created**: 2025-09-04
**Status**: Draft  
**Input**: User description: "@spec.yaml これがアプリの仕様です"

## Execution Flow (main)
```
1. Parse user description from Input
   → If empty: ERROR "No feature description provided"
2. Extract key concepts from description
   → Identify: actors, actions, data, constraints
3. For each unclear aspect:
   → Mark with [NEEDS CLARIFICATION: specific question]
4. Fill User Scenarios & Testing section
   → If no clear user flow: ERROR "Cannot determine user scenarios"
5. Generate Functional Requirements
   → Each requirement must be testable
   → Mark ambiguous requirements
6. Identify Key Entities (if data involved)
7. Run Review Checklist
   → If any [NEEDS CLARIFICATION]: WARN "Spec has uncertainties"
   → If implementation details found: ERROR "Remove tech details"
8. Return: SUCCESS (spec ready for planning)
```

---

## ⚡ Quick Guidelines
- ✅ Focus on WHAT users need and WHY
- ❌ Avoid HOW to implement (no tech stack, APIs, code structure)
- 👥 Written for business stakeholders, not developers

### Section Requirements
- **Mandatory sections**: Must be completed for every feature
- **Optional sections**: Include only when relevant to the feature
- When a section doesn't apply, remove it entirely (don't leave as "N/A")

### For AI Generation
When creating this spec from a user prompt:
1. **Mark all ambiguities**: Use [NEEDS CLARIFICATION: specific question] for any assumption you'd need to make
2. **Don't guess**: If the prompt doesn't specify something (e.g., "login system" without auth method), mark it
3. **Think like a tester**: Every vague requirement should fail the "testable and unambiguous" checklist item
4. **Common underspecified areas**:
   - User types and permissions
   - Data retention/deletion policies  
   - Performance targets and scale
   - Error handling behaviors
   - Integration requirements
   - Security/compliance needs

---

## User Scenarios & Testing *(mandatory)*

### Primary User Story
The application, "Cost Crunch," is a real-time price guessing game. A "Host" user on an iOS device initiates a game round, inputs a secret price, and displays a QR code for "Player" users to join via a web browser. Players submit their price guess once. The host controls the game flow, including starting and ending the round, and revealing the results. The winner is the player whose guess is closest to the secret price without exceeding it. All game data on the server is temporary and deleted after each round; only the host's device retains a history of game results.

### Acceptance Scenarios
1. **Given** a Host has created a new game room on their iOS device, **When** they present the QR code to Players, **Then** Players should be able to scan it and access the web-based guessing page.
2. **Given** a Player has accessed the guessing page, **When** they enter their nickname and a price guess and submit the form, **Then** they should see a confirmation screen indicating their guess has been received.
3. **Given** the Host has started the countdown timer, **When** the timer expires or the host manually locks the game, **Then** the system should stop accepting new guesses.
4. **Given** the game is locked, **When** the Host reveals the results, **Then** the Host's screen should display a ranked list of all players, their guesses, and declare the winner based on the "Price is Right" rule (closest without going over).
5. **Given** a round has finished, **When** the server processes the results, **Then** all temporary player and guess data for that round must be purged from server storage.
6. **Given** a round has finished, **When** the host views their app, **Then** they should see the results of the completed round saved in their local history.

### Edge Cases
- What happens when all players guess an amount higher than the secret price? (Expected: "No winner" is declared for the round).
- How does the system handle two players guessing the same amount? (Expected: The player who submitted their guess first wins the tie).
- How does the system prevent a player from submitting multiple guesses? (Expected: The system accepts only the first guess from a given player ID).
- What happens if a player tries to join a room that is already locked or has finished? (Expected: The player is shown a message indicating the room is closed).

## Requirements *(mandatory)*

### Functional Requirements
- **FR-001**: The system MUST allow a Host user on iOS to create and manage a game room.
- **FR-002**: The system MUST generate a unique QR code and an optional PIN for each game room to allow players to join.
- **FR-003**: The Host MUST be able to input a secret price ("target amount") that is kept hidden from players and the server.
- **FR-004**: Player users on a web client MUST be able to join a game room using a QR code, link, or PIN.
- **FR-005**: Players MUST be able to submit a single price guess, which is sent to the server.
- **FR-006**: The system MUST determine the winner based on the guess that is closest to, but not greater than, the secret price.
- **FR-007**: The system MUST handle ties by declaring the player who submitted their guess first as the winner.
- **FR-008**: The server MUST permanently delete all guess and player data for a room after the round's results have been calculated and sent to the host.
- **FR-009**: The Host's iOS application MUST persist a history of past game results locally on the device.
- **FR-010**: The system MUST use Cloudflare Turnstile to protect player-facing forms from bot abuse.
- **FR-011**: The system MUST NOT store any personally identifiable information (PII) other than a player's chosen nickname.
- **FR-012**: Communication between the host and server MUST use WebSockets for real-time updates, while player communication is limited to a single HTTP POST.

### Key Entities *(include if feature involves data)*
- **Room**: Represents a single game session. Contains status (lobby, collecting, locked, finished), a PIN, and timing information.
- **Player**: Represents a participant in a room. Has a unique ID within the room and a nickname.
- **Guess**: Represents a player's submitted price guess. Contains the guessed amount, the player's ID, and a timestamp.
- **Result**: Represents the outcome of a round, containing a ranked list of all guesses and the declared winner.

---

## Review & Acceptance Checklist
*GATE: Automated checks run during main() execution*

### Content Quality
- [ ] No implementation details (languages, frameworks, APIs)
- [ ] Focused on user value and business needs
- [ ] Written for non-technical stakeholders
- [ ] All mandatory sections completed

### Requirement Completeness
- [ ] No [NEEDS CLARIFICATION] markers remain
- [ ] Requirements are testable and unambiguous  
- [ ] Success criteria are measurable
- [ ] Scope is clearly bounded
- [ ] Dependencies and assumptions identified

---

## Execution Status
*Updated by main() during processing*

- [ ] User description parsed
- [ ] Key concepts extracted
- [ ] Ambiguities marked
- [ ] User scenarios defined
- [ ] Requirements generated
- [ ] Entities identified
- [ ] Review checklist passed

---