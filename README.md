# Dodge Trainer

A Lightning Gun duel trainer for Quake Live players. You fight a bot that strafes, dodges your beam like a real player and shoots back. After each round you can see when you broke its beam, when it broke yours, and how predictable your strafing was.

Movement and jumping, tick rate (125 Hz), LG fire rate and mouse sensitivity match Quake Live, plus the mid-air double jump from x76-style servers.

![Main menu](screenshots/menu.png)

## Download

**[Download the latest installer](https://github.com/advapi32/DodgeTrainer-Releases/releases/latest)**, then run `DodgeTrainer-Setup-x.y.z.exe`.

- Windows 10 or 11, 64-bit.
- Installs for your user only, no admin rights needed.
- Updates itself: the **Updates** button on the start menu checks for new versions and installs them when you quit.
- Windows may show a SmartScreen warning because the installer isn't code-signed. Click **More info → Run anyway**.

### Quake Live (recommended)

If you own Quake Live on Steam, the trainer reads the player models, sounds and the Thunderstruck map from your install. Nothing from Quake Live is included in the download. Without it you get the built-in Courtyard arena and a stand-in model.

If Quake Live is installed somewhere Steam doesn't know about, set the `QUAKE_LIVE_DIR` environment variable to its folder.

## Modes

### Duel

You move and aim; the bot strafes, dodges when your beam lands and shoots back. Pick who can die:

| | |
|---|---|
| **Both** | A run of rounds. Each one ends on a kill or the time limit. |
| **Bot only** | You refill at 0 HP; rounds end when the bot dies. |
| **You only** | The bot refills at 0 HP; rounds end when you die. |
| **Nobody** | Timed rounds. Results after every round. |

If you fall off the arena, the round pauses until you're back: nobody can hit, and it doesn't count.

![Duel on Thunderstruck](screenshots/duel.png)

### Tracking

Auto-movement strafes for you and you only aim.

![Tracking mode](screenshots/tracking.png)

### Bots

Six presets from **Very easy** to **GOD**. They react like human players; the harder ones aim and dodge better. Your best rating is kept for each one. The **custom bot editor** sets reaction time, turn speed, prediction, dodge timing, strafe rhythm and more. Bots can be exported and imported as a text code. Custom bots are unrated.

![Custom bot editor](screenshots/bot-editor.png)

## After each round

**Results** give you a rating, your LG edge (your accuracy minus the bot's), a 0–100 dodge score for that bot (with a ± margin that narrows the more shots it fired), and a suggestion for the next round.

![Round results](screenshots/results.png)

**Analyze** (Tab) opens a top-down replay, an accuracy graph and a strafe timeline. You can step through key moments (clean reversals, beam breaks) and replay them at ¼ speed.

![Analysis](screenshots/analysis.png)

**Full breakdown** (D) lists every number: beam breaks, time to get back on target, strafe rhythm, reaction times. **Export as text** copies the whole round, including a tick-by-tick timeline.

![Full breakdown](screenshots/breakdown.png)

## Settings

- **Mouse and view**: Quake Live sensitivity with a cm/360 readout, FOV in Quake Live's 4:3 convention, Quake Live player shadows.
- **Crosshair**: styles, size, gap, outline, colour, change colour while hitting.
- **Lightning gun**: Quake Live, QuakeWorld and Team Arena beam styles, beam colours and width.
- **Audio**: Quake Live hit sounds (and a dozen others), LG and voice volumes.
- **Enemy model**: model, bright colours per body part, hitbox outline (also shown in the live preview).
- **Arena**: lightmaps, vertex lighting or fullbright, overbright, gamma, sky colour and one-click looks taken from published Quake Live configs.

![Arena settings](screenshots/settings.png)

## Keys

| Key | Action |
|---|---|
| W A S D | Move |
| Space | Jump |
| Ctrl | Crouch |
| Mouse 1 | Fire |
| Enter | Start |
| Esc | Menu / back |
| F1 | Settings |
| F2 | Switch Duel / Tracking |
| F11 | Fullscreen |
| R | Restart the round |
| Tab | Results ↔ analysis |
| D | Full breakdown (in analysis) |
| Space | Replay the selected moment |
| ← / → | Previous / next moment |

## Uninstall

Windows **Settings → Apps → Installed apps → Dodge Trainer → Uninstall**, or *Uninstall Dodge Trainer* in the Start menu.
