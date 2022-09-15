<!--![https://github.com/ilyas6773/assets/blob/main/fdcc76be-39f4-4789-9b90-dc768454b2f4.png](https://github.com/ilyas6773/assets/blob/main/fdcc76be-39f4-4789-9b90-dc768454b2f4.png) -->

# Working title

&#x20; Apple Picker Remake

# Elevator pitch

Apple Picker is a prototype game based on once popular game "Kaboom!" created in 1981 by Activision for the Atari VCS (Atari 2600), it was programmed by Larry Kaplan. This game uses different code and different assets but the gameplay are basically the same. The Apple Picker is a great representation of the basics of Game Design. The game's main objective is catch all apples to a basket from a tree atop that moves randomly from right to left. That is a basic and primitive core loop of the game. If the player manages to score more than the current High Score, the High Score value will be updated. If player won't be able to catch an apple he will loose one of his apples(the player has three baskets). If all baskets are lost, the game restarts. This version of the game is developed on Unity Engine with hand written scripts using C# language.

# Concept

## Overview

- **Genre:** Arcade
- **Target audience:**
  - **Age:** any
  - **Gender:** Male/Female
- **Monetization:** Free, non-profitable
- **Platforms & system requirements:** &#x20;
  - Windows, Linux, MacOS
  - No requirments

## Theme and setting

No lore.

# Project scope

## Our team

- **Dev:** [Ilias Tolegenov](https://github.com/ilyas6773)

|   |   |
| - | - |

## Timeline

- 9/6/2022 23:42 - inital commit: no changes
- 9/7/2022 23:28 - feat: added new assets like AppleTree, Apple and Basket. Now AppleTree is able to move right&left and randomly change direction
- 9/8/2022 21:49 - ref: updated .ignore file
- 9/8/2022 22:12 - feat: AppleTree drops apples randomly every second, Apples ignore collision between each other and AppleTree
- 9/9/2022 20:44 - feat: now Apple instances will disappear after a certain point in order to optimize memory distribution
- 9/9/2022 21:07 - feat: implemented control over Basket with a mouse. 2D coordinates of the mouse are transfromed into 3D coordinates of the game. Z coordinates are negative Z coordinates of the MainCamera. Basket follows X coordinates of the mouse
- 9/9/2022 21:13 - feat: all Apple instances that collided with Basket will disappear
- 9/11/2022 21:19 - feat: new UI element showing high score and current score(no functionality yet)
- 9/11/2022 21:39 - feat: score is now updated on collision call inside Basket.cs
- 9/11/2022 21:44 - feat: creating a notifying call from Apple to ApplePicker that apple was not caught. Leading to a new feature of Game Over if apples were not caught.
- 9/12/2022 17:27 - feat: resolved an issue: GUI not updating score
- 9/13/2022 12:24 - ref, feat: HighScore feature, now player's new high score updates the high score field Game Over feature, every time player does not catch an apple he looses one basket. If all baskets are destroyed, game restarts
- 9/13/2022 12:32 - feat: now HighScore is stored in a local storage