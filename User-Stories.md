1. As a player I want to be able to place one ship of each three types somewhere on the board at the start of the game so that the opponent can have a target.

	**Acceptance Tests:**
        * Ships may not be placed diagonally
        * Ships cannot overlap
        * Ships cannot go over the edge of the board
        * Minesweepers take up 2 squares
        * Destroyers take up 3 squares
        * Battleships take up 4 squares
        * Placement cannot be changed after game begins

2. As a player I want to be able to fire a missile at an opponent's ship and know if it hit, missed, or sunk their ship so that I can more accurately make my next guess.

	**Acceptance Tests:**
        * Get “hit” result when ship is hit
        * Get “missed” result when ship is missed
        * Get “sunk” result when ship is sunk
        * Gives error when invalid coordinates are chosen

3. As a player I want the game to end when either player reaches a losing state so the game can end with a winner.

	**Acceptance Tests:**
        * Game does not end as long as each player has at least one ship that is not sunk
        * If either player has all three ships sunk, the game ends and the other player is declared the winner

4. As a player, I want to be able to play against a random AI so I can practice the game by myself.

	**Acceptance Tests:**
        * AI actions are within valid board positions
        * AI actions are random (not the same each time)
        * AI can randomly place ships
        * AI can randomly attack ships
