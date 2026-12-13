# Dodge Trainer

Practice Lightning Gun duels against a bot that strafes and shoots back. After a round, see when a turn broke its beam, or watch the duel again from the bot's point of view.

> **Early development.** The bots are still being tuned, so some movement patterns may beat them more easily than they should. If you find one, a round export (**E** on the results screen) helps us fix it.

[**Download Dodge Trainer for Windows**](https://github.com/advapi32/DodgeTrainer-Releases/releases/latest) · Windows 10 or 11, 64-bit

![Main menu with the mode, bot difficulty and round rules](screenshots/menu.png)

## Install

Download the `DodgeTrainer-Setup-x.y.z.exe` file from the latest release and run it. It installs for your Windows account without admin rights. If SmartScreen flags the unsigned installer, select **More info**, then **Run anyway**.

If you have Quake Live on Steam, Dodge Trainer uses the models, sounds and Thunderstruck map from your own copy. If the main menu says **Quake Live installation not found**, enter the path to the folder containing `baseq3/pak00.pk3` and click **Apply**. You can also play on the built-in Courtyard map with the stand-in model.

When a new version is out, the game asks on the main menu whether you want to update now. Choose **Update now** to download it and restart into the new version, or **Later** to keep playing. Until you install it, the **Updates** button next to the version stays highlighted. From there you can also download it and have it install when you quit.

## Playing a round

In **Duel**, you move and aim while the bot dodges your beam and shoots back. Movement, LG fire rate and mouse sensitivity work as in Quake Live, with physics at 125 Hz, and your shots hit where you see the bot on your screen. The extra mid-air jump from x76-style servers is on by default. You can turn it off under **Settings > Movement physics**.

Choose **who can die** in the main menu. For a quick practice round with results straight away, pick **Nobody**.

| Who can die | How the round works |
|---|---|
| Both | A kill ends the round. If time runs out, remaining HP decides it. |
| Bot only | Your health refills at zero. Kill the bot to win. |
| You only | The bot's health refills at zero. The round ends if you die. |
| Nobody | Both players' health refills at zero. Play until the timer ends, then review the round. |

In either one-sided mode, damage dealt decides the round if time runs out. If you fall off the arena, the clock and scoring pause until you get back.

The HUD shows which bot you're facing under the round timer, and the game version in the bottom-left corner, so your clips show both.

![Lightning Gun duel on Thunderstruck](screenshots/duel.png)

In **Tracking**, the trainer strafes for you. You aim and fire while the bot moves around you.

![Tracking mode](screenshots/tracking.png)

### Choosing a bot

There are six difficulties, from **Very easy** to **GOD**, each with its own best rating. The bots' aim and dodging are tuned on real Quake Live demos and recorded rounds. Each difficulty is harder than the one below it against every movement style we tested.

The bots play off what you do:

- **Steady rhythm:** if you strafe in a steady A/D rhythm, the bot starts predicting your turns. When its aim falls behind, it flicks to catch up.
- **A/D spam:** stronger bots aim at the middle of in-place A/D spam instead of chasing every tap, so spamming works less the higher you go.
- **Mirroring:** if you strafe the same way as the bot, you barely move on its screen, and it locks its aim onto you within a fraction of a second, like a Quake Live player would. Stronger bots lock on harder. If you still out-aim it, it changes things up: it may turn early, step in or out, or hold its next strafe longer.
- **Strafes:** bots vary how long they strafe and turn based on how much room they have, so they don't keep turning at the same spot. Most of their turns include a short pause between A and D, like a player switching keys.

The **custom bot editor** lets you change how quickly the bot reacts and turns, how far it leads its aim, how it dodges and how it times its own strafes. You can share a custom bot by copying its text code. Custom rounds are unrated.

![Custom bot editor](screenshots/bot-editor.png)

## Reading your results

Each round gets a rating, plus two numbers:

- **LG edge:** your accuracy minus the bot's. If you hit 41% and the bot hits 47%, your edge is −6.
- **Dodge score** (experimental): how well you avoided the beam, out of 100. 50 means the bot hit you as often as it hits a typical human player. The same movement scores about the same on every difficulty, and short rounds count for less, so one lucky round can't swing it far.

**Round review** says what decided the round. If the same situation keeps costing you over several rounds, it names it as your weak spot. **Trade** shows who dealt more damage, where the round was won or lost (for example, during strafes of 450 ms or more), and how often you hit the bot within 250 ms of its turns.

![Round results with the round review, trade, dodge and aim](screenshots/results.png)

Press **Tab** for **Analyze**. **Exchanges** breaks the round into situations, such as direction changes, crossing, moving together and mirroring, and shows both players' accuracy and who came out ahead on damage in each. Click a situation to jump to its longest stretch in the timeline and replay. **Biggest swings** lists where you gained or lost the most. Use the arrow keys to step through the key exchanges, and **Space** to loop one at quarter speed.

Press **V** for the 3D replay. Switch between your view and the bot's to see the same moment from both sides, with both players' LG accuracy.

![Round analysis with exchanges, the top-down replay and the timeline](screenshots/analysis.png)

From Analyze, press **D** for the **Full breakdown**: beam breaks, how fast each player got back on target, and strafe timing. **Export as text** (**E**) copies the round summary and tick-by-tick timeline to your clipboard and saves it as a file.

![Full round breakdown](screenshots/breakdown.png)

## Settings

Open settings with **F1**.

- **Mouse and View** let you enter your Quake Live sensitivity, check your cm/360 and set your FOV the way Quake Live does (4:3). View also has UI scale, player shadows, and FPS caps for the menu and for when the game is in the background.
- **Crosshair and Lightning Gun** let you set the crosshair size, gap, outline and hit color, then choose the beam width, color and style. Beam styles include Quake Live, QuakeWorld and Team Arena.
- **Model** lets you pick the opponent's model and style, color its head, torso and legs separately, set its outline, and show its hitbox.
- **Arena** shows a live preview as you change the lighting, sky, fog and map colors. Pick a ready-made look, use the look from a published Quake Live config, or set it up yourself.
- **Audio** has hit sounds, including Quake Live's, and separate volume controls for the LG and voices.
- **HUD** can show live readouts of the bot's aim and your dodging.

![Arena settings with the live preview and ready-made looks](screenshots/settings.png)

The ready-made looks come in two sets: competitive (Graphite, Neutral, Chalk, Pitch Black, Outline) and atmospheric (Ember, First Snow, Kiln, Moonrise, Foundry). One of the skies is an animated lightning storm.

![Six of the arena looks: Graphite, Chalk, Pitch Black, Ember, Moonrise and First Snow](screenshots/arena-looks.png)

![Opponent model styles: Quake Live, Cartoon, Sticker, Cel shaded, Auto contrast, Rim glow, Neon grid and Ghost](screenshots/model-styles.png)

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
| Left / Right arrow | Step through the key exchanges in Analyze |
| Space | Loop the selected exchange at quarter speed |

## Uninstall

Choose **Uninstall Dodge Trainer** in the Windows Start menu, or find **Dodge Trainer** under **Apps** in Windows Settings and select **Uninstall**.
