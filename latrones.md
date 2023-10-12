Ludus latrunculorum, also called Latrunculi or Latrones or The Game of Brigands, was a two-player [Abstract Strategy Game](https://wikipedia.org/wiki/Abstract_strategy_game) played during the age of the Roman Empire. The game is said to resemble checkers or draughts, but is generally accepted to be a game of military tactics.

Due to a lack of recorded history, how exactly the game was played by the ancient Romans is unknown, but there have been many reconstructions and interpretations of the rules based on available evidence.

For this bot, the [Ulrich Schädler reconstruction](https://en.wikipedia.org/wiki/Ludus_latrunculorum#Ulrich_Sch%C3%A4dler's_reconstruction_(2001)) will be used.

The game is played on an 8x8 tile grid with black and white pieces and the game is split into two phases: placement and movement.

***

### Phase 1: Placement

Starting with black, players take turns placing pieces on vacant tiles until each player has 16 pieces each on the board. During this phase, no pieces can be trapped.

To place a piece on the board, simply type the coordinates of a vacant tile you wish to place a piece:

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/latrones/placement.png)

***

### Phase 2: Movement

On their turn, a player can move any piece in any orthogonal direction, either to an adjacent vacant tile or over an adjacent piece of either color onto a vacant tile on the other side.

To move a piece, type out the coordinates of the piece you wish to move with the direction you wish to move it, separated by a space:

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/latrones/movement.png)


***

### Multi-Jumps

If the player jumps one piece over another and could potentially jump over a different piece from that position, the player may choose to continue jumping with that piece until no more jumps are available. Know that the active piece cannot jump back to the space it was just in.

To continue a multi-jump, use the same format as a regular movement, or just say the direction you wish to move the active piece in:

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/latrones/multijump.png)

***

### Trapping

If the active player moves a piece so that an opponent's piece is now between two of the active player's pieces, then that opponent's piece becomes "trapped" and cannot be moved.

A trapped piece can be freed if either of the two pieces trapping it get moved or become trapped themselves.

The active player cannot move a piece to a position between two opponent's pieces, unless one of them can be trapped by that movement.

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/latrones/trapping.png)

***

### Captures
On the active player's, instead of moving a piece, they may choose to "capture" one of their opponent's trapped pieces and remove it from the game.

To remove one of your opponent's captured pieces, simply type out the coordinates of the piece followed by the word "remove" or "capture":

![](https://raw.githubusercontent.com/Xyvyrianeth/xyvybot_assets/master/wiki/latrones/capture.png)

***

### Endgame
The game ends when a player has only one piece remaining or has no free pieces to move, with that player being declared the loser.