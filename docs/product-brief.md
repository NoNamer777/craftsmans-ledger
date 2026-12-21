# Product brief

Craftsman's Ledger is a companion web app for the game Medieval Dynasty. It answers what a village makes, what it will run short of, and which recipes earn the most with what the player has unlocked. The words it uses are defined in the [glossary](../GLOSSARY.md).

## Who it is for

It is built first for its maker, whose needs decide what gets built. The site is public, so other players can use it too, but their wishes don't set the scope of the first versions.

The project also exists to learn from. Usefulness decides what gets built, and learning decides how.

## The problem

While playing, it is hard to see:

- how the village changes over time,
- what is running short,
- what to fix before the next season,
- which available recipe earns the most.

Dynasty Ledger, an existing companion tool, covers part of this. In the maker's own village, its production and consumption figures don't match the game, even after correcting every production rate. Its screens are also hard for the maker to navigate.

## What sets it apart

- **Measured production.** Production rates come from real saves, and each one shows how many measurements back it.
- **Organized by question.** Screens follow what a player wants to know, rather than how the game stores its data.

## Scope

### Build order

Each step is delivered as one or more thin slices that work end to end.

1. **Items:** admin sign-in, the admin portal, and item lookup.
2. **Buildings:** admin portal and lookup.
3. **Recipes, technology, and schemes:** admin portal and lookup, with recipes linked to items and buildings, and schemes to their recipes and technology.
4. **Hand-crafting profit** for each recipe, shown per item and per hour of work. Ingredients the player gathered count at the price they would sell for.
5. **Playthrough records:** skills, technology, schemes, and built buildings, entered by hand.
6. **Available recipes,** with hand-crafting profit filtered to those.
7. **Villagers,** entered by hand.
8. **Save import,** which fills in steps 5 to 7 and adds the items in storage.
9. **History:** snapshots, and the recorded production of each save.
10. **Production rates** worked out from snapshots, followed by village profit and shortages.

A throwaway prototype that reads saves runs alongside steps 1 and 2. [The biggest risk](#the-biggest-risk) says what it must prove.

### Step 1 in detail

1. A public page that lists a few items, added to the database by a seed command on the server.
2. Admin sign-in, in three slices: email and password with 2FA, then passkeys, then password reset by email.
3. Adding and editing items, with an edit history.
4. Item search, filters, and detail pages.

An item has a name, category, description, weight, base price, durability, and effects such as food and water. It also records the game version it was last checked against.

### Releases

The site is live from the first part of step 1. It is shared with other players once item search works and the item list is reasonably complete.

### Not included for now

- Older versions of the game.
- Co-op save import, until there is a real co-op save to test with. The data model does allow several players in one playthrough.
- Languages other than English.
- Sign-in through GitHub, Google, or Steam.
- Catalog edits by anyone but the admin.

## Data

### Catalog

The admin enters all catalog data by hand. It is not copied from the community wiki or other tools. Other players request corrections through a GitHub issue, which a link on each entry fills in with the entry's name and ID.

The catalog keeps only current values. After a game update, the version recorded on each entry shows which ones need another check.

### Playthroughs

Players import a save or enter values by hand, and can correct imported values. Playthroughs stay in the player's browser, with export to a file as the backup. Accounts are optional and come later, to sync playthroughs between devices.

### Save import

The save is read in the browser and never leaves it. Import matches each game name to a catalog entry through the mapping.

When a name has no mapping, the admin links it to an existing entry or creates a new one. For other players, the import continues, shows the name as unknown, and offers to report it. The entry resolves itself once the mapping exists.

## Accounts and access

- There are two roles: admin, and player for everyone else. The first admin is created by a command on the server.
- Sign-up stays closed until syncing exists.
- People sign in with a passkey, or with email and password.
- A passkey counts as both factors. A password needs an authenticator app code as its second factor, with one-time recovery codes as the fallback.
- 2FA is required for admins and optional for players.
- The admin portal is part of the app, under `/admin`. The server checks the role on every request.

## Constraints

- **Screens:** every feature works on extra-wide desktop, desktop, tablet, and mobile screens.
- **Game support:** the latest version, every map, and each DLC that adds content, with owned DLC marked per playthrough.
- **Art:** AI-generated to begin with, following one written style guide and using no game images as input. Human-made art may replace it if the project gains traction. A missing picture never holds up an entry.
- **Hosting:** self-hosted at `craftsmans-ledger.nl.eu.org`.
- **Email:** sent from the project's own domain through a dedicated service, over standard SMTP.

## Technology

| Part                         | Choice                                                         |
|:-----------------------------|:---------------------------------------------------------------|
| Front end                    | React                                                          |
| Back end                     | Go                                                             |
| Database                     | PostgreSQL                                                     |
| Save reading and calculation | A TypeScript package that runs in the browser                  |
| Playthrough storage          | IndexedDB                                                      |
| Record IDs                   | NanoID, separate from the names the game uses for its own data |

## The biggest risk

Accurate production is the main reason to build this app, and it is unproven. A save records what the whole village produced, not what each building or villager made. Correcting every production rate in Dynasty Ledger didn't fix its results, so the way it works out what a village makes may be wrong too.

The prototype must therefore answer two questions:

1. Can saves be read reliably in the browser?
2. Can what one building, such as a woodshed, makes in a season be predicted from a few saves with known villagers?

If the second answer is no, step 10 is reconsidered before anything is built toward it.

### Accuracy target

The goal is an exact match with the game, or as close to one as saves allow. The prototype passes at a lower bar: a predicted season total is within 10% of what the save records, or within one item, whichever is larger.

It must reach that bar for two different buildings, over two seasons each, with each tested villager's skill recorded per season. Those seasons can't be ones the rates were worked out from, and each tested item must have only one source in the village.

After the prototype, every remaining difference is a lead to follow: a missing factor, a wrong rate, or chance in the game itself. The app shows how far its predictions have been off, so players know how much to trust them.

## Open questions

- **Design:** the layout, the visual style, and the art style guide.
- **TanStack:** whether to use it, and which parts.
- **Email service:** which one, before password reset is built.
