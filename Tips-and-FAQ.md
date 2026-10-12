# Tips and FAQ

## Search the tracker

Press **Ctrl + F** (or click the magnifying glass in the header) to search the tracker.

- **Pokémon** finds links in the team, the box and the graveyard by Pokémon name, nickname or area. Searching for a
  Pokémon also finds its whole evolution family, so "Pichu" finds your Raichu as well.
- **Items** finds items and fossils of all players, grouped by evolution stones, mega stones, items and fossils.

Handy in long runs: "Did we already catch an Abra?" or "Who has the Thunder Stone?"

## Tips

- **Note items you can't get yet.** Add items and fossils with a **location** instead of _in bag_ and move them to
  the bag with one click once you have them. See [Items and Fossils](Items-and-Fossils#location-instead-of-bag).
- **Always log lost encounters.** Add Pokémon that fled, died or couldn't be caught to the graveyard with **Add lost
  Pokémon**, so the area shows up in **Cleared areas**. See [Graveyard](Team-Box-and-Graveyard#graveyard).
- **Check Cleared areas before every new area** to see if you still have an encounter there.
- **Find type gaps with Auto.** In the box filters, select a player and click **Auto** to see links that add new
  types to the team. See [Team Building](Team-Building#auto-filter).
- **Hide links you won't use** to keep the box tidy. See [Team Building](Team-Building#hiding-links).
- **Look up evolutions.** The **Evolve** button shows how a Pokémon evolves, so you know which stone or condition
  you need. Just click **Cancel** if you only wanted to look.
- **Plan levels without spoilers.** Set **Censor rival battles** to **Show levels**: you see the level caps of
  upcoming rival fights without knowing where and against whom.
- **Streaming?** Make the tracker [public](Sharing-and-Roles#public-trackers) and share the link with your
  viewers, add your moderators as members and keep your rules in a [ruleset](Rules-and-Rulesets).

## FAQ

**Can I change the game version of a tracker?**
No. Create a new tracker for a different game.

**I killed a link by mistake. How do I undo it?**
Delete the link in the graveyard and add it to the team again. The death it caused stays on the counter. A proper
undo is planned.

**Why can't I tick off this gym / rival battle?**
Fights have to be ticked off in order. Tick off the earlier ones first. Only the last ticked fight can be unticked.

**Why can't I move a link to the team?**
The team is full (6 links). Move another link to the box first.

**I can't invite my friend.**
Your friend needs an account first, and you have to enter exactly the email address they registered with. Only the
owner of a tracker can invite people.

**The other players don't see the links I hid.**
That's intended. Hidden links are personal and only saved in your current browser. See
[Team Building](Team-Building#hiding-links).

**A fossil is missing from the list.**
By default, each player can own each fossil only once. Turn on **Infinite Fossils** in the tracker settings if your
rules allow more. Fossils that don't exist in your game are never shown.

**The Revive button is greyed out.**
Every player needs a fossil **in their bag** (not just with a location), and you need to select one fossil in each
player's column.

**There is no Mega Stones tab.**
Mega stones exist from Generation 6. For older games, turn on the
[version override](Supported-Games#version-override).

**I can't edit anything.**
You are viewing a public tracker without being a member, or you were invited as a guest. Ask the owner to invite you
as a member. If you are a member, make sure you are logged in.

**The tracker says "Tracker not found".**
Check the link. If it is correct, you don't have access: the tracker is private and you are not a member.

## Troubleshooting

The tracker saves everything automatically. If something goes wrong with the connection, a banner at the top of the
tracker tells you what is happening.

| Banner                                            | What it means and what to do                                                                                                                     |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Connecting to live updates…**                   | The tracker is connecting. You can keep editing.                                                                                                 |
| **Live updates are unavailable**                  | You won't see other players' changes right now. You can keep editing. Click **Retry** to reconnect.                                              |
| **Connection restored. Synchronizing…**           | Your changes from while you were offline are being saved. Wait a moment.                                                                         |
| **Your latest changes could not be synchronized** | Your changes are still visible, but not saved yet. Click **Retry**.                                                                              |
| **Tracker updated elsewhere**                     | Someone else saved changes at the same time. Click **Reload tracker** to load the latest version, then repeat your last change if it is missing. |

When a link you are editing is deleted by another player at the same time, the edit window tells you that the link
can no longer be saved. Just close it.

> [!TIP]
> After waking your computer from standby, the tracker reconnects on its own. If the banner doesn't go away,
> click **Retry** or reload the page.

Still stuck? [Open an issue](https://github.com/joos-too/Soullink-Tracker/issues) on GitHub.
