The event system (Observer Pattern) is a core component for modular integration, such as UI updates via WebSockets or tamper-proof transaction logging in a database.

Implement the `GameEventListener` interface and add it to the game instance.

## Important Hooks

* `onRoundStarted(String roundName)`: Called as soon as the Pre-Flop, Flop, Turn, or River begins.
* `onPlayerAction(...)`: Crucial for transaction logs. Provides the player, the action type, and the chip balance before and after the action.
* `onGameStateChanged(GameState gameState)`: Ideal for pushing the state to WebSocket clients via `GameStateDTO.from()`.
* `onHandEnded(List<Player> winners, Map<String, Integer> payoutMap)`: Provides the winners and their respective payout amounts at the end of a hand.

## Example

```java
game.addListener(new GameEventListener() {
    @Override
    public void onPlayerAction(Player p, ActionType type, int amount, int before, int after) {
         System.out.println(p.getName() + " executed " + type + " for " + amount);
    }
    // ... implement other methods ...
});
```