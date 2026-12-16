# The Dining Philosophers Problem 🍝

A visual simulation of the classic **Dining Philosophers** concurrency problem, written in Java (Swing).

Philosophers sit around a table and alternate between thinking and eating. To eat, each philosopher needs the two forks next to them. Without coordination, they can all pick up one fork and wait forever (a **deadlock**).

## The Solution: a Waiter
This project solves the problem with a **Waiter** that limits how many philosophers may try to eat at the same time. Since not everyone can reach for forks at once, a deadlock can't happen.

## Features
- **Each philosopher runs in its own thread**
- **Live visualization:** a philosopher turns red while eating and green otherwise
- **Status panel** showing each philosopher's state (thinking, waiting for a fork, eating) and how many times they ate
- **Add / remove philosophers** (2 to 7) while the simulation is running, with the waiter adjusting automatically

## Concepts Demonstrated
- Multithreading
- Synchronization (`synchronized` methods)
- Deadlock prevention
- Shared resources

## Technologies
- Java 21
- Java Swing
- Maven

## Project Structure
| File | Responsibility |
|---|---|
| `Main.java` | Opens the simulation window |
| `MainPanel.java` | Draws the table, places philosophers and forks, add/remove buttons |
| `Philosof.java` | A philosopher: runs in its own thread, thinks, takes forks, eats |
| `Fork.java` | A shared fork that one philosopher can hold at a time |
| `Waiter.java` | Limits how many philosophers can eat at once (prevents deadlock) |
| `HudStatus.java` | Shows each philosopher's live status |

## How to Run
1. Clone the repository
2. Open it in IntelliJ IDEA (or any Java IDE) as a Maven project
3. Run `Main.java`
