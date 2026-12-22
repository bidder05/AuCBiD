# AuCBiD

A two-player online coin bidding game with two versions.

- bidder/     Bidder     (the original version)   - Render Root Directory: bidder
- auctioner/  Auctioner  (the purse version)      - Render Root Directory: auctioner

Rules in both versions
- The first player to win 11 tokens wins the game immediately.
- End message: "Victory" in light blue, "Defeat" in red ("Draw" stays gold).

Auctioner uses Bidder's screens and app files, with these differences:
- Rules: purse of 111, coins 1 to 10 reusable (auctioner/server.js)
- The Party's purse battery only updates when a round ends (so it can't reveal a hidden bid)
- If both players end with equal tokens and both purses are empty, the player who reached
  that number of tokens first wins
- "Purse Left" under Your Lobby, and a battery for the Party's purse
- Mirrored layout: lobbies on the right, big token and small tokens on the left

Each folder has its own package.json, so each one runs and deploys on its own.
Bidder has a test file: run "npm install" then "npm test" inside the bidder folder.
