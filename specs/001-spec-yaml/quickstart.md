# Quickstart Guide: Cost Crunch

This guide provides a high-level overview of the user flows for both Hosts and Players in the Cost Crunch application.

## Host Flow (iOS Application)

1.  **Create Game**: The host starts the process on their iOS device by creating a new game.
2.  **Set Price**: The host inputs the secret target price for the round. This price is stored locally and is not sent to the server.
3.  **Start Lobby**: The host creates a new game room via an API call. The server returns a `roomId`, `pin`, `joinUrl`, and `joinToken`.
4.  **Display QR/PIN**: The host's screen displays the QR code (containing the `joinUrl`) and the PIN code for players to join.
5.  **Start Round**: The host starts the round, which initiates a countdown timer on the server.
6.  **Monitor Progress**: The host's screen shows the number of players who have joined and submitted their guesses.
7.  **Lock Round**: The host can manually lock the round at any time, or the round will automatically lock when the timer expires.
8.  **View Results**: Once the round is locked, the server calculates the results and sends them to the host. The host's screen displays the final ranking of all players.
9.  **Save History**: The results of the round are saved to the host's local device for future reference.

## Player Flow (Web Application)

1.  **Join Game**: A player joins the game by either:
    *   Scanning the QR code presented by the host.
    *   Following a shared link.
    *   Manually entering the PIN code on the game's website.
2.  **Enter Nickname**: The player enters a nickname for the current game.
3.  **Submit Guess**: The player inputs their price guess and submits it. This is a single HTTP POST request to the server.
4.  **Confirmation**: The player sees a confirmation screen indicating that their guess has been successfully submitted.
5.  **Wait for Results**: The player's journey ends here. The results of the game are only displayed on the host's device.
