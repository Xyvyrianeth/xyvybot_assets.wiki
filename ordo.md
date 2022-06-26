Ordo is an [Abstract Strategy Game](https://wikipedia.org/wiki/Abstract_strategy_game) played between two people and plays similarly to Checkers or Droughts. The game consists of pieces of both blue and white and is played on an 8x10 tile board with all pieces starting in set positions. Blue goes first.

Players take turns moving 1 piece around the board in diagonal or orthogonal directions, or multiple pieces only orthogonally, making sure that all of their pieces are connected adjacently into a singular group.

***

### Singleton Moves

Singleton moves consist of one piece being moved in any direction, either diagonally or orthogonally, any number of tiles. These moves can end in either an empty tile or on a tile occupied by one of your opponent's pieces (which "captures" and removes that piece from the game).

You make a singleton move by saying the coordinates of the piece you want to move followed by the coordinates of the tile you wish to move it to:

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/ordo/singleton_move.png)

***

### Ordo Moves

Ordo moves consist of multiple pieces that are adjacent orthogonally from each other being moved in either perpendicular direction (if the pieces being moved are aligned vertically, they can only be moved horizontally, and vice versa).

You make an ordo move by saying the coordinates of the two pieces at the ends of the line of pieces you wish to move, separated by a hyphen, followed by which direction you wish to move them in (up, down, left, or right), followed by how far you wish to move them:

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/ordo/ordo_move.png)

***

### Groups

At the end of either player's turn, all of their pieces must be connected into a single group where all pieces are adjacent to at least one other, either diagonally or orthogonally. If a move is attempted and the moved piece(s) is not connected to the primary group, it is not a legal move.

If a player were to make a move that would separate their opponent's pieces into two or more groups, their opponent must immediately make a move that would reconnect their pieces into a single group again.

If a player's pieces were to be split into two or more groups and that player cannot reconnect them into a single group again on their next turn, the game immediately ends:

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/ordo/group_split.png)

***

### Endgame
There are 3 conditions for ending the game:

- A player moves a piece into any tile in their opponent's home row (for blue it's the bottom row, and for white it's top row). This player is the winner:

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/ordo/ending_1.png)

- All of a player's pieces have been captured and removed from the game. This player is the loser:

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/ordo/ending_2.png)

- A player's pieces are split into two or more groups and cannot be regrouped on their next turn. This player is the loser:

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/ordo/ending_3.png)