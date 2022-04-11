# Architectural Representation
This page summarizes the architecture from multiple views. To represent the Space Invaders mod, we decided to follow the N+1 View Model, which includes: 
1.	Logical view
2.	Process view
3.	Development view
4.	Deployment view
5.	Use-Case view

Why it is important: An architectural view describes the system architecture from a particular perspective. It is a complete and useful learning aid for current and new team members. 

## Logical View
Sequence diagram:

![image](https://user-images.githubusercontent.com/63020204/162642567-a9af012a-ac81-4176-8e9e-0e4d6308a31b.png)


## Process View
Activity diagram:

![image](https://user-images.githubusercontent.com/63020204/162589656-1d763ba8-b5b3-497c-8075-b7ba06a75567.png)


## Development View


## Deployment View

![Deployment View](https://user-images.githubusercontent.com/97997007/162654437-1f850f97-8a71-4943-bd23-c4c0944e45e2.png)

The **device node** is the physical computer that is going to execute the Minecraft game and .jar file.

The **artifact** is the ourmod.jar file on the device node, which is an executable of our Minecraft mod.

The **communication path** is the Forge API that makes a network connection between the physical computer and the Minecraft front-end servers.

The Minecraft servers contain the front-end servers which constantly communicate back and forth with the databases.
