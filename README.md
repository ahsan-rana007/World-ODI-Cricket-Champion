# World ODI Cricket Champion

▶️ **[Play the WebGL demo](https://ahsan-rana007.github.io/World-ODI-Cricket-Champion/)**

A full-featured 3D cricket game built in Unity, covering batting, bowling and fielding with scorecards, achievements and multiple match formats. It includes World Cup/league fixtures, an arcade super-over mode, and multiplayer-related systems alongside the single-player game.

## Gameplay / Features

- Batting and bowling controls with AI fielding setups (`BattingControls`, `BowlingControls`, `AIFieldingSetupManager`)
- Match flow with coin toss, after-over summaries, batting/bowling scorecards and boundary animations
- Modes and competitions including World Cup league fixtures, arcade mode and super-over challenges
- Achievements, XP milestones, coins, kits and check-in rewards
- Team and player data with selection screens, replays and camera effects
- Splash, preloader, main-menu and ground scenes; ads via AdMob/Unity Ads with Easy Mobile services

## Tech Stack

- Unity 2022.3.11f1
- C#
- TextMesh Pro, uGUI, Unity Ads, AI Navigation
- Google Mobile Ads (AdMob), Firebase, Easy Mobile

## Project Structure

- `Assets/Scripts — the bulk of the game code (match, UI, achievements, multiplayer)`
- `Assets/Scene — Splash, Preloader, MainMenu and Ground scenes`
- `Assets/Texture2D, Assets/Mesh, Assets/Material, Assets/AnimationClip — art and animation assets`
- `Assets/Resources — runtime-loaded data and prefabs`

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/ahsan-rana007/World-ODI-Cricket-Champion.git
   ```
2. Open the project folder in Unity Hub with the editor version listed above.
3. Open `Assets/Scene/Splash.unity` (the first scene in Build Settings) and press Play.
4. For an Android build, switch the platform in Build Settings and configure your own signing keystore (keystores are not included in this repo).

## Notes

- AdMob/Unity Ads/Google IDs are replaced with placeholders — add your own before publishing.
- One Firebase desktop library (`Assets/Firebase/Plugins/x86_64/FirebaseCppApp-9_1_0.bundle`, about 132 MB) is not in this repo because it exceeds GitHub's 100 MB per-file limit; restore it from the Firebase Unity SDK if you need desktop Firebase support.
- No signing keystore is included.
