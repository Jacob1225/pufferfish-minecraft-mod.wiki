# Architectural Representation
This page summarizes the architecture from multiple views. To represent the Space Invaders mod, we decided to follow the 4+1 View Model, which includes: 
1.	Logical view
2.	Process view
3.	Development view
4.	Deployment view
5.	Use-Case view

Why it is important: An architectural view describes the system architecture from a particular perspective. It is a complete and useful learning aid for current and new team members. 

## Logical View
Sequence diagram:

![image](https://user-images.githubusercontent.com/63020204/162642567-a9af012a-ac81-4176-8e9e-0e4d6308a31b.png)

There are 4 main objects in the game: the player, the tank, aliens, and the game itself. 
The game will start by pressing on start which will create aliens and the tank. 
There are then alternatives presented to the player as to which direction they would like to move in. By pressing on the left or right arrows, the player can control the movement of the tank. 
There are also alternatives in terms of shooting. The player may choose to shoot bullets from the tank by pressing on the space key. If a bullet reaches an alien, the score of the game is increased. Meanwhile, aliens are also shooting bullets which if reach the tank, will decrease the score of the game.

## Process View
Activity diagram:
The game starts sequentially by creating the arcade within Minecraft, activating it, inserting a coin and starting the game. Once the game has started, the tank and aliens act simultaneously, shooting and moving until an alien or the player is shot which leads to a change in the score. Once the maximum score is reached (all aliens are dead) or the tank is dead, the game reaches an end. 

![image](https://user-images.githubusercontent.com/63020204/162589656-1d763ba8-b5b3-497c-8075-b7ba06a75567.png)


## Development View


## Deployment View

![Deployment View](https://user-images.githubusercontent.com/97997007/162654437-1f850f97-8a71-4943-bd23-c4c0944e45e2.png)

The **device node** is the physical computer that is going to execute the Minecraft game and .jar file.

The **artifact** is the ourmod.jar file on the device node, which is an executable of our Minecraft mod.

The **communication path** is the Forge API that makes a network connection between the physical computer and the Minecraft front-end servers.

The Minecraft servers contain the front-end servers which constantly communicate back and forth with the databases.
