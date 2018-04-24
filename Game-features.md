## Day/Night changing
Depending on the game time, implement Night "mode" that affects squad, enemies and NPC params.

Some items/tools (flares, lighters etc.) will also change params (leverage back visibility, perception, accuracy etc.). But increase visibility for enemies. "Night-view"-device will not increase visibility for enemies.

## Learning of Player's characters
Each squad member can learn:
- from actions in the Action phase, increasing used stats after finishing the mission;
- from jobs inside the base (engineering, researching, crafting etc.);
- from Books.

Each book has interval `MIN_STAT - MAX_STAT`.

`MIN_STAT` is minimum stat level, when character can use the book to learn.
`MAX_STAT` is maximum stat level character can achieve using this book.