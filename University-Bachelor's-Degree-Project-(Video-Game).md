# Highland Highjack
## Quick summary
This is a demo of a first-person shooter heist genre video game. The main goal is to rob a warehouse for all of its valuables while trying to survive an endless barrage of guards and police attempting to stop you. Before the heist the player is able to build a loadout made up of a set of skills, equipment, weapons and their modifications. Each run of the heist is also randomised - both the layout and objectives can be picked at random, currently adding up to 4 unique ways to experience the same level.

**You can find a gameplay video of the tutorial [here!](https://drive.google.com/file/d/1JnD1elM7sqHcxtKlzFYDNyndW5OeKWXu/view?usp=sharing)**
<p align="center">
      <img src="https://github.com/user-attachments/assets/21abc221-b9ce-4f9e-b5d3-f5f4a46caf31" width="480" height="270">
</p>

## My part of the project
For this project I was the sole developer. I created the 3D weapon, weapon modification and hand models and their animations seen in game.

### The models I've made and animated in game
<p align="center">
      <img src="https://github.com/user-attachments/assets/091ece6f-9a96-40b3-afc9-36957bdc7ed8" width="848" height="480">
      <img src="https://github.com/user-attachments/assets/536537af-4dec-4f77-b2ea-0ccd2f9ae6a1" width="848" height="480">
      <img src="https://github.com/user-attachments/assets/e71efb96-12d4-4e7d-8693-6af78caba25e" width="848" height="480">
      <img src="https://github.com/user-attachments/assets/43f2b9ab-f903-4132-b61d-f5208fbd83b9" width="848" height="480">
</p>

### Main menu

The games main menu is stylised to look like a desktop, each part of the menu is an "app" with its own app icon. In the main menu the player is able to change the settings, select skills, their weapon and equipment loadout and buy modifications for the selected weapons.
<p align="center">
      <img src="https://github.com/user-attachments/assets/5edf0d38-1548-4a05-bb3c-b1a586b984b9" width="480" height="270">
</p>
The skills menu currently has one skill tree. Each skill costs an ammount of xp (cost is displayed in the skills description), clicking it buys it, clicking it again refunds it. Each skill displays what is changes, by how much and if there is a condition that needs to be met for it to activate, all of which is shown with unique colors.
<p align="center">
      <img src="https://github.com/user-attachments/assets/a4a92d7e-9ca6-48e2-9482-7587e765270f" width="480" height="270">
</p>
The loadout menu displays all currently available for purchase primaries, secondaries and equipment. **While there is a functional money system that can remember what the player has bought previously, in this version, it was decided to give an unlimited ammount of money to the player so they are able to test out each weapon whenever they wish.**
<p align="center">
      <img src="https://github.com/user-attachments/assets/fd3bd54b-1882-4081-8a80-268045a47ad2" width="480" height="270">
</p>

### Miscellaneous coding tasks

I was responsible for the functionality of the main menu: settings (sounds, resolution, fullscreen toggle, button changing), bestiary, play/quit buttons. In game I applied the animations for each character and when to play each action, made the first part of the tutorial (upon which other team members built the rest of the tutorial), found and either reported or fixed random bugs throughout development.