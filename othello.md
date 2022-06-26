Othello, also known as Reversi, is an [Abstract Strategy Game](https://wikipedia.org/wiki/Abstract_strategy_game) played between two players. The objective of the game is to have the most pieces on the board after both players can no longer make a legal move.

The game is played on an 8x8 board with black and white pieces. The game starts with 2 of each players' pieces in the middle and the players take turns capturing their opponent's pieces by placing their own.

***

### Placement

When a piece is placed, there must exist a line of the inactive player's pieces between the piece the active player just placed and another piece of the active player's so that the inactive player's pieces are in between the two active player's pieces with no gaps. Once the piece is placed, the now-surrounded inactive player's pieces are flipped and become the active player's.

If putting a piece in a space does not capture anything, that space cannot be played in. Playable spaces are highlighted blue.

To place a piece, simply say the coordinates of the playable space you wish to place it in.

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/othello/placement.png)

Captures can occur in all 8 directions both orthogonally or diagonally and also simultaneously.

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/othello/capture.png)

### Endgame

If a player cannot make a legal move on their turn, IE there are no spaces they can play to capture any of their opponent's pieces, then they must pass and their opponent goes again. When neither player can make a legal move, the game ends, and the player with the most pieces on the board is the winner.

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/othello/final.png)