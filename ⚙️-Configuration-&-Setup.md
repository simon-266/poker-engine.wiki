The engine is highly configurable via the `PokerGameConfiguration` class using a Builder pattern.

## Initialization Example

```java
// Configure the game
PokerGameConfiguration config = new PokerGameConfiguration.Builder()
    .smallBlind(10)
    .bigBlind(20)
    .maxPlayers(10)
    .actionTimeoutMs(15000) // 15 seconds time bank
    .rakeStrategy(new PercentageRakeStrategy(0.05, 60)) // 5% rake, capped at 3 BB (60 chips)
    .bettingRuleStrategy(new NoLimitBettingStrategy())
    .build();

// Initialize the engine
PokerGame game = new PokerGame(config);

// Register custom player classes (must extend Player)
game.join(new MyPlayer("p1", "Alice", 1000));
game.join(new MyPlayer("p2", "Bob", 1000));

// Start the first hand
game.startHand();
```

## Performing Actions

Actions are triggered using the `performAction` method:

```java
// Checking or Folding requires an amount of 0
game.performAction("p1", ActionType.CHECK, 0);

// Calling (matching the current bet)
game.performAction("p1", ActionType.CALL, 0);

// Raising. IMPORTANT: The amount is the TOTAL bet you want to establish.
// For example, if the highest bet is 20 and you want to raise to 50, you pass 50.
game.performAction("p1", ActionType.RAISE, 50);
```

*Note on Timeouts:* If `actionTimeoutMs` is configured, your backend application must periodically call `game.checkTimeouts()` (e.g., every second) to enforce the time limits (which will automatically force a Fold or Check).