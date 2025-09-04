# Research & Decisions for Cost Crunch

This document summarizes the key technology and architecture decisions for the Cost Crunch application, as derived from the `spec.yaml` file.

## Frontend

- **iOS Host Application**: A native iOS application will be built using **Flutter**. This allows for a rich user interface and access to native device capabilities.
- **Web Player Client**: The player-facing interface will be a web application built with **Vite**. The choice of framework (React, Vue, Svelte) is flexible, but Vite provides a fast and modern development experience.

## Backend

- **Serverless Runtime**: The backend will be deployed on **Cloudflare Workers**, a serverless platform that runs JavaScript and WebAssembly at the edge. This provides low-latency responses for a global audience.
- **Real-time Coordination**: **Cloudflare Durable Objects** will be used to manage the state of each game room. A Durable Object provides a single-threaded, strongly consistent storage and execution environment for a given room, making it ideal for coordinating real-time events like guesses and game state changes.

## Communication

- **Host to Server**: Communication between the iOS host application and the backend will be handled via **WebSockets**. This allows for a persistent, low-latency connection for real-time updates on game progress.
- **Player to Server**: Players will interact with the backend via a simple **HTTP POST** request to submit their guess. This stateless approach is simple, scalable, and sufficient for the player's needs.

## Data Storage

- **Server-side**: The server will not use a traditional, persistent database. All game data is temporary and stored in a Durable Object's in-memory and temporary storage. This data is purged at the end of each round to ensure player privacy and minimize data management overhead.
- **Client-side**: The iOS host application will be responsible for persisting game history. **CoreData, SQLite, or a simple file-based approach** will be used to store the results of past games on the host's device.

## Security

- **Bot Protection**: **Cloudflare Turnstile** will be used on the player-facing web forms to prevent automated abuse.
- **Authentication/Authorization**: The host will use a dedicated token for administrative actions. Players will use a short-lived join token (from the QR code) or a PIN to be authorized to submit a guess for a specific room.
