### Table of contents
---
- [Game Description](#game-description)
- Features
  - [Players](#players)
  - [Lobby](#lobby)
  - [Ball](#ball)
  - [Flippers](#flippers)
  - [Camera](#camera)
  - [Power-ups](#power-ups)
  - [Checkpoints](#checkpoints)
  - [Knives](#knives)
- [End goal](#end-goal)

# Game Description

This is a couch co-op game that is easy to understand and can be played by a wide range of people.
The goal is to coordinate together to carefully bring a ball down through a kind of pinball machine. The players control the flippers.

## Players

The game starts in the lobby, where players can join the game. Each player has a different color, and there can be a maximum of 4 players in the game.

![vlcsnap-2025-05-21-13h17m51s451](https://github.com/user-attachments/assets/579a8929-618a-4fc5-b59c-bc29b5a3e9f3)

## Lobby

All players start in the lobby; you can join by pressing the left d-pad and leave the lobby by pressing the right d-pad. The first player to join is the "host" of the lobby, indicated by a crown.  

The lobby is meant to be a way for the players to get ready before the game starts and a moment for everyone to connect their controllers or what have you. It's also essential for letting the players get familiarized with what color's assigned to them before the game starts, so as to avoid any potential confusion.


## Ball

The appearance of the ball is chosen from a selection of different thematic sprites (e.g., milk, cheese, egg..). If the ball hits something too hard, it gets damaged. This is reflected in the appearance of the ball. If the ball eventually breaks, it respawns at the last checkpoint or starting point, and the players get a new attempt. If the ball falls off the screen, it reappears on the other side of the screen.

https://github.com/user-attachments/assets/2b80acd7-b7b1-4984-9aa7-2960a7470995

*The ball takes damage*

https://github.com/user-attachments/assets/cd342708-6d4a-480c-9aea-dd7534084afb

*The ball breaks*

When the ball gets stuck triangle can be hold to reset, all players need to hold it for it to work.  
This is done in the script that handles the players.

https://github.com/user-attachments/assets/ae8aa1ce-f5ef-444c-8da6-ec13a0c1b3b4

## Progress Bar

The progress bar shows how far you are in the level, the position of the ball in the level gets translated to a bar at the side of the screen. So if the level is bigger or smaller than the bar it will always display right on it.

https://github.com/user-attachments/assets/a43ee97d-2306-4cc2-bf66-7d16be4171ef

*Example of how it works*

![afbeelding](https://github.com/user-attachments/assets/8bdd425a-eee6-4abc-8bef-f4d4e5e5ee71)  
*How it looks in game*

## Flippers

There are 2 types of flippers, a curved one and a straight one. They rotate around their axis, and some can also move around. If the flipper has the ability to move around, one player moves back and forth while another rotates the flipper. The color of the flipper depends on the player's color, and the path over which the flipper may move is also colored in the color of the player controlling the flipper.  
You move the flippers by using the left joystick, both rotation and movement.  
The flippers also have a chance of breaking, you can repair it together with your team by pressing X continuously.  

Below is an example:

https://github.com/user-attachments/assets/c50b9ee9-5e73-4ac8-9555-008d8e966144

*Here you see from left to right: first a flipper where red rotates and green moves, and next to it a flipper where blue moves and yellow can rotate.*

All flippers on the screen are divided among the players, and each player moves all their flippers simultaneously. If a player leaves the game or a new player joins, the flippers are redistributed.

## Camera

When the game starts, the camera moves from bottom to top over the entire level so you can see what the level will roughly look like.

https://github.com/user-attachments/assets/42bc75c5-20d2-46ac-9c36-9cf6f76bb674

The camera follows the ball; in certain areas, the camera remains still in the level. If the ball breaks (and after it respawns) or if it is too far from the ball, the camera quickly returns to the location of the ball.

https://github.com/user-attachments/assets/b85fb452-f093-47fd-a561-15c51b0422f1

https://github.com/user-attachments/assets/b85fb452-f093-47fd-a561-15c51b0422f1

### Camera lock-on zones
<img src="https://github.com/user-attachments/assets/07e7b961-7dbb-44ea-a324-468530f21fe5" width="50%"></img>  

Flowchart:  
```mermaid
flowchart TD
    B("Ball enters camera-zone") --> C["Camera locks-on to the camera-zone"]
    C --> n1["Ball exits camera-zone"]
    n1 --> n2["Camera starts following the ball"]
    n2 --> B
    C@{ shape: rounded}
    n1@{ shape: rounded}
```

## Level Generation

The 'course' consists of stitched-together 'levels' that are randomly selected from a list of prefabs. The levels themselves are handcrafted. This provides more variation in the levels.

![446051058-0f2398af-213d-476c-b2d6-ee94ec4889cc](https://github.com/user-attachments/assets/d1103c39-1bc2-49be-9caf-c31b0ba639ed)

## Power-ups

Players can encounter power-ups that can have various positive and negative effects.

https://github.com/user-attachments/assets/f52e66af-d3bd-45f4-96b6-4c932afeaf7e

Here you see that the ball picks up a power-up that causes it to slowly float down; halfway through, the power-up expires, and it falls further down at normal speed.

## Checkpoints

Throughout the levels, you can encounter checkpoints. Once the ball lands on one of the checkpoints, that becomes its new spawn point, and you do not have to start all over again.

https://github.com/user-attachments/assets/7ae124ee-fa06-47b1-8832-d5d4404c9330

## Knives

We wanted to have some kind of moving obstacle that posed a threat to the ball, so we came up with the idea of these knives, in line with the theme of the grocery-store. The introduction of 

Functional description:v
- The knife follows a set path, moving back and forth.
The knives follow a looping path; when the ball hits the knife, it instantly dies.

https://github.com/user-attachments/assets/9dc71798-3f38-446a-914d-e12f099403a7

## End Goal

The ultimate goal of the game is to get the ball in the basket at the of the level. You have 8 tries before its game over.

https://github.com/user-attachments/assets/3482e1d9-20e9-4b39-bbb0-bb29ea817c87