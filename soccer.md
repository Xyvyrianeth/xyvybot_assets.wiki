Paper Soccer is traditionally an [Abstract Strategy](https://wikipedia.org/wiki/Abstract_strategy_game) [paper-and-pen game](https://en.wikipedia.org/wiki/Paper-and-pencil_game), like Sprouts and Dots & Boxes, but can just as easily be played through Discord.

Starting with red, players take turns moving a "ball" around a grid of 11x9 points, moving between them horizontally, vertically, and diagonally, to one of the ends where a goal extends. With the red player wanting to put the ball in the blue goal and the blue player wanting to put the ball in the red goal, the player who puts the ball in the correct goal first wins the game.

***

### Movement

The ball can only move in all cardinal directions: up, down, left, right, and any combination of the former two with the latter two. To get the ball to move, simply say the direction you wish to move it in the chat:

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/soccer/movement.png)

The bot will also accept compass directions (north, south, east, west) as well as abbreviations for those and the previously mentioned ones. 

If the ball is moved to a spot it has already been to or if it touches the edge, the one who moved it there goes again. Players will go until the ball ends on a spot they had not previously been to that is not along the edge.

If the ball is made to touch the edge, it cannot move along with it, it _must_ bounce off of it.

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/soccer/edging.png)

***

### Paths

As the ball moves, it leaves a bath behind it, like a Tron bike. Unlike the Tron bike, the ball can touch the path and even move across it, but it cannot move along a path between two points it has already taken, even if it was in the opposite direction.

Because of this, the ball does have a real possibility of getting stuck. In practice, the ball can only get stuck in 3 unique places: the corners, along the edges, and in the center where it started. The corners have only one way in, so going in them leaves no ways out. Each point along the edges have 3 legal paths connecting them to other points, so they can only be reached once before they become dangerous. The center can only be returned to 3 times before it becomes dangerous.

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/soccer/stuck.png)

***

### Endgame

The game ends when the ball reaches one of the goals or if it gets stuck.

If the ball reaches the red goal, player blue wins, and vice versa. Any of the 3 points that extend beyond the ends of the grid count.

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/soccer/goal.png)

If the ball gets stuck, the player who didn't get it stuck is the winner.