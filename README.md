# Dodge Trainer

Practise Lightning Gun duels against a bot that strafes and shoots back. After a round, you can see exactly when a turn broke its beam or watch the duel back from the bot's point of view.

> **Early development.** The bots are still being tuned, so some movement patterns may beat them more easily than they should. If you find one, a round export (**E** on the results screen) helps us fix it.

[**Download Dodge Trainer for Windows**](https://github.com/advapi32/DodgeTrainer-Releases/releases/latest) · Windows 10 or 11, 64-bit

![Main menu with the mode, bot difficulty and round rules](screenshots/menu.png)

## Install

Download the `DodgeTrainer-Setup-x.y.z.exe` file from the latest release and run it. It installs for your Windows account without admin rights. If SmartScreen flags the unsigned installer, select **More info**, then **Run anyway**.

If you have Quake Live on Steam, Dodge Trainer uses the models, sounds and Thunderstruck map from your own copy. If the main menu says **Quake Live installation not found**, enter the path to the folder containing `baseq3/pak00.pk3` and click **Apply**. You can also play on the built-in Courtyard map with the stand-in model.

When a new version is out, the game asks on the main menu whether you want to update now. Choose **Update now** to download it and restart into the new version, or **Later** to keep playing. Until you install it, the **Updates** button next to the version stays highlighted. From there you can also download it and have it install when you quit.

## Playing a round

In **Duel**, you do the moving and aiming. The bot tries to dodge when your beam lands. Movement, LG fire rate and mouse sensitivity follow Quake Live, and physics runs at 125 Hz. The extra mid-air jump from x76-style servers is on by default. You can turn it off under **Settings > Movement physics**.

Choose **who can die** in the main menu. For a quick practice round with results straight away, pick **Nobody**.

| Who can die | How the round works |
|---|---|
| Both | A kill ends the round. If time runs out, remaining HP decides it. |
| Bot only | Your health refills at zero. Kill the bot to win. |
| You only | The bot's health refills at zero. The round ends if you die. |
| Nobody | Both players' health refills at zero. Play until the timer ends, then review the round. |

In either one-sided mode, damage dealt decides the round if time runs out. If you fall off the arena, the clock and scoring pause until you get back.

The HUD shows which bot you're facing under the round timer and the game version in the bottom-left corner, so a clip shows both.

![Lightning Gun duel on Thunderstruck](screenshots/duel.png)

In **Tracking**, the trainer strafes for you. You aim and fire while the bot moves around you.

![Tracking mode](screenshots/tracking.png)

### Choosing a bot

There are six difficulties, from **Very easy** to **GOD**, each with its own best rating. The bots' aim and dodging are tuned on real Quake Live demos and recorded rounds, and each preset is harder than the one below it against every kind of movement we measured.

The bots play off what you do:

- **Steady rhythm:** if you fall into a steady A/D rhythm, the bot can start anticipating your turns. When its aim falls behind, it makes a catch-up flick.
- **A/D spam:** stronger bots hold their crosshair on the middle of in-place spam instead of chasing every tap, so spamming costs you more the higher you go.
- **Mirroring:** if you mirror the bot's strafes and out-aim it, it notices and changes things up. It may turn early, step in or out, or hold its next strafe longer. Stronger bots notice sooner and break the mirror better; weaker ones mostly vary their timing a little. Its aim also follows you when you move with it.

The **custom bot editor** lets you change how quickly the bot reacts and turns, how far it leads its aim and how it times its own strafes. You can share a custom bot by copying its text code. Custom rounds are unrated.

![Custom bot editor](screenshots/bot-editor.png)

## Reading your results

**LG edge** is your accuracy minus the bot's. If you hit 41% and the bot hits 47%, your edge is −6 percentage points. **Dodge score** rates your movement out of 100. 50 means the bot hit you as often as it hits a human-like reference strafer, and the same movement scores about the same on every difficulty. Short rounds count for less, so one lucky round can't swing it far. The dodge score is still experimental. Those numbers sit alongside your round rating.

**Dodge habits** looks at how long you hold each strafe, when you turn after the beam lands and how regularly you change direction. If one habit stands out across recent rounds, **Focus next round** picks it out. For example, it can show how often the bot hit you once you held a strafe long enough for it to catch up.

![Round results with dodge habits and a focus for the next round](screenshots/results.png)

Press **Tab** for **Analyze**. The chart shows when the bot hit you during your strafes. Pick a marked turn on the timeline to see which keys you held and when the beam lost contact. Press **Space** to play that moment at quarter speed.

Press **V** for the 3D replay. Switch between your view and the bot's to see the same exchange from both sides. The replay shows both players' LG accuracy.

![Round analysis with the top-down replay and strafe timeline](screenshots/analysis.png)

From Analyze, press **D** for the **Full breakdown**, including beam breaks, time back on target and strafe timing. **Export as text** copies the round summary and tick-by-tick timeline to your clipboard.

![Full round breakdown](screenshots/breakdown.png)

## Settings

Open settings with **F1**.

- **Mouse and View** let you enter your Quake Live sensitivity, check your cm/360 and use Quake Live's 4:3 FOV convention. View also has player shadows and a separate menu FPS cap.
- **Crosshair and Lightning Gun** let you set the crosshair size, gap, outline and hit colour, then choose the beam width, colour and style. Beam styles include Quake Live, QuakeWorld and Team Arena.
- **Model** lets you pick an opponent model, colour the head, torso and legs separately, and preview the hitbox outline.
- **Arena** shows a live preview as you change the lighting, gamma and map colours. Pick a look from a published Quake Live config or adjust it yourself.
- **Audio** has hit sounds, including Quake Live's, and separate volume controls for the LG and voices.
- **HUD** includes a live readout of the bot's aim and your dodging.

![Arena lighting and colour settings](screenshots/settings.png)

## Default keys

| Key | In game |
|---|---|
| W A S D | Move |
| Space / Ctrl | Jump / crouch |
| Mouse 1 | Fire |
| Enter | Start from the menu |
| Esc | Open the menu or go back |
| F1 / F2 | Open settings / switch between Duel and Tracking |
| F11 | Toggle fullscreen |
| R | Restart the current round or play again from results |

| Key | Reviewing a round |
|---|---|
| Tab | Switch between Results and Analyze |
| V | Watch the 3D replay |
| E | Export the round as text |
| D | Open the full breakdown in Analyze |
| Left / Right arrow | Select the previous or next moment in Analyze |
| Space | Replay the selected moment |

## Uninstall

Choose **Uninstall Dodge Trainer** in the Windows Start menu, or find **Dodge Trainer** under **Apps** in Windows Settings and select **Uninstall**.
