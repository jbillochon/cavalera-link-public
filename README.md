# Cavalera Link

**English** · [Français](README.fr.md) · [Español](README.es.md)

The companion app for **Star Citizen** on your second screen. While you play, it shows your character, your ship, your contracts and what matters right now, live. Made for the Corsair Xeneon Edge (2560 x 720 touchscreen), it also runs on any other screen, wide or vertical.

**Free. Windows. In English, French and Spanish.**

**[Download the installer](https://cavalera.news/link?lang=en)** · [More on cavalera.news/link](https://cavalera.news/link?lang=en)

## What it does

- **On foot**: vitals, gear and your character in 3D.
- **In flight**: your ship in 3D, shields, fuel, quantum travel and its fuel cost before you jump.
- **Controls**: buttons that send commands to the game, and multifunction displays.
- **Planning**: map, contracts, trade routes, crafting, mining, loot and news.
- **Together**: friends, groups, squads and operations, with a Discord account.
- **Yours**: move, resize, add or hide widgets, create your own screens, make your own theme.

## Where the data comes from

The game's own telemetry (Alpha 5.0 and later), its `Game.log` file, and data extracted from the game files. When the game does not report something, the app says so instead of guessing.

The app can switch telemetry on for you. It keeps a dated backup of your `USER.cfg`.

## What leaves your PC

Your game data is read and processed on your PC. The app contacts other services in these cases:

| When | What is sent | To |
|---|---|---|
| At launch, then every hour | a random install ID, the app version and update channel, your theme code if you have one, and your in-game name | cavalera.news |
| When you use news, search, prices, maps or updates | the request itself, for example the item you look up | cavalera.news |
| If you link Discord and use Social | your status in the game, such as place, ship, health or contract. You choose who sees what in **Sharing** | cavalera.news |
| When the news shows a video or a stream | the request for its preview image | YouTube or Twitch |
| If you add your own AI key | what you ask the assistant, and the operation data it needs, including the in-game names of its members | the provider you chose (OpenAI, Claude, Gemini or Grok) |

- Until you change it, a group you join sees your health, place, ship and contract. Friends see that you are online, your star system and your ship. Organizations see that you are online and your star system.
- Live status shared through Social is erased 15 minutes after your last update.
- IP addresses are not stored with your install.
- The names of other players that the app reads in `Game.log` stay on your PC.
- Mining screen reading is off by default and runs on your PC. No image is saved or sent.

## No hidden costs

The app is free. AI features are optional and only work with your own key.

## Help and feedback

If the app shows no live data, click the connection status at the top of the app: it says what is missing. When **Copy diagnostics** is there, send us that text with a description of what you saw.

## Legal

Unofficial fan-made tool, not affiliated with or endorsed by Cloud Imperium Games. Star Citizen®, Roberts Space Industries® and Cloud Imperium® are trademarks of Cloud Imperium Rights LLC; ships, their models, names and all other game content belong to Cloud Imperium Rights LLC and Ltd.
