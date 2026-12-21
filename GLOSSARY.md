# Craftsman's Ledger

A companion for the game Medieval Dynasty. These are the words the project uses for the game's world, for a player's own game, and for what the app works out from both.

## Language

### Catalog

**Catalog**:
The shared reference data about the game: every **Item**, **Building**, **Recipe**, **Scheme**, and **Technology**. It is the same for all **Players**.
_Avoid_: Database, dataset, wiki

**Item**:
A thing that can be held, stored, used, or sold in the game.
_Avoid_: Resource, material, product, good

**Building**:
A kind of structure the game lets a **Player** build, such as a woodshed.
_Avoid_: Structure, building type

**Recipe**:
A way to turn a set of input **Items** into an output **Item**.
_Avoid_: Blueprint, formula

**Scheme**:
An unlock that makes a **Recipe** usable once the **Technology** allows it. Most are bought with coins; some come with a **Building**.
_Avoid_: Blueprint, plan

**Technology**:
A branch of progress that unlocks **Buildings** and **Schemes** as its points add up.
_Avoid_: Research, tech tree

**Game Name**:
The name a **Save** uses for something in the **Catalog**, together with the game table that name belongs to.
_Avoid_: Internal name, save ID, game ID

**Mapping**:
The link from one **Game Name** to one **Catalog** entry. An entry can have several **Mappings**.
_Avoid_: Alias, translation

**Admin**:
A person who can edit the **Catalog** through the admin portal.
_Avoid_: Moderator, editor, superuser

### Playthrough

**Player**:
A real person who plays the game. A co-op **Playthrough** has up to four.
_Avoid_: User, gamer

**Playthrough**:
One game on one map, from its start through every **Heir**.
_Avoid_: Game, campaign, world, village

**Save**:
A file the game writes that holds the state of a **Playthrough** at one moment.
_Avoid_: Savegame, backup, export

**Village**:
The single settlement in a **Playthrough**, shared by all its **Players**.
_Avoid_: Settlement, town, playthrough

**Built Building**:
One actual **Building** standing in a **Village**.
_Avoid_: Building instance, placed building

**Character**:
A person in the game whom a **Player** controls, with **Skills** of their own.
_Avoid_: Player, avatar, hero

**Heir**:
The **Character** who takes over from an earlier **Character** in the same **Playthrough**.
_Avoid_: Successor, next character

**Villager**:
A person who lives in the **Village** and is not controlled by a **Player**.
_Avoid_: NPC, resident, worker

**Skill**:
A **Character**'s or **Villager**'s level in one kind of work, such as farming.
_Avoid_: Talent, ability, stat

### Insight

**Available Recipe**:
A **Recipe** the **Playthrough** can use now, given its **Technology**, **Schemes**, and **Built Buildings**.
_Avoid_: Unlocked recipe, craftable

**Hand-Crafting Profit**:
What a **Character** earns by making and selling a **Recipe**'s output without help from **Villagers**.
_Avoid_: Profit (on its own), margin

**Village Profit**:
What the **Village** earns when its **Villagers** make a **Recipe**'s output.
_Avoid_: Profit (on its own), income

**Snapshot**:
The state of a **Playthrough** taken from one **Save** and kept for comparison.
_Avoid_: Save, version, backup

**Recorded Production**:
The number of each **Item** that a **Save** says the **Village** made over a day, season, or year.
_Avoid_: Output, production

**Production Rate**:
How much of an **Item** one **Villager** at a given **Skill** makes in a day in a given **Building**, worked out from **Snapshots**.
_Avoid_: Speed, output, estimate

**Shortage**:
An **Item** the **Village** is expected to run out of in this season or the next.
_Avoid_: Deficit, warning
