# FishhHHH Adventures (Cognitive Math Game)

> **Version:** 1.0 (2026)  
> **Platform:** Java & Greenfoot IDE (Desktop / Greenfoot Web)  
> **Target Audience:** Primary School Students – Grades 1 to 3 (Ages 6–9)

---

## Purpose & Short Description

**FishhHHH Adventures** is an interactive 2D educational arcade-shooter game built with Java and Greenfoot using a **Cognitive Science** approach for primary school students in Grades 1 to 3 (ages 6–9). 

Designed to help children practice basic addition and subtraction without feeling bored, the game combines underwater pixel-art visuals, immediate audio-visual feedback, and real-time keyboard reflexes. Players control a Koi fish that shoots math-question coins by typing answers directly on the keyboard, strengthening working memory, cognitive load management, quick decision-making, and arithmetic automaticity.

---

## Key Features

- **3 Difficulty Levels:**
  - **Easy (`MyWorld(3)`):** Addition with numbers `1–3` (Bronze Coins).
  - **Medium (`MyWorld(5)`):** Addition with numbers `1–5` (Silver Coins).
  - **Hard (`MyWorld(10)`):** Addition and non-negative subtraction with numbers `1–10` (Gold Coins).
- **Cognitive Science Integration:**
  - *Cognitive Scaffolding:* First 3–4 questions use a warm-up number range to build early confidence.
  - *Cognitive Load Management:* Maximum 3 coins on 3 separated vertical lanes (`jalurY`) with a unique-answer guard so coins never overlap or have duplicate answers.
  - *Dynamic Pacing & Anti-Death Spiral:* Coin speed increases every 4 consecutive correct answers, while missing a coin slows down spawn pacing temporarily so players can recover.
- **Real-Time Keyboard Input (No Enter Required):** Instant shooting upon typing matching 1-digit or 2-digit answers.
- **Gamification & Character Evolution:**
  - Start with **3 Hearts** (earn **+1 Heart** up to 5 Hearts for every 5 consecutive correct answers).
  - Fish evolves dynamically as score rises: **Koi** → **Swordfish** (Score `20`) → **Shark** (Score `50`).
  - Tracks current score and **Session Best Score** on the Game Over dialog (`GameOverDB`).
- **Interactive UI & Audio Settings:** Custom `InteractiveButton` hover/click animations, in-game tutorial (`TutorialDialog`), safe Pause/Resume (`PauseDialogBox`) that preserves coin positions, and separate BGM & SFX volume sliders (`SettingsWorld`).

---

## How to Start This Project

### Option 1: Run Locally via Greenfoot IDE
1. Ensure **Greenfoot** (with Java JDK bundled) is installed on your computer.
2. Clone or download this repository:
   ```bash
   git clone <your-github-repo-url>
   ```
3. Open the project folder (`FlyHigh`) and double-click `project.greenfoot` to launch it in **Greenfoot IDE**.
4. Click the **Compile** button (if needed), then press **Run** to start from `MenuWorld`.

### Option 2: Play via Greenfoot Web
- Open the published scenario link: `<your-greenfoot-web-scenario-link>`

---

## User Instructions

1. Launch the game and click the **Start** button on the main menu (or click the **Settings** icon to adjust BGM and SFX volumes).
2. Choose your desired difficulty level (**Easy**, **Medium**, or **Hard**) using the mouse.
3. Read the brief tutorial dialog at the start of the game, then close/continue to begin.
4. Look at the math equations on incoming coins and **type the numeric answer directly on your PC keyboard (`0–9`)**—no need to press `Enter`.
5. Maintain consecutive accurate answers to earn **bonus Hearts** (every 5x combo) and evolve your fish into a **Swordfish** (20 pts) and **Shark** (50 pts). Avoid wrong answers or letting coins pass the left boundary!
6. Click the **Pause (`||`)** button in the top-left corner anytime to pause or return to the Main Menu.

---

## Project Structure

```text
FlyHigh/
├── project.greenfoot           # Greenfoot project configuration
├── images/                     # Pixel-art sprites (fish, coins, UI buttons, backgrounds)
├── sounds/                     # BGM and SFX audio files
├── MenuWorld.java              # Main menu screen & level selection transition
├── SettingsWorld.java          # Independent BGM & SFX volume configuration screen
├── MyWorld.java                # Core gameplay controller (spawner, input, score, lives, pause, game over)
│
├── Koi.java                    # Player fish (swimming, auto-align Y, shooting, evolution, ghost animation)
├── CoinSoal.java               # Math question coin generator, movement & 11-frame shatter animation
├── Meteor.java                 # Projectile fired at matching CoinSoal with collision detection
├── Heart.java                  # Life indicator HUD actor
├── Bubble.java                 # Underwater bubble particle effect
├── ScrollingBackground.java    # Looping underwater background actor
├── FloatingMessage.java        # Feedback popup text ("WRONG ANSWER!", "COIN PASSED!")
│
├── InteractiveButton.java      # Parent button class (hover/click scale & SFX)
├── StartButton.java            # Opens level selection panel
├── SettingsButton.java         # Navigates to SettingsWorld
├── BackButton.java             # Navigates back to MenuWorld
├── BtnEasy.java                # Launches MyWorld(3)
├── BtnMedium.java              # Launches MyWorld(5)
├── BtnHard.java                # Launches MyWorld(10)
├── BtnPause.java               # Pauses active gameplay
├── BtnBackPause.java           # Resumes paused gameplay
├── BtnMainMenu.java            # Returns to MenuWorld from Pause / Game Over
│
├── Box.java                    # UI container panel
├── LevelBox.java               # Level selection frame
├── ScoreBox.java               # Score display frame
├── title.java                  # Game title graphic
├── SettingsWord.java           # Settings header graphic
├── MusicIcon.java              # Music volume icon
├── VolumeIcon.java             # SFX volume icon
├── SliderBar.java              # Volume slider track
├── VolumeSlider.java           # Interactive volume slider knob
├── TeksUI.java                 # Custom outlined text renderer actor
├── TutorialOverlay.java        # Dimmed background overlay for tutorial
├── TutorialDialog.java         # Initial gameplay tutorial dialog
├── PauseOverlay.java           # Dimmed overlay for pause/game over
├── PauseDialogBox.java         # Pause menu dialog
├── GameOverDB.java             # Game Over score & best score dialog
├── TestFont.java               # Unused experimental font test class
│
├── CoinType.java               # Enum (GOLD, SILVER, BRONZE)
├── Music.java                  # Static BGM audio controller
├── SetVolume.java              # Static BGM volume state
├── SFX.java                    # Static SFX audio controller
└── SetSFXVolume.java           # Static SFX volume state
```

---

## Authors (Kelompok 2 – Informatika UKRIDA)

- **Dela Elsa Ehaoni Zalukhu (412025032)** — *Team Leader, Game Designer & Lead Gameplay Developer*
- **Justin Shu (412025019)** — *Asset & UI Designer, Game Developer*
- **Kiara Junaedy (412025012)** — *Project Documentation, Logbook & Report Writer*

---

## References & Credits

- **Game Inspirations:** Math training mechanics inspired by *Matix* (Play Store) and side-scrolling obstacle flow inspired by *Flappy Bird*, modified with custom cognitive algorithms and underwater pixel-art design.
- **Visual Assets:** ~95% custom-designed by Justin Shu.
- **Audio Assets (BGM & SFX):** Sourced from YouTube *(add specific track/video credits here)*.
- **Development Assistance:** Built with Java & Greenfoot IDE; Google Gemini (Notebook) was used selectively for targeted brainstorming, logic debugging, and documentation assistance.
