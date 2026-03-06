The engine includes a fully playable console client. This is excellent for manual testing and demonstrating the engine's capabilities (including automated bot players).

## Running the Client
Use the Maven Exec Plugin to start the CLI:
```bash
mvn test-compile exec:java -Dexec.classpathScope=test -Dexec.mainClass="de.simonaltschaeffl.poker.client.ConsoleClient"
```

## Available In-Game Commands

When it is your turn, you can use the following commands:

| Command | Description |
| :--- | :--- |
| `call` | Match the current highest bet. |
| `check` | Pass the action (only possible if no bet has been made in the current round). |
| `fold` | Forfeit the hand. |
| `raise <amount>` | Raise the bet to `amount`. *(Note: This is the total amount, not the raise difference!)* |
| `allin` | Bet all your remaining chips. |
| `state` | (Debug) Display the current status and hole cards of all players. |
| `quit` | Exit the application. |