# Dodge Trainer

Practice Lightning Gun duels against a bot that strafes, dodges and shoots back like a Quake Live player. Afterwards, see exactly where you won or lost the fight, or watch it again through the bot's eyes.

![The Knight in the Courtyard as lightning strikes the wall behind](screenshots/storm.png)

- **Bots that play like people:** six difficulties, tuned on real Quake Live demos. Or build your own.
- **Feels like Quake Live:** the same movement, fire rate and sensitivity.
- **Complete on its own:** eight fighters, four maps, weapon and sounds are built in.
- **More with Quake Live:** if it's installed, you can also pick all 26 of its player models and fight on Thunderstruck.
- **Arenas you can restyle:** northern lights, rain, snow, a thunderstorm, or bare dark walls if you only want to see the bot.
- **Round analysis:** see which situations you win, which ones cost you, and watch them again.

> **Early development.** The bots are still being tuned, so some movement patterns may beat them more easily than they should. If you find one, a round export (**E** on the results screen) helps us fix it.

[**Download Dodge Trainer for Windows**](https://github.com/advapi32/DodgeTrainer-Releases/releases/latest) · Windows 10 or 11, 64-bit

## Install

Download the `DodgeTrainer-Setup-x.y.z.exe` file from the latest release and run it. It installs for your Windows account without admin rights. If SmartScreen flags the unsigned installer, select **More info**, then **Run anyway**.

When a new version is out, the main menu asks whether you want to update. Choose **Later** to keep playing. The update stays available at the bottom left of the menu.

### First launch

The first time you start the game, one page asks for the things that matter most: sensitivity, FOV, graphics, fighter and arena.

- **If Quake Live is installed,** your sensitivity, FOV and keys are taken from there.
- **If you play another game,** pick it and enter your sensitivity from there. It's converted for Counter-Strike 2, Apex Legends, Valorant and Overwatch 2. For any other game, enter your cm/360.

![The first-launch page with mouse, graphics, fighter and arena](screenshots/first-launch.png)

### With Quake Live

You don't need Quake Live. If you have it on Steam, you also get all 26 of its player models, from Keel and Anarki to Visor and Xaero, plus its lightning gun, sounds and the Thunderstruck map with three different areas to fight in. Everything is loaded from your own copy.

The game looks for Quake Live every time it starts, so you can also install it later. If it isn't found, choose **Add Quake Live** at the bottom left of the main menu and enter the folder that contains `baseq3/pak00.pk3`.

## Playing a round

![The main menu: Nyx in the Sunken temple, with the difficulty and the rules of the run](screenshots/menu.png)

Pick your opponent with the arrow keys and press **Enter**. Fighter, arena and rules are on the right.

You move and aim while the bot dodges your beam and shoots back. Movement, fire rate and mouse sensitivity work as in Quake Live, and your shots hit where you see the bot on your screen. The extra mid-air jump from x76-style servers is on by default. You can turn it off under **Settings > Rules**.

Choose **Who can die** in the main menu. For a quick practice round with results straight away, pick **Nobody**.

| Who can die | How the round works |
|---|---|
| Both | A kill ends the round. If time runs out, remaining HP decides it. |
| Only the bot | Your health refills at zero. Kill the bot to win. |
| Only you | The bot's health refills at zero. The round ends if you die. |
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

With **Custom bot** you decide how it aims, dodges and moves. Start from any difficulty and change what you like. **Copy code** lets you share it with others. Custom rounds are unrated.

![The custom bot page with its aim settings](screenshots/bot-editor.png)

## Reading your results

After a round you see your rating, both players' accuracy over time and the one situation that **cost you the most**. **Watch it** shows you that moment. If the same situation keeps costing you over several rounds, it's named as your weak spot.

- **LG edge:** your accuracy minus the bot's. If you hit 41% and the bot hits 47%, your edge is −6.
- **Dodging** (experimental): how well you avoided the beam, out of 100. 50 means the bot hit you as often as it hits a typical human player. The same movement scores about the same on every difficulty.
- **Its turns answered:** how often you hit the bot within 250 ms after it changed direction.

![Round results with the rating, both accuracies and what cost the most](screenshots/results.png)

### Analyze

Press **Tab** for **Analyze**. It splits the round into situations, such as crossing each other, strafing the same way or right after a turn, and shows both players' accuracy in each. Click one to watch it.

![Analyze: every situation with both players' accuracy and the edge](screenshots/analysis.png)

The **2D replay** shows the fight from above, with a curve of who was ahead. Step through the marked moments with the arrow keys, and loop one in slow motion with **Space**.

![The 2D replay with both players' paths and the curve of who was ahead](screenshots/replay-2d.png)

**All numbers** (**D**) lists the rest: how often each player lost the target, how fast they got back on it, and strafe timing. **Export** (**E**) copies the round summary and tick-by-tick timeline to your clipboard and saves it as a file.

### 3D replay

Press **V** to watch the round again through your eyes or the bot's, or fly around freely. Both accuracies run along, and the timeline shows every hit.

![The 3D replay through the player's eyes](screenshots/replay-3d.png)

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

**15 model styles** change how the bot is drawn, from the normal skin to Sticker, Thermal, Blacklight or Nebula. You choose the colors, or pick one of 20 ready-made ones, and most effects can be animated.

![All 15 model styles](screenshots/model-styles-0.4.png)

![The Fighter page with styles, colors and the live fighter](screenshots/fighter-settings.png)

## Settings

Open settings with **F1**. Most pages show what you change right away, and **Find a setting** searches all of them. Right-click a setting to reset it.

- **Controls:** your Quake Live sensitivity or your cm/360, and all keys.
- **Video:** FOV the way Quake Live does it (4:3), and graphics presets from Low to Ultra, or set each option yourself.
- **Audio:** 34 hit sounds, with separate volumes for hits, the lightning gun and voices.
- **Crosshair and Lightning gun:** crosshair shape, size and hit color, plus beam style, width and color.
- **HUD:** five fonts, a health bar in seven designs, FPS with 1% low, and live readouts of the bot's aim and your dodging.
- **Fighter and Arena look:** everything shown above.
- **Rules:** beam damage, health, healing and jumping. Movement physics under Advanced.

![The Arena look page with its ready-made looks and the live arena](screenshots/settings.png)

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
| Tab | Switch between results and Analyze |
| V | Watch the 3D replay, and switch its view |
| E | Export the round as text |
| D | Open All numbers in Analyze |
| Left / Right arrow | Step through the marked moments in Analyze, or a second in the 3D replay |
| Space | Loop the moment in slow motion in Analyze, or pause the 3D replay |

## Uninstall

Choose **Uninstall Dodge Trainer** in the Windows Start menu, or find **Dodge Trainer** under **Apps** in Windows Settings and select **Uninstall**.
