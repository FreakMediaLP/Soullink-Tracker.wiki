There are two kinds of settings:

- **Tracker settings** belong to one tracker and apply to **everyone** in it. Open a tracker and click **Settings**.
- **Account settings** belong to **you** and apply to all your trackers. Click the **settings** button on the home
  page.

## Tracker settings

### Tracker

| Setting           | Effect                                                                            |
| ----------------- | --------------------------------------------------------------------------------- |
| **Tracker title** | The name of the tracker                                                           |
| **Player names**  | The names of the player columns                                                   |
| **Rulesets**      | Pick, save and synchronize rules, see [Rules and Rulesets](Rules-and-Rulesets) |

### Gameplay

| Setting                  | Effect                                                                                                                                               |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Censor rival battles** | Off / Show levels / On. Hides rival battles to avoid spoilers, see [Progress and Runs](Progress-and-Runs#hiding-rival-battles-spoiler-protection) |
| **Hardcore mode**        | Shows a second, lower level cap for all but your strongest Pokémon, see [Progress and Runs](Progress-and-Runs#hardcore-mode)                      |
| **Infinite Fossils**     | Players may own the same fossil more than once, see [Items and Fossils](Items-and-Fossils#one-fossil-each)                                        |

### General

| Setting               | Effect                                                                                  |
| --------------------- | --------------------------------------------------------------------------------------- |
| **Disable nicknames** | Nicknames are no longer asked for or shown, for groups that play without nicknames      |
| **Legendary tracker** | Shows the legendary encounter counter, see [Counters](Counters#legendary-encounters) |

### Tracker configuration

| Setting              | Effect                                                                                                                                   |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Version override** | Suggests all Pokémon, items and evolutions up to the newest generation, see [Supported Games](Supported-Games#version-override)       |
| **Public tracker**   | Anyone with the link can view the tracker. Only the owner can change this, see [Sharing and Roles](Sharing-and-Roles#public-trackers) |

### Rival selector (personal)

For games where you choose your character, pick which rival you face (e.g. Brendan or May). This is the only tracker
setting that is **personal**: every member picks their own.

### Members

Invite and remove members and guests, or leave the tracker. The owner can also delete the tracker here. See
[Sharing and Roles](Sharing-and-Roles).

## Account settings

These are saved with your account, so they follow you to every device.

| Setting                         | Effect                                                                                                                         |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **Display name**                | The name other members see. Doesn't have to be unique.                                                                         |
| **Reset password**              | Sends you an email with a link to set a new password. Your email address itself can't be changed.                              |
| **Multi-language search**       | Find Pokémon and items by their English _and_ German name, no matter which language you use                                    |
| **External images from GitHub** | Allow Pokémon and item images to load. Turning this off also removes the app's image cache from the current browser            |
| **Pokémon images**              | Choose Artworks, Mixed or Sprites. See [Pokémon image styles](#pokémon-image-styles) below                                     |
| **Generation-specific sprites** | Match sprites to the selected game where available. This is disabled when Pokémon images is set to Artworks                    |
| **Wiki provider**               | Which wiki opens when you click a Pokémon name. Can be set separately for German and English (PokéWiki, Bulbapedia, PokémonDB) |

### Pokémon image styles

The **Pokémon images** setting controls how Pokémon are shown throughout the app. **Mixed** is the default. It is
not a third kind of image: it combines official artwork in the larger collection views with default sprites in
the rest of the tracker.

| Style                 | Team and Box | Other Pokémon views | Generation-specific sprites                 |
| --------------------- | ------------ | ------------------- | ------------------------------------------- |
| **Artworks**          | Artwork      | Artwork             | Unavailable                                 |
| **Mixed** _(default)_ | Artwork      | Sprite              | Used in the views that display sprites      |
| **Sprites**           | Sprite       | Sprite              | Used throughout the tracker where available |

#### Visual comparison

These examples compare the same Box and Graveyard entries. They make the important difference in **Mixed**
visible: collection views such as the Box use artwork, while the Graveyard uses sprites. Open a heading to switch
the displayed example; only one stays open at a time.

<details name="pokemon-image-comparison" open>
<summary><strong>Artworks</strong></summary>

**Box**

[[/images/pokemon-image-styles/box-artwork.png|A Pokémon box displayed with official artwork]]

**Graveyard**

[[/images/pokemon-image-styles/graveyard-artwork.png|A Pokémon graveyard displayed with official artwork]]

Both views use official artwork.

</details>

<details name="pokemon-image-comparison">
<summary><strong>Mixed (default)</strong></summary>

**Box — artwork**

[[/images/pokemon-image-styles/box-artwork.png|A Pokémon box displayed with official artwork]]

**Graveyard — sprites**

[[/images/pokemon-image-styles/graveyard-sprites.png|A Pokémon graveyard displayed with sprites]]

The Box uses artwork, while the Graveyard uses sprites.

</details>

<details name="pokemon-image-comparison">
<summary><strong>Sprites</strong></summary>

**Box**

[[/images/pokemon-image-styles/box-sprites.png|A Pokémon box displayed with sprites]]

**Graveyard**

[[/images/pokemon-image-styles/graveyard-sprites.png|A Pokémon graveyard displayed with sprites]]

Both views use sprites.

</details>

The default sprite uses the Gen 5 style. When **Generation-specific sprites** is enabled, the tracker replaces it
with a sprite matching the selected game whenever one is available. If that exact sprite does not exist, it
automatically uses a suitable fallback. This setting does not change official artwork.

Pokémon and item images are loaded from GitHub. You can decline external images and continue using the tracker;
the choice can be changed later in account settings.

## Saved in your browser only

These settings are stored in the browser you are using, not in your account. On another device or after clearing
your browser data you have to set them again.

- **Language** (German / English)
- **Dark / light mode**
- [Hidden links](Team-Building#hiding-links) and box filters
- Whether the level cap list shows **gyms or rival battles**
