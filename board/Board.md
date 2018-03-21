Class responsible for tracking game.

### Methods
<a id="update">
_update(pos, player)_
</a>

Updates board if the supplied move is valid

Arguments
- pos: a tuple of an (x, y) coordinate pair
- player: the player who executes the move, has to match the expected player, player 1 always starts
    - 'X' if player 1 makes the move
    - 'O' if player 2 makes the move

Return value
- Either
    - 0 if the game continues
    - 1 if the game is a draw
    - the player who won
    - -1 if the move is invalid

<a id="output_board">
_output_board()_
</a>

A generator which yields the current board state

Return value
- A tuple of
   - a tuple of an (x, y) coordinate pair
   - the board state at that coordinate
