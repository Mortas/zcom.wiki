Features are in the alphabetical order (not by importance).

## Crafting
This is huge feature for implementation, but it's a must-have for every post-ap game.

In a simple way it was in X-Com - technology and manufacturing trees. More complicated design is on Fallout4, where almost every item could be "uncrafted" for some materials. In this case garbage become useful.

#### Crafting params
- humans * hours to craft 1 item;
- required item(s);
- required skill(s);
- number of helpers (i.e. for big items); ❓ 

Add set of items to increase crafting speed, or increase some skill(s) (as in Fallout 3,4).

## Day/Night changing
Depending on the game time, implement Night "mode" that affects squad, enemies and NPC params.

Some items/tools (flares, lighters etc.) will also change params (leverage back visibility, perception, accuracy etc.). But increase visibility for enemies. "Night-view"-device will not increase visibility for enemies.

## Learning of Player's characters
Each squad member can learn:
- from actions in the Action phase, increasing used stats after finishing the mission;
- from jobs inside the base (engineering, researching, crafting etc.);
- from [Books](./Items#books).

## Random map generation
The same with the original X-Com, it is planed to have a set of "predefined blocks" - houses, shacks, garages etc., which will be combined in random way for each encounter, with some completely random obstacles and garbage.

Some "blocks" will have only size, with random object in it. I.e. parking, garden, empty field.

Set for each "predefined block" as a param - possible number of random object on it. I.e. 10 for the parking, 3 for the garden, 0 for fully-predefined block.