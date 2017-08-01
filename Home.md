# Tower Defence Game (Tobobi) Description

## Quick Outline
Tobobi is a simple tower defence game. The style of game is popular online and on mobile applications, and involves the user placing "turrets" to shoot at enemies who move down a set path around the map. Standard game mechanics include different enemy types, different turret types, upgrading turrets, and a currency system for purchasing more turrets. Tobobi is tower defence in a very simple form, and does not add any overly complex mechanics. 

It was a personal experiment as well as an open-ended university assignment, where we were told to make an interactive program. I had always wanted to make a simple tower defence game, and wanted to gain the experience building more complex game systems than I had used in my previous game based assignments. I learnt a lot from this project, and feel I could improve it a great deal were I to do it again.

## Functions & Facts
* Two tower types, one rapid fire and short range, and one long range high damage weapon.
* Both weapons have a randomised aim. The bullets will sometimes miss their targets, making the game less predictable.
* Each turret has 3 levels of upgrades. They start at level 1, and with money added they can be upgraded to level 3.
* Each upgrade adds range, fire rate, and damage to the turret.
* Turrets track enemies as they fire at them, they choose the first enemy they can find, and will switch when that enemy goes out of range or dies.
* You can select turrets to view their range, and select multiple turrets to overlap these ranges and see what areas are best defended.
* Enemies come in one area and leave in another.
* Multiple maps, along with an (external and not uploaded) map editing tool allow you to build your own maps, or play through the preset ones in game already.
* Multiple enemy types, which each have different levels of health. Killing enemies gives you coins to buy and upgrade turrets.
* A path finding algorithm navigates the enemies through the maze.
* If you beat a level, you can progress to the next one. Each subsequent level has a larger map, and more difficult enemies.
* Enemies come in waves, built by the code. The difficulty of these waves depends on the wave number and the current level.
* Overlaying User Interface allows you to pause the game, start new waves, upgrade and place turrets, track enemy health, view your current score and coins, etc.

## Technical Details
1. Coded in Processing
2. Larger code than previous game, but uses only 2D objects instead of 3D ones.

## Design Decisions
I aimed for a minimalist and simplistic design. This enhanced the ease of use of the game, and also gave it a unique aesthetic. In future I would like to develop this further, learning more about ideal minimalist designs to give the game a stronger visual and design language, as at this time certain aspects, mostly the UI, do not fit with the overall design.

I also experimented with simple animations, such as the enemies exploding when they died, and bullets having trails. I had done similar things in my previous game, the Spaceship Game, and wanted to use similar techniques in 2D to improve this design.