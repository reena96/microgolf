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

```mermaid
sequenceDiagram
    participant UI as UI thread
    participant P1 as Player BLUE thread
    participant P2 as Player RED thread

    Note over UI: Start Playing picks the jackpot and starts both threads
    P1->>UI: Shot with result, player and hole
    P2->>UI: Shot with result, player and hole

    loop Until JACKPOT or CATASTROPHE
        Note over UI: Update holes and shot log, check for CATASTROPHE
        UI->>P1: KNOW_SHOT with last result
        Note over P1: Narrow range and wait 2 s
        P1->>UI: Next shot
        UI->>P2: KNOW_SHOT with last result
        Note over P2: Narrow range and wait 2 s
        P2->>UI: Next shot
    end

    Note over UI: Show outcome dialog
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

### Requirements

The project was written for the Android tools of 2018:

- Android Gradle plugin 3.0.1, Gradle 4.1 (the Gradle wrapper downloads it for you)
- JDK 8 (Gradle 4.1 doesn't run on newer JDKs)
- `compileSdkVersion` and `targetSdkVersion` 26, `minSdkVersion` 25 (Android 7.1)
- Android Support Library 26.1.0 (`appcompat-v7`, `recyclerview-v7`, `constraint-layout`)

### Run in Android Studio

1. Clone the repo:
   ```bash
   git clone https://github.com/reena96/microgolf.git
   ```
2. Delete `local.properties`. It points to the Android SDK on the original developer's machine, and Android Studio creates a new one for yours.
3. In Android Studio, choose **File → Open** and select the `microgolf` folder.
4. Let Gradle sync finish. If Android Studio offers to upgrade the Android Gradle plugin, you can accept. Newer versions may also ask you to migrate from the Support Library to AndroidX.
5. Install **Android SDK Platform 26** if Android Studio asks for it (**Tools → SDK Manager**).
6. Start an emulator running Android 7.1 (API 25) or later (**Tools → Device Manager**), or connect an Android device with USB debugging turned on.
7. Select the `app` run configuration and click **Run ▶**.

### Run from the command line

With `ANDROID_HOME` set to your Android SDK and `JAVA_HOME` set to a JDK 8:

```bash
cd microgolf
rm local.properties
./gradlew assembleDebug      # builds app/build/outputs/apk/debug/app-debug.apk
./gradlew installDebug       # installs it on the running emulator or connected device
```

Then open **MicroGolf** on the device.

### Playing

1. Tap **Start Playing**. The jackpot hole lights up, and the two players start shooting.
2. Watch each player's shots and results appear under **Player BLUE** and **Player RED**.
3. When someone wins, a dialog shows the result. Tap **OK** to look at the final board, then **Reset Game**, or tap **Restart Game** to play again right away.

### If the build fails

- **"Could not resolve" errors for jcenter:** JCenter has been read-only since 2021. In both `build.gradle` files, add `mavenCentral()` above `jcenter()` under `repositories`.
- **"Unsupported class file major version" or similar:** Gradle is running on a JDK newer than 8. Point `JAVA_HOME` (or **Settings → Build Tools → Gradle → Gradle JDK** in Android Studio) to a JDK 8.
