# Cost Crunch Data Models

This document defines the core data entities for the Cost Crunch application, based on the `spec.yaml`.

## Room Meta

Represents the metadata for a single game room.

-   `roomId` (string): A unique identifier for the room.
-   `status` (string): The current status of the room. Can be one of: `lobby`, `collecting`, `locked`, `finished`.
-   `pin` (string): A short code for players to join manually.
-   `deadlineAt` (number): A timestamp indicating when the guessing period ends.
-   `createdAt` (number): A timestamp indicating when the room was created.

## Player

Represents a participant in a game room.

-   `playerId` (string): A unique identifier for the player within the room.
-   `nickname` (string): The player's chosen display name.
-   `joinedAt` (number): A timestamp indicating when the player joined.

## Guess

Represents a player's guess.

-   `playerId` (string): The ID of the player who made the guess.
-   `nickname` (string): The nickname of the player at the time of the guess.
-   `amount` (number): The guessed amount.
-   `createdAt` (number): A timestamp indicating when the guess was made.
-   `locked` (boolean): A flag indicating if the guess is locked and cannot be changed.

## Result

Represents the results of a game round.

-   `ranking_item` (object): An object representing a single player's result in the ranking.
    -   `playerId` (string): The player's ID.
    -   `nickname` (string): The player's nickname.
    -   `amount` (number): The player's guess.
    -   `diff` (number): The difference between the guess and the target amount.
    -   `overflow` (boolean): A flag indicating if the guess was over the target amount.
    -   `place` (number): The player's rank.
