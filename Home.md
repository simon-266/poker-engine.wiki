Welcome to the **Poker Engine** Wiki!
This library provides a robust, event-driven engine for running Texas Hold'em Poker games in Java. It is designed to be backend-agnostic, meaning it can be plugged into CLI applications, web servers (like Spring Boot), or desktop applications.

## Features
* **Full Texas Hold'em Logic**: Supports all phases: Pre-flop, Flop, Turn, River, and Showdown.
* **High-Performance Hand Evaluation**: Uses an optimized variant of the "Cactus Kev" algorithm for fast hand strength determination.
* **Complex Pot Calculation**: Correctly handles main pots and side pots in multi-way all-in scenarios.
* **Time Bank**: Configurable turn timeouts with auto-fold/check functionality.
* **Rake System**: Pluggable strategies for house commission (Rake).
* **Event-Driven**: Modular approach for logging and UI updates via `GameEventListener`.

## Prerequisites
* **Java**: Version 17 or higher
* **Maven**: Version 3.6 or higher

To build the project locally, simply run:
```bash
mvn clean install