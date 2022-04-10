# Gang of Four Pattern - Observer

The _**Observer Pattern**_ (one of the Gang of Four patterns) was used in our mod. This pattern has subscribers that listen and register events caused by a publisher.

In our mod, both the player's spaceship and the invaders were both subscribers and publishers to each other. Once a bullet touches either the player or the invader, an event is triggered. 

If a player is hit, the event would be sent downstream to trigger the destruction of the spaceship. This caused a fire image to be displayed indicating the player has died, accompanied by necessary sound effects. This is then followed by a game over screen.

If an invader is hit, the event would be the destruction of the invader. The scoreboard listens to this event and increases, as well as a sound being played indicating an invader is dead. Once all the aliens are destroyed, an event is triggered to end the game as a winning screen.

This pattern is necessary for the space invader game to work as intended. High scores can be achieved when the invaders are destroyed. For the player class, it involves a level of skill to avoid being hit by the invaders. 