Class responsible for tracking game.

### Methods
<a id="update">
<i>update(pos, player)</i>
</a>

Updates the current game state if the supplied move is valid.

A valid move consists of an (x, y) coordinate pointing to an open position on the board. Together with the coordinate, a character corresponding to the moving player is required. This character must match the expected player for the move to be considered valid.

Along with updating the board, end conditions are identified. As long as the game continues the return value is 0, a draw returns 1 and a win returns a character corresponding to the winning player.

After the game has ended all moves are considered invalid.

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
<i>output_board()</i>
</a>

Outputs the current game state.

Yields a tuple consisting of an (x, y) coordinate and which player has made a move at that position. 0 represents an empty position.

Return value
- A tuple of
    - a tuple of an (x, y) coordinate pair
    - the board state at that coordinate
        - 0 if empty
        - 'X' if player 1
        - 'O' if player 2
