# Highland Highjack
## Quick summary
This is a demo of a first-person shooter heist genre video game. The main goal is to rob a warehouse for all of its valuables while trying to survive an endless barrage of guards and police attempting to stop you. Before the heist, the player is able to build a loadout consisting of a set of skills, equipment, weapons, and their modifications. Each run of the heist is also randomised - both the layout and objectives can be picked at random, currently adding up to 4 unique ways to experience the same level.

**You can find an edited preview of the game [here!](https://drive.google.com/file/d/1JnD1elM7sqHcxtKlzFYDNyndW5OeKWXu/view?usp=sharing)**
<p align="center">
      <img src="https://github.com/user-attachments/assets/21abc221-b9ce-4f9e-b5d3-f5f4a46caf31" width="480" height="270">
</p>

## My part of the project
For this project, I was the sole developer. I created the 3D weapon, weapon modification, and hand models and their animations seen in-game.

### The models I've made and animated in-game
<p align="center">
      <img src="https://github.com/user-attachments/assets/091ece6f-9a96-40b3-afc9-36957bdc7ed8" width="848" height="480">
      <img src="https://github.com/user-attachments/assets/536537af-4dec-4f77-b2ea-0ccd2f9ae6a1" width="848" height="480">
      <img src="https://github.com/user-attachments/assets/e71efb96-12d4-4e7d-8693-6af78caba25e" width="848" height="480">
      <img src="https://github.com/user-attachments/assets/43f2b9ab-f903-4132-b61d-f5208fbd83b9" width="848" height="480">
</p>

## Main menu

The game's main menu is stylised to look like a desktop, each part of the menu is an "app" with its own app icon. In the main menu, the player is able to change the settings, select skills, a weapon and equipment loadout, and buy modifications for the selected weapons.
<p align="center">
      <img src="https://github.com/user-attachments/assets/5edf0d38-1548-4a05-bb3c-b1a586b984b9" width="480" height="270">
</p>
The skills menu currently has one skill tree. Each skill costs an amount of XP (cost is displayed in the skill's description), clicking it buys it, and clicking it again refunds it. Each skill displays what it changes, by how much, and if there is a condition that needs to be met for it to activate, all of which is shown with unique colors.
<p align="center">
      <img src="https://github.com/user-attachments/assets/a4a92d7e-9ca6-48e2-9482-7587e765270f" width="480" height="270">
</p>
The loadout menu displays all currently available for purchase primaries, secondaries, and equipment. 
<b>While there is a functional money system that can remember what the player has bought previously, in this version, it was decided to give an unlimited amount of money to the player so they can test out each weapon whenever they wish.</b>
<p align="center">
      <img src="https://github.com/user-attachments/assets/fd3bd54b-1882-4081-8a80-268045a47ad2" width="480" height="270">
</p>
The modification menu displays all available weapon modifications for the player's selected primary and secondary, each changing either accuracy, damage, or applying a unique mechanic to the weapon, like a burst fire mode.
<p align="center">
      <img src="https://github.com/user-attachments/assets/a1867155-b977-4fde-8379-506532fccc48" width="480" height="270">
</p>
After everything is set up, the player can begin the heist after selecting one of three difficulties, which affect the number of enemies that can spawn, how many enemies need to be eliminated before the next wave of enemies starts appearing, and how much maximum HP the player has.
<p align="center">
      <img src="https://github.com/user-attachments/assets/ae2c2721-a19f-4dd3-8383-2c824cc9fee5" width="480" height="270">
</p>

## In-Level

Each time the level is started, three RNG elements are run while generating the level
1. Picking one of two possible level layouts
2. Picking one of two possible objective sets
3. Picking a spawn point for mission objectives (currently for the drill and thermite boxes)
<p align="center">
      <img src="https://github.com/user-attachments/assets/b8642e45-6b11-48c0-a693-a1efe0a8e58a" width="480" height="270">
      <img src="https://github.com/user-attachments/assets/78bb5e7a-c767-4323-8ea4-87f5aa7791ba" width="480" height="270">
</p>
The game's objective sets also consist of objectives that can be completed at any time during the heist. For example, the objective to find thermite or drill boxes can be completed at any time before it is required to use them. And for the thermite objective specifically, the player is allowed to pick up either of the two boxes available in the level. Even if there is an active objective marker on a box, the player is allowed to pick up the non-marked one.
<p align="center">
      <img src="https://github.com/user-attachments/assets/618fa48f-45a0-4e6f-90b2-83d554a86bd0" width="480" height="270">
</p>
After completing the main objectives, the level escape is activated. To actually leave the level, the player is required to steal at least 3000 credits worth of items. Each item has a unique value and weight: the heavier the player becomes from the loot, the slower they move and the shorter they jump. Completing the heist brings the player back to the main menu.
<p align="center">
      <img src="https://github.com/user-attachments/assets/7b59c909-f3ed-4d42-a535-7efca58405ac" width="480" height="270">
</p>