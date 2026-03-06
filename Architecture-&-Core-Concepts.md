# 🏗️ Architecture & Core Concepts

The engine is built around a central `GameState` class, which is managed by the `PokerGame` controller.

## Key Entities

* **`PokerGame`**: The main entry point. This is where you add players, start rounds, and execute actions.
* **`GameState`**: Holds the current state of the game, including the player list, community cards (board), and the pot.
* **`Player`**: An abstract base class. It stores data like ID, name, chips, hole cards, and the current status (e.g., ACTIVE, FOLDED). You need to extend this class to map your own players (e.g., from a database).
* **Actions (`ActionType`)**: Defines the possible moves: `FOLD`, `CHECK`, `CALL`, `RAISE`, and `ALL_IN` (as well as system-internal blinds).

## Game Flow

1. **Start Hand**: Blinds (Small/Big) are posted automatically and hole cards are dealt.
2. **Betting Round**: The engine waits for `performAction`. The player makes their move, and the chip stack and pot are validated and updated.
3. **Phase Transition**: Once all active players have matched the highest bet, the game automatically advances to the next phase (Flop, Turn, River) and new community cards are dealt.
4. **Showdown**: After the River (or if all but one player have folded), hands are compared and the pot is distributed.