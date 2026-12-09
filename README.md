# MicroGolf

An Android game in which two computer players race to sink a ball in a randomly chosen "jackpot" hole. Each player runs on its own background thread with its own `Looper` and `Handler`, and the players and the UI thread take turns by passing `Message` objects to each other.

Built as a university project in 2018 to practice Android multithreading.

## How the game works

- The course has **50 holes** (0–49), shown in a scrolling list and split into **5 groups of 10**.
- When you tap **Start Playing**, one hole is chosen at random as the jackpot, and two players start: **Player BLUE** (player 1) and **Player RED** (player 2).
- The players take turns, about two seconds apart. Each shot lands on a hole the shooter hasn't used yet, and the UI thread reports the result.

| Result | Meaning |
|---|---|
| **JACKPOT** | The shot landed in the jackpot hole. The shooter wins. |
| **NEAR MISS** | The shot landed in the jackpot hole's group. |
| **NEAR GROUP** | The shot landed in a group next to the jackpot group. |
| **BIG MISS** | The shot landed two or more groups away. |
| **CATASTROPHE** | The shot landed in a hole the other player had already used. The shooter loses. |

The game ends on a jackpot or a catastrophe. A dialog shows who won, and **Restart Game** or **Reset Game** starts a new round.

### Player strategies

After each shot, the shooter's thread receives the result of that shot and narrows its next shot. The two players narrow in different ways:

| Result of last shot | Player BLUE's next shot | Player RED's next shot |
|---|---|---|
| NEAR MISS | Within 2 holes of the jackpot | Within 5 holes of the jackpot |
| NEAR GROUP | Inside the jackpot group | The jackpot group and its two neighbors |
| BIG MISS | The jackpot group and its two neighbors | Inside the jackpot group |

## How the threads work together

```
           UI thread (uiHandler)
          ▲     │           │     ▲
  shot +  │     │ result    │     │  shot +
  hole no.│     ▼           ▼     │  hole no.
   Player 1 thread         Player 2 thread
   Looper + player1Handler  Looper + player2Handler
```

1. `MainActivity` starts two threads, `Player1` and `Player2`. Each calls `Looper.prepare()`, creates its own `Handler`, takes a first shot and then calls `Looper.loop()` to wait for messages.
2. A shot is sent to the UI thread's `uiHandler` as a `Message`. `what` is the result, `arg1` is the player and `arg2` is the hole.
3. `uiHandler` updates the hole list and the player's shot log, checks for a catastrophe and, if the game isn't over, sends a `KNOW_SHOT` message back to the shooter's handler with the result.
4. The player's handler uses that result to pick a narrower range and shoots again.

## Code

| File | What it does |
|---|---|
| `app/src/main/java/.../MainActivity.java` | Game setup, the UI handler, the two player threads and the shot logic |
| `app/src/main/java/.../Hole.java` | Model for one hole (its number and the image it shows) |
| `app/src/main/java/.../HoleAdapter.java` | Adapter that draws the holes in the list |
| `app/src/main/res/layout/` | Main screen, list item and outcome dialog layouts |
| `app/src/main/res/drawable/` | Images for holes, the ball, the jackpot and each player |

## Building and running

The project was written for the Android tools of 2018:

- Android Gradle plugin 3.0.1, Gradle 4.1
- `compileSdkVersion` and `targetSdkVersion` 26, `minSdkVersion` 25 (Android 7.1)
- Android Support Library 26.1.0 (`appcompat-v7`, `recyclerview-v7`, `constraint-layout`)

To run it, open the project in Android Studio and run the `app` configuration on a device or emulator with Android 7.1 or later. Newer versions of Android Studio will offer to upgrade the Gradle plugin and may ask you to migrate from the Support Library to AndroidX.
