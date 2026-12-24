# Dodge Trainer

Practice Lightning Gun duels against a bot that strafes, dodges and shoots back like a Quake Live player. Afterwards, see exactly where you won or lost the fight, or watch it again through the bot's eyes.

![The Knight in the Courtyard as lightning strikes the wall behind](screenshots/storm.png)

- **Bots that play like people:** six difficulties, tuned on real Quake Live demos. Or build your own.
- **Feels like Quake Live:** the same movement, fire rate and sensitivity.
- **Complete on its own:** eight fighters, four maps, weapon and sounds are built in.
- **More with Quake Live:** if it's installed, you can also pick all 26 of its player models and fight on Thunderstruck.
- **Arenas you can restyle:** northern lights, rain, snow, a thunderstorm, or bare dark walls if you only want to see the bot.
- **Round analysis:** find out which situations cost you damage.

> **Early development.** The bots are still being tuned, so some movement patterns may beat them more easily than they should. If you find one, a round export (**E** on the results screen) helps us fix it.

[**Download Dodge Trainer for Windows**](https://github.com/advapi32/DodgeTrainer-Releases/releases/latest) · Windows 10 or 11, 64-bit

## Install

Download the `DodgeTrainer-Setup-x.y.z.exe` file from the latest release and run it. It installs for your Windows account without admin rights. If SmartScreen flags the unsigned installer, select **More info**, then **Run anyway**.

When a new version is out, the main menu asks whether you want to update. Choose **Later** to keep playing; the **Updates** button stays highlighted until you install it.

### With Quake Live

You don't need Quake Live. If you have it on Steam, you also get all 26 of its player models, from Keel and Anarki to Visor and Xaero, plus its lightning gun, sounds and the Thunderstruck map with three different areas to fight in. Everything is loaded from your own copy. If the game doesn't find it by itself, the main menu shows a **Have Quake Live?** box: enter the path to the folder containing `baseq3/pak00.pk3` and click **Apply**.

## Playing a round

![Main menu with the bot difficulty and round rules](screenshots/menu.png)

You move and aim while the bot dodges your beam and shoots back. Movement, fire rate and mouse sensitivity work as in Quake Live, and your shots hit where you see the bot on your screen. The extra mid-air jump from x76-style servers is on by default. You can turn it off under **Settings > Movement physics**.

Choose **who can die** in the main menu. For a quick practice round with results straight away, pick **Nobody**.

| Who can die | How the round works |
|---|---|
| Both | A kill ends the round. If time runs out, remaining HP decides it. |
| Bot only | Your health refills at zero. Kill the bot to win. |
| You only | The bot's health refills at zero. The round ends if you die. |
| Nobody | Both players' health refills at zero. Play until the timer ends, then review the round. |

In either one-sided mode, damage dealt decides the round if time runs out. If you fall off the arena, the round pauses until you get back.

![A Lightning Gun duel in the rain at night](screenshots/duel.png)

### Choosing a bot

There are six difficulties, from **Very easy** to **GOD**, each with its own best rating. The bots' aim and dodging are tuned on real Quake Live demos and recorded rounds. Each difficulty is harder than the one below it against every movement style we tested.

The bots react to how you move:

- **Steady rhythm:** strafe in an even A/D rhythm and the bot starts predicting your turns.
- **A/D spam:** stronger bots aim at the middle of it instead of chasing every tap.
- **Mirroring:** strafe the same way as the bot and you barely move on its screen, so it locks on, faster the stronger it is. If you still out-aim it, it turns early, changes the distance or holds its next strafe longer.
- **Their own strafes** vary in length and depend on the room they have, so they don't keep turning at the same spot.

The **custom bot editor** lets you change how the bot reacts, aims, dodges and strafes. You can share a custom bot by copying its text code. Custom rounds are unrated.

![Custom bot editor](screenshots/bot-editor.png)

## Reading your results

Each round gets a rating, plus two numbers:

- **LG edge:** your accuracy minus the bot's. If you hit 41% and the bot hits 47%, your edge is −6.
- **Dodge score** (experimental): how well you avoided the beam, out of 100. 50 means the bot hit you as often as it hits a typical human player. The same movement scores about the same on every difficulty.

**Round review** says what decided the round. If the same situation keeps costing you over several rounds, it names it as your weak spot. **Trade** shows who dealt more damage, where the round was won or lost (for example, during strafes of 450 ms or more), and how often you hit the bot within 250 ms of its turns.

![Round results with the round review, trade, dodge and aim](screenshots/results.png)

Press **Tab** for **Analyze**. **Exchanges** splits the round into situations, such as direction changes, crossing and mirroring, and shows both players' accuracy and who came out ahead in each. Click one to jump to it in the timeline and replay. **Biggest swings** lists where you gained or lost the most. Step through the key exchanges with the arrow keys, and loop one at quarter speed with **Space**.

Press **V** for the 3D replay. Switch between your view and the bot's to see the same moment from both sides, with both players' LG accuracy.

![Round analysis with exchanges, the top-down replay and the timeline](screenshots/analysis.png)

From Analyze, press **D** for the **Full breakdown**: beam breaks, how fast each player got back on target, and strafe timing. **Export as text** (**E**) copies the round summary and tick-by-tick timeline to your clipboard and saves it as a file.

![Full round breakdown](screenshots/breakdown.png)

## Fighters, arenas and styles

Pick one of **eight built-in fighters**. They all use the same hitbox, so it's purely a matter of taste.

![The eight built-in fighters: Nyx, Knight, Boxer, Diver, Golem, Gus, Kenshi and Duelist](screenshots/fighters.png)

There are **four built-in maps**, and any of them can look any way you want.

![The built-in maps: Courtyard, Sunken temple, Reactor hall and Sky platform](screenshots/maps.png)

Start from a ready-made look, or mix your own from 14 skies, the light, the walls and floor, what lies on the ground and the weather.

- **Atmospheric:** Northern Lights, Nightfall, After Rain, First Snow, Kiln, Ember, Overgrown, Foundry, Moonrise, Clear Day
- **Competitive:** Graphite, Neutral, Chalk, Pitch Black, Outline
- **Quake Live:** looks from published configs

![Nine arena looks: Northern Lights, Nightfall with rain, First Snow, Kiln, After Rain, Overgrown, Ember, Clear Day and Moonrise](screenshots/arena-looks-0.4.png)

**15 model styles** change how the bot is drawn, from the normal skin to Sticker, Thermal, Blacklight or Nebula. You choose the colors and the outline, and most effects can be animated.

![All 15 model styles](screenshots/model-styles-0.4.png)

## Settings

Open settings with **F1**. Most pages show a live preview of what you change.

- **Mouse and View:** enter your Quake Live sensitivity, check your cm/360 and set your FOV the way Quake Live does (4:3).
- **Crosshair and Lightning gun:** crosshair shape, size and hit color, plus beam style, width and color.
- **Model and Arena:** everything shown above.
- **HUD:** five fonts, a health bar in seven designs, FPS with 1% low, and live readouts of the bot's aim and your dodging.
- **Audio:** 34 hit sounds, with separate volumes for the hit sound, the lightning gun and voices.
- **Video:** presets from Low to Ultra, or set each option yourself.

![Arena settings with the live preview and ready-made looks](screenshots/settings.png)

## Default keys

| Key | In game |
|---|---|
| W A S D | Move |
| Space / Ctrl | Jump / crouch |
| Mouse 1 | Fire |
| Enter | Start from the menu |
| Esc | Open the menu or go back |
| F1 | Open settings |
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
