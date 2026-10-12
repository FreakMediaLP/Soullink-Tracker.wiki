# Team, Box and Graveyard

A **link** is one row in the tracker: the Pokémon each player caught in the same area. In a solo run, a link is
simply one Pokémon. Every link is always in exactly one place:

- **Team**: your current party, up to 6 links.
- **Box**: every other living link.
- **Lost Pokémon** (graveyard): dead links and encounters you didn't get.

<!-- Screenshot: team table with two links, action buttons visible. -->

## Adding a link

1. Click **Add Pokémon** in the team or in the box. The link is added where you clicked.
2. For each player, enter the Pokémon they caught. Start typing and pick it from the suggestions.
3. Enter a **nickname** for each Pokémon (not shown if you turned nicknames off, see
   [Settings Reference](Settings-Reference)).
4. Enter the **area** where the Pokémon were caught, e.g. "Route 1".
5. Click **Save**.

Suggestions only include Pokémon and areas from your game version. If something is missing (for example in a ROM
hack), you can still type any name you like. It just won't have a picture or types. You can also turn on the
[version override](Supported-Games#version-override).

> [!TIP]
> With **multi-language search** enabled in your account settings, you can type the German or English name of a
> Pokémon, no matter which language the tracker is set to.

## What you can do with a link

Each link has a row of action buttons on the right:

| Button                  | Where          | What it does                                                                                                                  |
| ----------------------- | -------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Edit**                | everywhere     | Change the Pokémon, nicknames or area, e.g. to fix a typo                                                                     |
| **Move to box** ↓       | team           | Moves the link from the team to the box                                                                                       |
| **Move to team** ↑      | box            | Moves the link into the team (only possible while the team has fewer than 6 links)                                            |
| **Evolve**              | team, box      | Evolves one of the Pokémon in the link, see [below](#evolving)                                                                |
| **Hide link** (eye)     | team, box      | Only while the box filters are open. Hides a link you are unlikely to use, see [Team Building](Team-Building#hiding-links) |
| **Kill link** (skull)   | team           | One Pokémon of the link died, so the link goes to the graveyard, see [below](#when-a-pokémon-dies)                            |
| **Delete link** (trash) | box, graveyard | Removes a link that was created by mistake                                                                                    |

Click a Pokémon's name to open its page in your favorite Pokémon wiki. You can choose the wiki in your account
settings.

## Evolving

When one of your Pokémon evolves in the game, click **Evolve** on its link:

1. Choose which player's Pokémon evolved.
2. The tracker lists all possible evolutions together with how they happen (level, stone, trade, location, …).
   Evolutions that don't exist in your game version are marked as **Not available in this version**.
3. Pick the evolution and click **Confirm**.

The nickname stays the same. This is also a handy way to look up _how_ a Pokémon evolves before you invest an
evolution stone.

## When a Pokémon dies

In a Soullink, if one Pokémon of a link dies, the whole link is dead. To record it:

1. Click the **skull** (Kill link) on the link in your team.
2. In a duo or trio, choose **whose Pokémon died**. In a solo run this is assigned automatically.
3. Click **Confirm**.

The link moves to the graveyard and the **death counter** of that player goes up by one (see
[Counters](Counters#deaths)). The other Pokémon of the link are dead too, but only the player whose Pokémon
actually died gets the death.

> [!NOTE]
> A killed link cannot be moved back to the team yet, and the death counter cannot be changed by hand.
> If you killed a link by mistake, delete it from the graveyard and add it again. The death it caused stays
> on the counter. A proper "undo" is planned.

## Graveyard

The **Lost Pokémon** section is the graveyard of your run. Every entry is marked as either:

- **Dead**: a link that was killed during the run (see above).
- **Lost**: an encounter you did not get. The Pokémon died during the encounter, fled, or you ran out of
  Poké Balls. The area is used up, but no Pokémon was caught, so it doesn't count as a death.

To add a lost encounter, click **Add lost Pokémon** in the graveyard, enter the Pokémon each player encountered and
the area, and save. Lost Pokémon have no nicknames.

You can edit and delete entries in the graveyard at any time.

## Cleared areas

The **Cleared areas** list shows every area that already appears in one of your links, whether in the team, the box
or the graveyard (including lost encounters). Check it whenever you reach a new area to see if you still have an
encounter left there.

> [!TIP]
> Always log lost encounters in the graveyard. Otherwise the area doesn't show up in **Cleared areas** and you
> might accidentally take a second encounter there.
